# 07 — Observabilidade e operação

> Retrato de novembro de 2026.

## 1. Sinais

| Sinal | Fonte | Uso |
|---|---|---|
| Logs de aplicação | Pino em JSON no stdout, nível `info` em produção (debug só com ambiente de desenvolvimento explícito) | uma linha por requisição com tempo de resposta; erros com stack só no log |
| Access log do ingress | ingress-nginx, retido alguns dias nos nós | contagem por status e por rota, percentis de latência, reconstrução da presença de um atendente |
| Saúde | `/healthz` (status, horário e **revisão do build**) e `/readyz` (`PING` no Redis e `SELECT 1` no banco) | prova de deploy e prontidão |
| Métricas de pod | metrics-server, contadores de cgroup (`nr_throttled`, pico de memória), agente do CloudWatch no cluster | capacidade, throttling, réplicas disponíveis, reinícios |
| Banco | Performance Insights, `pg_stat_statements`, métricas nativas do RDS | consultas caras, conexões, latência de escrita |
| Filas | tamanho de `wait` + `prioritized` por fila, jobs falhos, chaves despejadas do Redis | gargalo e perda de job |
| Produto | Analytics do painel (mediana, p90, pior caso, nunca média sozinha) | operação do atendimento |
| Vulnerabilidades | Amazon Inspector sobre a imagem no ECR | CVE novo com correção ou exploit público |

## 2. Alarmes

Os alarmes disparam por **sustentação** (3 períodos de 5 min), nunca por pico; dado ausente conta como "não violado";
não existe nível informativo. Limiares calibrados com 6 dias de dados reais (CPU p95 do banco em 11%, até 51 conexões,
Redis a menos de 3% de memória).

| Gravidade | Critério | Alarmes |
|---|---|---|
| **Crítico** | o sistema para ou perde dado | disco livre do RDS < 1 GB · memória do Redis > 80% (com `noeviction`, Redis cheio recusa jobs) · API ou worker com **0 réplicas por 3 min** |
| **Atenção** | vai parar se ninguém agir | CPU do RDS > 80% por 15 min · memória livre do RDS < 200 MB · conexões > 180 (limite perto de 200) · latência de escrita > 300 ms · CPU do Redis > 80% · mais de 3 reinícios em 15 min · 5xx > 5% por 15 min · certificado vencendo em menos de 14 dias |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    cw["Alarmes CloudWatch"] --> sns["Tópico SNS do projeto"]
    insp["Amazon Inspector"] --> sns
    sns --> lam["Lambda formatadora"]
    lam --> th["Thread no canal de alertas do Slack (abre e resolve na mesma thread)"]
    lam -->|"só crítico"| mail["E-mail para dois responsáveis"]
    rev["Revisão quinzenal automática (segunda, 09h)"] --> th

    class cw,lam,rev obs
    class insp seg
    class sns infra
    class th,mail canal
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

- Cada mensagem segue o molde **Problema / Fato / Impacto / Ação / Unidade**, traz o link do alarme e uma frase pronta
  para pedir a investigação a um agente de IA.
- O "resolvido" chega na mesma thread.
- Segurança: falha crítica nova na imagem, com correção ou exploit público, vira uma mensagem diária agrupada por pacote.
- **Revisão quinzenal** no mesmo canal, em três blocos: alertas, segurança e custo.

Alertas de produto, separados da infraestrutura:

- **Alerta de demora por fila**: varredura de 1 min; avisa o supervisor com o tempo do mais antigo e quantos atendentes
  estão disponíveis; cooldown; nada fora do expediente. Desde novembro de 2026 pode ir também ao canal do Slack escolhido
  pela fila, junto com a lista diária de conversas para reabrir.
- **Conversa ativa parada há 24 h**: aviso sem repetição; nada encerra conversa com atendente.

## 3. Runbook

O runbook é a fonte única de lições, armadilhas e procedimentos. Ele saiu do guia operacional em outubro de 2026 (50
lições, cada uma com âncora estável) e é atualizado no mesmo PR de qualquer mudança grande ou incidente; quando a
mudança não afeta o runbook, o PR declara isso.

| Parte | Conteúdo |
|---|---|
| Sistema | contas, clusters, onde fica cada coisa, como acessar o banco de produção |
| Tarefas | deploy, redeploy manual, migration no deploy, pré-escalar para evento, garantias para SQL, regras do pipeline, superfícies de documentação |
| Falhas | árvores de decisão para deploy vermelho ou sumido, tela nova com 404, 429 e atendente desconectada, job sumido ou duplicado, "Failed to fetch" em upload |
| Observabilidade | alarmes, limiares, para onde vão, revisão quinzenal |
| Armadilhas por domínio | Redis e BullMQ, Postgres e SQL, API, Meta e canais, CRM, bots e IA, atendimento, webchat, frontend, segurança, deploy e infra |

Exemplos de procedimentos:

| Situação | Procedimento |
|---|---|
| Tela nova dá 404 | 401 prova que a rota existe; 404 indica imagem antiga no ar; conferir a revisão no `/healthz` |
| Deploy não aconteceu | um merge pode não gerar run de CD (evento de push perdido); redisparo manual e conferência da revisão |
| Evento grande de disparo | pré-escalar o worker por PR, porque o autoscaling reage em 30 a 60 s; tetos medidos: até 50 envios concorrentes (cerca de 62 msg/s) contra 80 msg/s por número |
| Job sumido | olhar primeiro o contador de chaves despejadas do Redis |
| "Mandei mensagem e nada aconteceu" | quase sempre uma conversa antiga ativa capturando o inbound daquele contato; arquivar a conversa presa |

## 4. Procedimentos de validação em produção

Seis procedimentos numerados e reutilizáveis. Os scripts rodam dentro do pod da API, só leem e escapam a saída
compactada; cada execução gera um **relatório datado e imutável** (mais de 20 relatórios entre agosto e setembro de
2026).

| Procedimento | Pergunta | Método |
|---|---|---|
| 1. Segurança e exposição | "Onde estão os riscos reais?" | auditor de IA sem contexto, 19 domínios, prova do caminho até o impacto (ver [06-seguranca-e-privacidade.md](06-seguranca-e-privacidade.md)) |
| 2. Infraestrutura | "Até onde a carga chegou e onde está o teto?" | etapas de acesso, Kubernetes (consumo, throttling, HPA, KEDA, PDB, espalhamento), API pelo access log, banco, Redis e filas, jobs falhos, pipeline, AWS e frontend; declara o que **não** foi medido; catálogo de cerca de 30 falsos alarmes já descartados |
| 3. Distribuição de lead e funil das filas | "Por que este lead foi para esta pessoa?" | funil por fila em 11 seções; reconstrução da presença pelo access log; lacunas da base de conhecimento; atendimento dentro e fora do expediente |
| 4. Convivência multi-réplica | "N workers duplicam alguma coisa?" | antes de ligar o autoscaling: confere rate limit externo no Redis, lock por contato, idempotência e shutdown gracioso; escala por git; detector de duplicata com janela de 10 s comparado ao baseline do dia anterior; prova de em qual pod cada varredura rodou. Resultado: zero duplicatas |
| 5. Índices e varredura sequencial | "Por que a CPU do Postgres está alta?" | transação somente leitura que gera um plano com DDL comentado para revisão humana; compara o **delta** de dias, não estatística acumulada |
| 6. Qualidade do atendimento | "O aluno foi bem atendido, pela IA e pela pessoa?" | métricas mecânicas (funil por bloco, porta da fila, desfecho, NPS, abandono) + juiz LLM com régua de 1 a 5 para IA e humano (mais de mil conversas em cerca de 25 min) + leitura manual; objetivo declarado: melhorar prompt e fluxo, não avaliar pessoas |

## 5. Rotina de operação

- **Fila de tarefas**: tudo o que está em aberto vive numa pasta versionada, um arquivo por tarefa, com frente, quem
  executa (pessoa ou agente), origem e critério de aceite; o formato é checado no CI e o PR que resolve apaga o arquivo
  (cerca de 50 tarefas abertas em novembro de 2026).
- **Manuais de uso**: 48 manuais por função (atendimento, supervisão, administração, bots), atualizados no mesmo PR de
  qualquer função nova; são a base do Agente de Ajuda dentro do painel.
- **Changelog de decisões**: só decisão de arquitetura ou regra nova de processo; entradas antigas não se reescrevem.
- **Modo manutenção**: uma chave no Redis faz a API responder 503 em pt-BR com `Retry-After` para escritas, mantendo
  leitura, health e tempo real; criado para a migração de conta.
- **Pré-escala para eventos** e **disparo manual do CD** como procedimentos documentados, não improviso.
