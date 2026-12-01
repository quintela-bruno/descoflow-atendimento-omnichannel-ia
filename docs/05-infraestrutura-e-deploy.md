# 05 — Infraestrutura e deploy

> Retrato de novembro de 2026. Desde outubro de 2026 a produção roda numa conta AWS dedicada ao time de dados, na
> região us-west-2. A migração até lá está em [15-migracao-para-conta-aws-dedicada.md](15-migracao-para-conta-aws-dedicada.md).

## 1. Evolução da hospedagem

| Fase | Banco | Computação |
|---|---|---|
| abr–ago/2026 | Aurora PostgreSQL compartilhado com outros sistemas | EKS compartilhado da engenharia de dados |
| set/2026 | **RDS PostgreSQL 17 próprio, Multi-AZ** (virada com 3 min 53 s de indisponibilidade de escrita) | mesmo cluster |
| out/2026 | RDS próprio na conta dedicada | EKS na conta dedicada |
| nov/2026 | idem | **NodePool exclusivo do produto** |

## 2. Serviços AWS e configuração

| Serviço | Configuração | Por quê |
|---|---|---|
| **EKS 1.35** | endpoint privado; complementos KEDA, metrics-server, cert-manager, external-dns, External Secrets Operator, vpc-cni | acesso ao plano de controle só por VPN e role administrativa |
| **Karpenter (NodePool dedicado)** | 2 × t3a.medium com rótulo e taint exclusivos; uma ValidatingAdmissionPolicy só admite o namespace do produto; sem consolidação nem troca de imagem de nó entre 07h e 23h; nós sem expiração | a consolidação de nós compartilhados no minuto de um disparo recriava API, worker e ingress juntos |
| **RDS PostgreSQL 17** | `db.t4g.small` Multi-AZ, gp3 de 20 GB com autoscaling até 200 GB, cifragem em repouso, sem acesso público, só a VPC do cluster, `force_ssl`, IAM auth, deletion protection, Performance Insights (7 dias), `pg_stat_statements`, pgvector | failover automático pelo mesmo custo de um Aurora sem réplica; carga sintética de 50× o pico com CPU abaixo de 15% |
| **Backup** | automático de 7 dias + plano diário do AWS Backup com retenção de 35 dias; manutenção aos domingos de madrugada | restauração em duas escalas de tempo |
| **ElastiCache Redis 7.1** | `cache.t4g.small`, TLS em trânsito obrigatório, cifragem em repouso, política `noeviction` | o BullMQ exige que nenhuma chave seja descartada |
| **S3** | bucket de mídia (anexos e assets do widget); bucket da SPA; bucket de trânsito usado só na migração (ciclo de vida de 7 dias); escrita restrita a um prefixo no bucket bruto do lake | cada uso com política própria |
| **CloudFront** | origem S3 por OAC, cache policy, response headers policy, CloudFront Function, certificado ACM próprio, TLS 1.2 (2021), invalidação a cada deploy | SPA estática servida na borda |
| **ECR** | um repositório, uma imagem para API e worker; mantém as 50 mais novas; tag de cache de build; **Amazon Inspector** varre no push | cache de camadas reduz o `npm ci` do deploy |
| **SES v2** | domínio verificado com DKIM; política IAM restringe o remetente a um endereço | e-mail transacional só para usuários internos |
| **IAM** | role de pod por **IRSA** com trust nas duas ServiceAccounts; role do CI por **GitHub OIDC** com trust só na `main`; role de storage do Data Warehouse com ExternalId | nenhuma chave estática no pod nem no CI |
| **Vault + External Secrets** | segredos de aplicação num KV do Vault, materializados em Secret pelo ESO; caminho próprio por ambiente | a propriedade precisa existir no Vault antes do merge que a usa |
| **SSM Parameter Store** | senhas do RDS | separadas dos segredos de aplicação |
| **Route 53** | zona filha delegada só para o nome da API, TTL de até 300 s; external-dns preenche apontando para o NLB | permite virar e desvirar o DNS rápido |
| **CloudWatch + SNS + Lambda** | alarmes de RDS, Redis, pods, 5xx e certificado; Lambda formata e publica em thread no Slack | ver [07-observabilidade-e-operacao.md](07-observabilidade-e-operacao.md) |
| **Tags de custo** | todo recurso com a tag de aplicação; nós rateados por namespace | custo do produto medido, não estimado |

## 3. Kubernetes

O deploy usa um **Helm chart corporativo** mantido pelo time de infraestrutura (dois charts: API e worker). O
repositório do produto guarda só os *values*, em camadas: values do chart → override base de produção → overlay do
cluster. Testes de CI travam o overlay: só chaves declaradas mudam, a lista de segredos bate com a base nos dois
sentidos e uma **conta de capacidade** confere que tudo cabe no NodePool com o autoscaling no máximo.

O time contribuiu com pull requests ao chart corporativo: gatilho KEDA por tamanho de lista no Redis, ajustes no gatilho
de CPU, `topologySpread.extraConstraints`, helper de `nodeSelector` e o Job de
migrations.

Topologia de implantação em produção:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    usr(["Leads, atendentes e webhooks da Meta"])
    painel(["Navegador do atendente"])
    r53["Route 53: zona filha da API"]
    nlb["NLB + ingress-nginx (TLS por cert-manager)"]
    subgraph k_eks["EKS 1.35, endpoint privado   "]
        subgraph k_np["NodePool dedicado: 2 x t3a.medium   "]
            apid["Deployment API: HPA 2 a 4"]
            wkd["Deployment worker: KEDA 2 a 4"]
        end
        job["Job de migrations (hook de sync)"]
        eso["External Secrets Operator"]
        keda["KEDA: 50 mensagens por réplica"]
    end
    rds[("RDS PostgreSQL 17 Multi-AZ")]
    redis[("ElastiCache Redis 7.1, TLS, noeviction")]
    s3m[("S3: mídia")]
    vault["Vault: KV por ambiente"]
    irsa["IRSA: role por ServiceAccount"]
    argo["ArgoCD central: prune + selfHeal"]
    cf["CloudFront (OAC)"]
    s3s[("S3: SPA")]

    usr --> r53 --> nlb --> apid
    painel --> cf --> s3s
    painel --> nlb
    apid & wkd --> rds & redis & s3m
    keda -->|"tamanho da fila de entrada"| redis
    keda --> wkd
    vault --> eso -->|"Secret"| apid & wkd
    irsa --> apid & wkd
    argo -->|"sync, primeiro: migrations"| job --> rds
    argo -->|"depois: deployments"| apid & wkd

    class usr,painel canal
    class apid,wkd app
    class job,keda,r53,nlb,argo,cf infra
    class eso,vault,irsa seg
    class rds,redis,s3m,s3s dados
    style k_eks fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style k_np fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

| | API (Fastify + Socket.IO) | Worker (11 workers BullMQ) |
|---|---|---|
| Escala | HPA mín. 2 / máx. 4, alvo de 80% de CPU e de memória | **KEDA** mín. 2 / máx. 4, pelo tamanho da fila de entrada: 50 mensagens por réplica, polling de 30 s, cooldown de 300 s |
| Requests / limits | 200m / 256Mi; limits 800m / 512Mi | 100m / 256Mi; limits 500m / 512Mi |
| Readiness | `/healthz` a cada 5 s, timeout 3 s, 3 falhas | probe exec do chart, a cada 30 s |
| Liveness | `/healthz` branda: a cada 30 s, 10 falhas (cerca de 5 min) | idem à readiness |
| PDB | `maxUnavailable: 1` | `maxUnavailable: 1` |
| Espalhamento | `topologySpreadConstraints` por hostname, `maxSkew 1`, `minDomains 2`, `matchLabelKeys` por `pod-template-hash` | por nó |
| Rollout | RollingUpdate `maxSurge 25%`, `maxUnavailable 0` | idem + graceful shutdown: SIGTERM fecha os 11 workers e drena os jobs em 1 a 2 s |
| Rede | Service ClusterIP; Ingress | sem Service |

Decisões de configuração, com o motivo:

- **Readiness em `/healthz`, não em `/readyz`.** O `/readyz` consulta o banco; um soluço do RDS tiraria todos os pods do
  Service, inclusive o webhook da Meta, que só depende do Redis.
- **Liveness branda.** Uma queda curta do Redis não deve levar a API a CrashLoop.
- **KEDA pela fila de entrada, não pela de saída nem por CPU.** A fila de entrada acumulou cerca de 1.500 mensagens com
  a CPU do worker em 5%: a carga é de E/S (um turno de LLM leva de 2 a 5 s). A saída tem teto por número contado no
  Redis para toda a frota, então mais pods só disputariam o mesmo balde.
- **Piso de 2 réplicas nos dois processos.** A consolidação de nós derruba um pod e o outro precisa continuar.
- **Limite de CPU da API de 400m para 800m** depois de medir *throttling* em rajadas curtas (contadores de cgroup).

### Ingress

ingress-nginx atrás de um NLB, TLS por cert-manager, DNS por external-dns. Anotações relevantes: limite de 50 conexões
por cliente; corpo de até 25 MB (uploads em base64 dentro de JSON davam 413 sem cabeçalho CORS com o padrão de 1 MB);
afinidade por cookie **restrita ao caminho do Socket.IO**, para o long-polling cair sempre no mesmo pod.

### Migrations no deploy

Um Job com a mesma imagem da API roda as migrations como hook de sync do ArgoCD, **antes** do Deployment, sem
retentativa. Sem migration nova, termina em cerca de 1 s. Job falho significa sync falho: a API não troca de imagem
("banco antes do código"). Até setembro de 2026 a migration rodava à mão depois do rollout, com o código novo sobre o
banco velho.

### GitOps

ArgoCD central, fora do cluster; ApplicationSets geram uma Application por cluster; sync automático com `prune` e
`selfHeal` (um `kubectl scale` manual é revertido em cerca de 30 s, então toda mudança passa pelo git). O rollout começa
quando o CD comita a nova `image.revision`. Como o ArgoCD é privado e não recebe webhook, a revisão nova chega por
polling: p50 de 140 s e p90 de 320 s.

## 4. CI/CD

**Não existe staging. `main` é produção e só se chega a ela pela fila de merge.**

A primeira versão da publicação automática foi executada pelo time de infraestrutura, sobre a configuração de AWS e
Kubernetes construída e testada pelo Bruno. O método de spec e teste antes de cada mudança, cobrado pelo workflow SDD,
foi estruturado por José Gomes depois da entrada em produção.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    pr["Pull request"] --> ci["CI: veredito"]
    pr --> sdd["SDD: spec, teste, vermelho antes"]
    ci & sdd --> fila["Fila de merge (reroda no SHA final)"]
    fila --> main["main"]
    main --> cd["CD"]
    cd --> alvos["alvos: o que mudou?"]
    alvos -->|"backend"| img["build com cache no ECR"] --> bump["bump de image.revision (deploy key)"] --> argo["ArgoCD: migrations, depois pods"]
    alvos -->|"frontend"| espera["espera /healthz servir o SHA novo"] --> spa["S3 + invalidação CloudFront"]
    alvos -->|"só docs"| fim["encerra em segundos"]

    class pr canal
    class ci,sdd,fila seg
    class main destaque
    class cd,alvos,img,bump,espera infra
    class argo,spa app
    class fim ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Workflow | Gatilho | Jobs e gates |
|---|---|---|
| **CI** | PR, fila de merge, chamado pelo CD | filtro por diff; typecheck + **catraca de lint** (a dívida medida só encolhe); testes do backend e do frontend em 2 fatias cada; build da imagem sem push; build obrigatório do frontend; actionlint e testes dos scripts de CI; migrations (imutabilidade, lint da nova, replay incremental e **replay do zero** num Postgres 17 com pgvector); integração com Postgres e Redis reais; E2E Playwright (só na fila de merge); `veredito` agrega tudo |
| **SDD** | PR e fila de merge | spec apontada no PR, teste obrigatório, régua de risco L1/L2/L3 (mutantes em L3), delta da spec viva, tarefa não disputada por outro PR, **teste vermelho antes** (os testes do PR precisam falhar no código da base) |
| **CD main** | push na `main` e redeploy manual | reaproveita o verde da fila no mesmo SHA; sobe só o que mudou; valida o destino (conta, região, recursos) antes de pedir credencial; API antes do front |
| **Publicar SPA na conta nova** | manual | usado na migração, em modo de simulação por padrão |

Detalhes do CD:

1. **Alvos**: compara a revisão no ar (`revision` do `/healthz` para a API, um arquivo de revisão para a SPA) com o SHA.
   Merge só de documentação termina em segundos.
2. **Imagem**: buildx com cache de camadas no próprio ECR (só a `main` grava o cache); o argumento com o SHA fica depois
   das dependências para não invalidar a camada do `npm ci`.
3. **Bump**: commit da nova `image.revision` por deploy key (único ator com bypass do ruleset), até 5 tentativas, com
   **guarda anti-regressão**: só grava se a revisão no ar for ancestral da nova.
4. **Front**: espera o `/healthz` servir o SHA novo 5 vezes seguidas antes de publicar. Isso eliminou a janela de 5 a
   10 minutos de 404 em rota nova, quando o front subia antes da API.
5. **Cache da SPA**: assets imutáveis por 1 ano, `index.html` por 60 s, widget por 5 min, arquivo de revisão sem cache.

Segurança do pipeline: nenhum job que assume a role AWS declara `environment:` (mudaria o `sub` do token e a trust
restrita à `main` recusaria); permissões começam vazias e cada job declara as suas; um deploy por vez, sem cancelar o
que está em curso; PR cancela o run anterior, a fila e o CD nunca.

### Ruleset e fila de merge

PR obrigatória, checks obrigatórios `veredito` e `sdd`, sem deleção nem force-push na `main`. Fila de merge com
agrupamento ALLGREEN, até 5 entradas por vez, espera de 1 min e timeout de 30 min. O autor mergeia a própria PR quando
os dois checks estão verdes: o check verde é a aprovação.

### Tempos medidos (54 PRs, fim de setembro a início de outubro de 2026)

| Trecho | p50 | p90 |
|---|---|---|
| CI da PR | 2,6 min | 3,3 min |
| CD (merge → produção) | 5,4 min | 8,4 min |
| Push da PR → produção | 10,8 min | 14,8 min |

A otimização seguinte (suítes e imagem em paralelo, teto de tempo em todo job, CD só do que mudou, E2E sem instalar
pacotes do sistema, cache de camadas) mirava CI de cerca de 1,5 min e CD sem código abaixo de 30 s.

### Dependências

Alertas do Dependabot ligados; o pull request automático de segurança foi desligado de propósito em outubro de 2026,
para a correção passar pelos mesmos gates de qualquer mudança. Vulnerabilidades corrigidas no lock (`npm audit` com
zero achados no backend em setembro de 2026).

## 5. Imagens

- **Backend**: Dockerfile multi-stage; a mesma imagem serve API (`server`) e worker (`worker`).
- **Frontend**: build Vite da SPA e, separado, o build IIFE do widget de webchat; servidos pelo CloudFront.
- **Local**: `docker-compose` de referência com Postgres e Redis; a regra do repositório é validar localmente com
  typecheck e testes, e provar runtime em produção depois do merge.

## 6. Feature flags

18 flags validadas no boot (Zod, junto com 75 variáveis de ambiente). Feature arriscada nasce atrás de flag, ligada nos
dois deployments quando afeta API e worker, com rollback documentado. Exemplos em produção: login por senha (desligado,
o SSO é a única porta), BSUID, distribuição justa, escopo por fila, permissões de menu, Ações de Código, mídia no
webchat, NPS, aviso a quem espera na fila, transcrição de áudio, visão de imagem, ticket do bot no CRM, guarda de
atendimento, ligação de voz (por linha), export ao Data Warehouse, modo manutenção.

## 7. Otimização de custo

O custo de infraestrutura ficou **bem abaixo da média de mercado** para uma ferramenta desse tipo e bem menor que o da
plataforma paga que o DescoFlow substituiu. As alavancas:

| Técnica | Efeito |
|---|---|
| Right-sizing provado com carga | RDS `db.t4g.small` e Redis `cache.t4g.small` (Graviton), validados com carga sintética de 50× o pico e CPU abaixo de 15% |
| Multi-AZ no lugar de Aurora | failover automático pelo mesmo custo de um Aurora sem réplica |
| Worker escalado pela fila (KEDA, 2 a 4 réplicas) | réplica extra só quando há mensagem acumulada, não por CPU |
| Consolidação de nós pelo Karpenter | remover uma anotação que impedia a consolidação liberou um nó grande ocioso |
| Tags de custo por aplicação e rateio de nós por namespace | custo do produto medido, não estimado |
| Modelo de IA por tarefa | modelo de raciocínio rápido (Gemini 2.5 Flash) para vendas; avaliação com juiz LLM de baixo custo por rodada (mais de mil conversas em cerca de 25 min) |
