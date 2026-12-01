# 02 — Arquitetura

> Retrato de novembro de 2026. Diagramas em Mermaid; nomes de recursos reais foram substituídos por descrições.

## 1. Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    lead(["Lead ou aluno"])
    atend(["Atendente, supervisor, admin"])
    subgraph meta["Meta   "]
        wa["WhatsApp Cloud API"]
        ig["Instagram e Messenger"]
        voz["Calling API (voz)"]
        capi["Conversions API"]
    end
    tg["Telegram Bot API"]
    site["Sites da empresa (widget de webchat)"]
    df["DescoFlow"]
    llm["Provedores de LLM: OpenAI, Anthropic, Gemini"]
    gs["Google Sheets e OIDC do Google"]
    crm["CRM interno Zé Spot"]
    tk["Sistema de tickets do CS"]
    dw["Data Warehouse (Snowflake)"]
    gads["Google Ads"]
    contratos["API de contratos (matrícula)"]
    slack["Slack"]

    lead --> wa & ig & tg & site
    wa & ig & tg & site --> df
    df --> wa & ig & tg
    atend -->|"painel web e WebRTC"| df
    df <--> voz
    df --> llm
    df --> gs
    crm -->|"disparo de template"| df
    df -->|"status e eventos de ticket"| crm
    df -->|"abre ticket"| tk
    df -->|"export horário"| dw
    df --> capi & gads
    df --> contratos
    df --> slack

    class lead,atend,wa,ig,voz,tg,site canal
    class df destaque
    class llm ia
    class dw dados
    class gs,crm,tk,gads,contratos,capi ext
    class slack obs
    style meta fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O DescoFlow fica entre os canais de mensagem e os sistemas internos. Do lado de fora entram leads (por canais), o
time de atendimento (pelo painel) e o CRM (pelo gateway). Do lado de dentro saem respostas aos canais, tickets,
eventos ao CRM, eventos de conversão de anúncio e o export ao Data Warehouse.

## 2. Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph clientes["Clientes   "]
        spa["SPA React (painel)"]
        widget["Widget webchat (Shadow DOM)"]
        canais["Webhooks Meta e Telegram"]
        crmgw["CRM (gateway de envio)"]
    end

    subgraph api["Processo API (Fastify 5 + Socket.IO), 2 a 4 réplicas   "]
        auth["auth: SSO Google, JWT, RBAC, permissões de menu"]
        rotas["44 módulos de domínio (routes + service)"]
        wh["webhooks: HMAC, dedup, enfileira"]
        rt["realtime: Socket.IO com redis-adapter"]
        mm["modo manutenção e rate limit por sessão"]
    end

    subgraph worker["Processo worker (11 workers BullMQ), 2 a 4 réplicas via KEDA   "]
        inb["inbound-worker"]
        eng["bot engine: 29 executores, IA, RAG, STT, visão"]
        outb["outbound-worker: teto por número"]
        camp["campaign-worker"]
        tim["bot-resume, bot-inactivity, auto-timeout, snooze"]
        sweep["conversation-sweep, quick-reply-sweep, meta-health"]
        exp["snowflake-export"]
    end

    subgraph g_dados["Dados   "]
        pg[("PostgreSQL 17 + pgvector")]
        redis[("Redis 7: filas, sessão do bot, presença, dedup, baldes")]
        s3[("S3: mídia e assets")]
    end

    spa --> auth --> rotas
    widget --> rotas
    canais --> wh --> redis
    crmgw --> rotas
    rotas --> pg
    rotas --> redis
    rotas --> s3
    rt <--> redis
    spa <-->|"WebSocket"| rt
    redis --> inb --> eng
    eng --> pg
    eng --> outb
    outb --> canaisout["Canais externos"]
    camp --> outb
    tim --> eng
    exp --> dwbucket["Bucket de pouso do Data Warehouse"]
    worker -->|"redis-emitter"| redis

    class spa,widget,canais,canaisout canal
    class crmgw ext
    class auth,mm,wh seg
    class rotas,rt,inb,outb,camp,tim,sweep,exp app
    class eng destaque
    class pg,redis,s3,dwbucket dados
    style clientes fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style api fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style worker fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style g_dados fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Decisões estruturais

| Decisão | Motivo | Consequência |
|---|---|---|
| **Dois processos, mesma imagem** (API e worker) | a carga real é de E/S e de fila, não de HTTP | escala e deploy independentes; o CD promove as duas juntas |
| **Webhook nunca toca o banco** | a Meta reenvia se a resposta demora; o banco pode oscilar | responde 200 em milissegundos; todo trabalho é assíncrono |
| **Sem ORM**: driver `pg` + query builder próprio no estilo PostgREST | o código nasceu sobre Supabase e já usava essa API; controle total do SQL | migrations em SQL puro; regra "SQL se prova em Postgres real" |
| **Motor de bots próprio** | fluxos não podiam depender de ferramenta externa | o mesmo motor serve produção, simulador e agente construtor |
| **Realtime por Redis** (adapter na API, emitter no worker) | o worker não tem servidor HTTP e há várias réplicas da API | eventos sobrevivem a deploy e troca de nó |
| **Single-tenant** | o cliente é a própria empresa | sem coluna de organização; separação por unidade de negócio |
| **Módulos removíveis por unidade de negócio** | o código comum não pode ramificar por BU | manifesto por BU e gate de CI que reprova o comum citando o módulo |

## 3. Fluxos principais

### 3.1 Mensagem recebida até a resposta do bot ou da IA

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Canal
        participant L as Lead
        participant M as Meta Cloud API
    end
    box rgb(220,252,231) DescoFlow
        participant A as API (webhook)
        participant R as Redis
        participant W as inbound-worker
        participant P as PostgreSQL
        participant E as Bot engine
        participant O as outbound-worker
    end
    box rgb(243,232,255) IA
        participant IA as Provedor de LLM
    end

    L->>M: mensagem
    M->>A: webhook assinado (HMAC-SHA256)
    A->>A: valida assinatura no corpo cru
    A->>R: enfileira em inbound-messages
    A-->>M: 200 em milissegundos
    R->>W: job
    W->>R: dedup por ID da mensagem (SET NX, 48 h)
    W->>P: upsert do contato (BSUID e variantes do 9º dígito)
    W->>P: busca ou cria conversa e grava mensagem (chave única)
    alt conversa nova
        W->>E: Master Bot escolhe o bot pela primeira regra que casa
    end
    W->>E: executa o fluxo sob lock por contato (sessão no Redis)
    E->>IA: turno da IA com ferramentas (RAG, Sheets, HTTP)
    IA-->>E: resposta e ação estruturada
    E->>E: guardas de mecanismo (contrato, link, idioma, rendição)
    E->>O: enfileira resposta em outbound-messages
    O->>R: confere teto por número (balde no Redis)
    O->>M: envia
    M-->>L: resposta
    O->>P: grava ID do provedor (guarda de idempotência)
    W-->>A: evento via redis-emitter para o painel
```

Detalhes que este fluxo garante:

- Falha no processamento apaga a marca de dedup antes do retry, para o retry nunca ser confundido com duplicata.
- O motor só roda se a conversa está com o bot; com atendente, a mensagem vai ao painel em tempo real.
- O envio confere se a mensagem já tem ID do provedor antes de enviar: um retry nunca reenvia ao lead.

### 3.2 Transbordo para fila humana e distribuição justa

```mermaid
sequenceDiagram
    autonumber
    box rgb(220,252,231) DescoFlow
        participant E as Bot engine
        participant Q as Serviço de filas
        participant P as PostgreSQL
        participant R as Redis (presença)
    end
    box rgb(224,242,254) Atendimento
        participant S as Painel do atendente
    end

    E->>Q: bloco transfer para a fila
    Q->>P: fila aberta ou segura até abrir?
    alt fila fechada que não aceita espera
        Q->>E: volta ao início do fluxo do bot dono da fila
    else fila aberta
        Q->>P: conversa entra no fim da fila (FIFO)
        Q->>R: quem está elegível agora? (presença, pausa por fila, vaga)
        Q->>P: UPDATE atômico que só atribui se a conversa ainda está na fila e o agente ainda tem vaga
        alt claim ganho
            P-->>Q: conversa atribuída
            Q->>S: notificação, som e toast via Socket.IO
        else ninguém elegível
            Q-->>Q: conversa espera, alerta de demora a cada minuto para o supervisor
        end
    end
```

Critério de escolha: menos conversas ativas, depois quem recebeu o último lead há mais tempo, depois prioridade,
depois ID (determinismo). Detalhe em [12-filas-e-distribuicao.md](12-filas-e-distribuicao.md).

### 3.3 Disparo pelo CRM (gateway)

```mermaid
sequenceDiagram
    autonumber
    box rgb(245,245,244) CRM
        participant C as CRM Zé Spot
    end
    box rgb(220,252,231) DescoFlow
        participant G as Gateway de envio
        participant R as Redis
        participant P as PostgreSQL
        participant O as outbound-worker
    end
    box rgb(224,242,254) Canal
        participant M as Meta Cloud API
    end

    C->>G: template por nome + variáveis + chave de API
    G->>G: valida template aprovado, linha conectada, variáveis completas
    G->>R: claim de idempotência por campanha, destinatário e template
    G->>P: guarda de atendimento: lead em conversa recebe marketing?
    alt lead em atendimento e template de marketing
        G-->>C: recusado como in_attendance
    else liberado
        G->>R: enfileira com prioridade abaixo da conversa
        G-->>C: aceito
        R->>O: job
        O->>M: envia template (componentes montados pelo builder único)
        M-->>O: status (sent, delivered, read, failed)
        O->>C: evento de status com o erro real da Meta na falha
    end
```

### 3.4 Export ao Data Warehouse

```mermaid
sequenceDiagram
    autonumber
    box rgb(220,252,231) DescoFlow
        participant J as snowflake-export (job repetível de 1 h)
        participant P as PostgreSQL
    end
    box rgb(254,243,199) Plataforma de dados
        participant S as Bucket de pouso do lake
        participant D as Dataverse (ingestão diária)
        participant B as BI e time de dados
    end

    J->>P: lê watermark por tabela
    J->>P: fatos incrementais por watermark, configuração como snapshot
    J->>S: NDJSON.gz particionado por dia + manifesto por rodada
    J->>P: avança watermark só depois de gravar
    D->>S: COPY dos arquivos (ignora o manifesto)
    D->>D: confere linhas carregadas contra a soma dos manifestos
    B->>D: consulta tabelas e views de consumo
```

### 3.5 Ligação de voz pelo WhatsApp

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Atendente
        participant At as Navegador do atendente
    end
    box rgb(220,252,231) DescoFlow
        participant A as API
    end
    box rgb(245,245,244) WhatsApp
        participant M as Meta Calling API
        participant L as Lead (WhatsApp)
    end

    At->>A: ligar (conversa com permissão do lead)
    A->>M: consulta permissão ao vivo
    At->>At: cria oferta WebRTC e espera coleta de ICE (até 3 s)
    At->>A: SDP em blob único
    A->>M: inicia chamada com o SDP
    M->>L: toca no WhatsApp
    L-->>M: atende
    M->>A: webhook com SDP de resposta
    A->>At: Socket.IO entrega a resposta
    At->>L: áudio por WebRTC
    L-->>At: áudio por WebRTC
    At->>A: encerrar
    A->>M: encerra na Meta (chamada pendurada custa)
    A->>L: pesquisa de qualidade do áudio (sim ou não)
```

## 4. Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph gh["GitHub   "]
        repo["Repositório privado"]
        ci["Actions: CI, SDD, CD"]
        mq["Fila de merge"]
    end

    subgraph aws["Conta AWS dedicada (us-west-2)   "]
        ecr["ECR: imagem única"]
        subgraph eks["EKS 1.35 (endpoint privado)   "]
            subgraph np["NodePool dedicado: 2 x t3a.medium   "]
                apid["Deployment API: HPA 2 a 4"]
                wkd["Deployment worker: KEDA 2 a 4"]
            end
            ing["ingress-nginx atrás de NLB, cert-manager, external-dns"]
            eso["External Secrets Operator"]
            keda["KEDA"]
            job["Job de migrations (hook de sync)"]
        end
        rds[("RDS PostgreSQL 17 Multi-AZ")]
        ec[("ElastiCache Redis 7.1, TLS")]
        s3m[("S3: mídia")]
        s3s[("S3: SPA")]
        cf["CloudFront"]
        ses["SES v2"]
        cw["CloudWatch, SNS, Lambda formatadora"]
        r53["Route 53: zona filha da API"]
    end

    vault["Vault"]
    argo["ArgoCD central (GitOps)"]
    slack["Slack: canal de alertas"]

    repo --> mq --> ci
    ci -->|"OIDC, push"| ecr
    ci -->|"bump de image.revision por deploy key"| repo
    argo -->|"polling do repositório"| repo
    argo -->|"sync: secrets, migrations, deployments"| eks
    ci -->|"build e upload"| s3s --> cf
    eso --> vault
    apid & wkd --> rds & ec & s3m
    apid --> ses
    keda -->|"tamanho da fila de entrada"| ec
    r53 --> ing --> apid
    cw --> slack

    class repo,ci,mq,ecr,ing,keda,job,cf,ses,r53,argo infra
    class apid,wkd app
    class eso,vault seg
    class rds,ec,s3m,s3s dados
    class cw,slack obs
    style gh fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style aws fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style eks fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style np fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

Configuração detalhada em [05-infraestrutura-e-deploy.md](05-infraestrutura-e-deploy.md).

## 5. Estado e onde ele mora

| Dado | Onde | Tempo de vida |
|---|---|---|
| Conversas, mensagens, contatos, configuração | PostgreSQL | permanente (backup de 35 dias) |
| Filas BullMQ (11) | Redis | até o processamento; concluídos podados em 1.000, falhos em 5.000 |
| Dedup de mensagem da Meta | Redis | 48 h |
| Sessão do bot por contato | Redis | 24 h (configurável) |
| Lock de turno por contato | Redis | 30 s |
| Presença do atendente | Redis | 300 s, renovada por heartbeat de 60 s |
| Baldes de rate limit (HTTP e por número) | Redis | por janela |
| Idempotência do gateway | Redis | claim de 10 min, resultado por 24 h |
| Estado de login OIDC | Redis | 600 s, uso único |
| Mídia de conversa e assets do widget | S3 | permanente |
| Embeddings da base de conhecimento | PostgreSQL (pgvector) | permanente |

O Redis roda com política `noeviction`: o BullMQ exige que nenhuma chave seja descartada sob pressão de memória.

## 6. Realtime

- Socket.IO 4 com `@socket.io/redis-adapter` na API e `@socket.io/redis-emitter` no worker.
- Salas: lista global de conversas, uma por conversa (com checagem de acesso), uma pessoal por usuário.
- Todo evento chega embrulhado num envelope de payload; o cliente reentra nas salas a cada reconexão.
- O handshake do socket aplica a mesma regra de sessão do HTTP: usuário inexistente, desativado ou com sessão revogada
  é recusado.
- Com 2 réplicas da API, o long-polling exige afinidade de sessão; ela é feita por cookie restrito ao caminho do
  Socket.IO no ingress, sem afetar o resto da API.
