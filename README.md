<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%201-Product%20platforms-0284C7?style=flat-square" alt="Track 1: Product platforms">
<img src="https://img.shields.io/badge/project-1%20of%2018-64748B?style=flat-square" alt="Project 1 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 💬 DescoFlow

### Omnichannel AI customer service platform built on the official Meta APIs

🇧🇷 Plataforma de atendimento ao aluno com inteligência artificial, em todos os canais de mensagem

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" height="40" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/nodejs/nodejs-original.svg" height="40" alt="Node.js" title="Node.js">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/fastify/white"><img src="https://cdn.simpleicons.org/fastify" height="40" alt="Fastify" title="Fastify"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/redis/redis-original.svg" height="40" alt="Redis" title="Redis">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Anthropic Claude" title="Anthropic Claude">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/gemini-color.png" height="40" alt="Google Gemini" title="Google Gemini">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/whatsapp" height="40" alt="WhatsApp Business" title="WhatsApp Business">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Containers/ElasticKubernetesService.png" height="40" alt="Amazon EKS" title="Amazon EKS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/argocd/argocd-original.svg" height="40" alt="Argo CD" title="Argo CD">
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-creator%20and%20builder-4F46E5?style=for-the-badge" alt="my role: creator and builder">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

DescoFlow is an in-house omnichannel customer-service platform that serves students and prospects on WhatsApp,
Instagram, Messenger, Telegram and website webchat. AI agents handle the first response and hand off to human agents
when needed. Built at Descomplica, the edtech where I work as Lead AI Engineer.

🇧🇷 O DescoFlow é uma plataforma própria de atendimento omnichannel que atende alunos e interessados no WhatsApp, no
Instagram, no Messenger, no Telegram e no webchat dos sites. Agentes de IA fazem o primeiro atendimento e transferem
para atendentes humanos quando é preciso. Construído na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

The company relied on a paid third-party service platform: closed, expensive and with the data locked inside. Every
bot change depended on the vendor, nobody could explain why a lead had been routed to one agent and not another, and
the data team only saw aggregated numbers. DescoFlow replaced it with a platform the company owns, built 100% on Meta's
official APIs (WhatsApp Business Platform / Cloud API, Instagram and Messenger), with no unofficial integration, more
features and every conversation available for analytics.

🇧🇷 A empresa dependia de uma plataforma paga de atendimento de terceiros: fechada, cara e com os dados presos lá
dentro. Cada mudança num bot dependia do fornecedor, ninguém conseguia explicar por que um lead tinha ido para um
atendente e não para outro, e o time de dados só via números agregados. O DescoFlow substituiu essa plataforma por uma
solução da própria empresa, construída 100% sobre as APIs oficiais da Meta (WhatsApp Business Platform / Cloud API,
Instagram e Messenger), sem nenhuma integração não oficial, com mais recursos e todas as conversas disponíveis para
análise.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    a["💬 Lead or student writes on any channel"] --> b["🤖 AI agent answers from official sources"]
    b --> c["🎧 Fair routing to a human agent, chat or voice"]
    b --> e["🎫 Support ticket"]
    c --> f["📊 Data warehouse"]
    class a canal
    class b destaque
    class c,e app
    class f dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Webhooks only validate and enqueue; workers resolve contact and conversation and run a custom flow engine with
multi-provider AI agents that use RAG over the official course, pricing and policy content, with engine-level
guardrails against invented prices and links. When a human is needed, an atomic claim in PostgreSQL assigns the agent
who has been idle longest with the fewest open conversations. The same platform sends marketing's WhatsApp campaigns and
exports every conversation to the data warehouse through an hourly ELT.

🇧🇷 Os webhooks só validam e enfileiram; os workers resolvem contato e conversa e executam um motor de fluxos próprio,
com agentes de IA multi-provedor que fazem RAG sobre o conteúdo oficial de cursos, preços e regras, e guardas no motor
contra preço e link inventados. Quando precisa de uma pessoa, um claim atômico no PostgreSQL escolhe o atendente livre
há mais tempo e com menos conversas. A mesma plataforma envia as campanhas de WhatsApp do marketing e exporta todas as
conversas para o data warehouse por um ELT horário.

### Results · Resultados

- **Replaced the paid service platform**, including as the channel for the company's WhatsApp campaigns.<br>🇧🇷 **Substituiu a plataforma paga** de atendimento, inclusive como canal das campanhas de WhatsApp da empresa.
- **9 service fronts** live across 4 business units (test prep, short courses, graduate programs and corporate solutions), each with its own AI agent, human team and rules.<br>🇧🇷 **9 frentes de atendimento** no ar em 4 unidades de negócio (pré-vestibular, cursos livres, pós-graduação e soluções corporativas), cada uma com agente de IA, equipe humana e regras próprias.
- **9 AI agents in production**, each evaluated against hundreds of simulated conversations before going live.<br>🇧🇷 **9 agentes de IA em produção**, cada um avaliado com centenas de conversas simuladas antes de ir ao ar.
- **5 messaging channels plus WhatsApp voice calls** straight from the agent's browser (WebRTC + Meta Calling API).<br>🇧🇷 **5 canais de mensagem e ligação de voz pelo WhatsApp** direto do navegador do atendente (WebRTC + Meta Calling API).
- **Live migration to a dedicated AWS account** with zero message loss: 7 min 43 s of paused writes, reads kept online throughout.<br>🇧🇷 **Migração ao vivo para uma conta AWS dedicada** sem perder nenhuma mensagem: 7 min 43 s de escrita pausada, leitura mantida no ar durante a troca.
- Infrastructure cost **well below the market average** for a tool of this kind, and well below the paid platform it replaced.<br>🇧🇷 Custo de infraestrutura **bem abaixo da média de mercado** para uma ferramenta desse tipo e bem menor que o da plataforma paga que substituiu.

### My role · Meu papel

I conceived and built DescoFlow: the product vision, the architecture, the flow engine and the AI agent layer with its
guardrails, the channel integrations on Meta's official APIs, fair queue distribution, voice calls, the campaign
gateway, the hourly ELT export, the AWS infrastructure configuration and both production migrations (dedicated database
and dedicated AWS account). After go-live, colleagues joined to maintain and evolve it: José Gomes structured the
engineering method (spec and test before every change, enforced by CI) and the ticket integration with the CRM; Thiago
built the human-service improvements in October and November 2026 (queue dashboard, unread conversations, message
quoting, attachments, snoozed conversations and per-queue Slack alerts); the infrastructure team executed the first
version of automated delivery on configuration I built and tested. I developed it paired with an AI coding assistant
(Claude Code) under human-approval rules.

🇧🇷 Idealizei e construí o DescoFlow: a visão do produto, a arquitetura, o motor de fluxos e a camada de agentes de IA
com suas guardas, as integrações de canal sobre as APIs oficiais da Meta, a distribuição justa das filas, a ligação de
voz, o gateway de campanhas, o export ELT horário, a configuração da infraestrutura na AWS e as duas migrações de
produção (banco dedicado e conta AWS dedicada). Depois da entrada em produção, colegas passaram a manter e evoluir a
plataforma: José Gomes estruturou o método de engenharia (spec e teste antes de cada mudança, cobrados pelo CI) e a
integração de chamados com o CRM; Thiago construiu as melhorias do atendimento humano em outubro e novembro de 2026
(painel da fila, conversas não lidas, citação de mensagens, anexos, conversas adiadas e alertas no Slack por fila); o
time de infraestrutura executou a primeira versão da publicação automática sobre a configuração que construí e testei.
Desenvolvi em par com um assistente de programação por IA (Claude Code), sob regras de aprovação humana.

### Skills · Habilidades demonstradas

- Software and cloud architecture (AWS, Kubernetes).<br>🇧🇷 Arquitetura de software e de nuvem (AWS, Kubernetes).
- Applied generative AI: agents with tool use, RAG, guardrails and evaluation.<br>🇧🇷 IA generativa aplicada: agentes com tool use, RAG, guardas e avaliação.
- Full-stack development in TypeScript (Node.js, React).<br>🇧🇷 Desenvolvimento full stack em TypeScript (Node.js, React).
- Data engineering: hourly ELT to the data warehouse.<br>🇧🇷 Engenharia de dados: ELT horário para o data warehouse.
- Meta Business Platform integration (WhatsApp Cloud API, Instagram, Messenger, Calling API).<br>🇧🇷 Integração com a Meta Business Platform (WhatsApp Cloud API, Instagram, Messenger, Calling API).
- Security and data protection (LGPD).<br>🇧🇷 Segurança da informação e proteção de dados (LGPD).
- Production operations and SRE: monitoring, alerting, incident runbooks, zero-loss migrations.<br>🇧🇷 Operação em produção e SRE: monitoramento, alertas, runbooks de incidente, migrações sem perda.
- Technical leadership and software quality: automated tests, CI gates, documentation.<br>🇧🇷 Liderança técnica e qualidade de software: testes automatizados, gates de CI, documentação.
- AI-assisted development with governance.<br>🇧🇷 Desenvolvimento assistido por IA com governança.

### Status · Status

**In production** since July 2026. Snapshot as of November 2026.

🇧🇷 **Em produção** desde julho de 2026. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

TypeScript monorepo with two processes from the same image: a **Fastify 5 + Socket.IO** API and a worker running **11
BullMQ workers** on Redis. Webhooks from the WhatsApp Cloud API (multiple lines per account), Instagram, Messenger,
Telegram and a custom Shadow DOM webchat return 200 without touching the database and enqueue; the worker deduplicates,
resolves contact and conversation, runs the **custom flow engine** (29 blocks, inbound router, Redis-backed session) and
the **multi-provider AI agents** (OpenAI, Anthropic, Gemini) with RAG over local and external pgvector, Google Sheets and
HTTP as tools, under engine-level guardrails (per-turn output contract against injection, link repair, forced search,
language). Human queues use **fair distribution through an atomic claim** in Postgres; voice calls go through the Meta
Calling API over WebRTC; a dispatch gateway serves the CRM; 15 tables are exported hourly to the data warehouse via ELT.
It runs on **EKS** in a dedicated AWS account (RDS PostgreSQL 17 Multi-AZ, ElastiCache, S3 + CloudFront, IRSA, External
Secrets + Vault, KEDA, Karpenter), with GitOps through Argo CD, `main` = production via merge queue, and **SDD + TDD
enforced by CI gates**.

🇧🇷 Monorepo TypeScript com dois processos da mesma imagem: uma API **Fastify 5 + Socket.IO** e um worker com **11
workers BullMQ** sobre Redis. Webhooks de WhatsApp Cloud API (várias linhas por conta), Instagram, Messenger, Telegram e
de um webchat próprio em Shadow DOM respondem 200 sem tocar o banco e enfileiram; o worker deduplica, resolve contato e
conversa, roda o **motor de fluxos próprio** (29 blocos, roteador de entrada, sessão no Redis) e os **agentes de IA
multi-provedor** (OpenAI, Anthropic, Gemini) com RAG em pgvector local e externo, Google Sheets e HTTP como ferramentas,
sob guardas de mecanismo (contrato de saída por turno contra injeção, reparo de link, busca forçada, idioma). Filas
humanas com **distribuição justa por claim atômico** no Postgres, ligação de voz pela Meta Calling API via WebRTC,
gateway de disparo para o CRM, export horário de 15 tabelas ao data warehouse por ELT. Roda em **EKS** numa conta AWS
dedicada (RDS PostgreSQL 17 Multi-AZ, ElastiCache, S3 + CloudFront, IRSA, External Secrets + Vault, KEDA, Karpenter),
com GitOps por Argo CD, `main` = produção pela fila de merge e **SDD + TDD cobrados por gates de CI**.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph CH["Channels and users   "]
        wa["WhatsApp Cloud API (multi-line)"]
        igm["Instagram Direct and Messenger"]
        tgw["Telegram and webchat widget (Shadow DOM)"]
        spa["React console (agents, supervisors, admins)"]
    end
    subgraph SEC["Edge security and secrets   "]
        hmac["HMAC-SHA256 and secret token"]
        sso["Google SSO (OIDC + PKCE), JWT, RBAC"]
        rl["Session rate limit, Zod, CSP"]
        vault["Vault + External Secrets, IRSA, AES-256-GCM vault"]
    end
    subgraph APP["Application   "]
        api["Fastify 5 API + Socket.IO (HPA 2-4)"]
        wk["BullMQ worker, 11 workers (KEDA 2-4)"]
        eng["Flow engine (29 blocks) + Master Bot"]
        sbx["QuickJS sandbox (code actions)"]
    end
    subgraph AI["AI layer   "]
        agt["AI agents: tool use, RAG, STT, vision, guardrails"]
        llm["OpenAI, Anthropic, Gemini"]
        kb[("pgvector and Google Sheets knowledge")]
    end
    subgraph DATA["Data   "]
        pg[("RDS PostgreSQL 17 Multi-AZ + pgvector")]
        redis[("ElastiCache Redis 7: queues, session, dedup")]
        s3[("S3: media")]
    end
    subgraph EXT["External integrations   "]
        meta["Meta Calling, Conversions, Pricing APIs"]
        crm["Zé Spot CRM (gateway) and CS ticketing"]
        dw[("Data warehouse (Snowflake via lake)")]
        gads["Google Ads"]
    end
    subgraph INFRA["Cloud and delivery   "]
        eks["EKS 1.35, Karpenter NodePool, KEDA"]
        ingress["ingress-nginx + NLB, cert-manager"]
        cicd["GitHub Actions (OIDC), ECR, Argo CD"]
        cdn["S3 + CloudFront (SPA)"]
    end
    subgraph OBS["Observability   "]
        cw["CloudWatch + SNS, Amazon Inspector"]
        slack["Lambda formatter, Slack threads"]
    end

    CH -->|"webhooks and HTTPS"| SEC
    SEC --> APP
    APP <-->|"state and queues"| DATA
    APP <-->|"tool calls"| AI
    APP -->|"replies, events, hourly export"| EXT
    INFRA -.->|"runs and delivers"| APP
    APP -.->|"metrics and logs"| OBS
    EXT ~~~ OBS

    class wa,igm,tgw,spa canal
    class hmac,sso,rl,vault seg
    class api,wk,sbx app
    class eng destaque
    class agt,llm,kb ia
    class pg,redis,s3,dw dados
    class eks,ingress,cicd,cdn infra
    class cw,slack obs
    class meta,crm,gads ext
    style CH fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style SEC fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style AI fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style INFRA fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

The path of a message from channel to report: the webhook only validates and enqueues, the worker resolves contact and
conversation, the flow engine decides between answering (with AI) or handing off to a human queue, and everything
stored in PostgreSQL is exported hourly to the data warehouse.

🇧🇷 O caminho de uma mensagem, do canal até o relatório: o webhook só valida e enfileira, o worker resolve contato e
conversa, o motor de fluxos decide entre responder (com a IA) ou transferir para a fila humana, e tudo o que fica no
PostgreSQL sai de hora em hora para o data warehouse.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    lead(["Lead or student"])
    subgraph p_in["Ingress   "]
        wh["Webhook: validates HMAC, returns 200"]
        qin[("inbound-messages queue (Redis)")]
        inw["inbound-worker: 48 h dedup, contact, conversation"]
    end
    subgraph p_bot["Bot and AI   "]
        mb["Master Bot picks the bot"]
        motor["Flow engine, per-contact lock"]
        agente["AI agent: RAG, Sheets, HTTP"]
        guard["Guardrails: contract, link, language"]
    end
    subgraph p_human["Human service   "]
        filah["Human queue: atomic claim in Postgres"]
        atend["Agent in the console (Socket.IO)"]
    end
    subgraph p_out["Egress   "]
        outw["outbound-worker: per-number rate cap"]
        resp(["Reply on the channel"])
    end
    subgraph p_data["Data   "]
        pg[("PostgreSQL 17")]
        expw["Hourly export: NDJSON.gz + manifest"]
        dw[("Data warehouse")]
    end

    lead --> wh --> qin --> inw --> mb --> motor
    motor <--> agente
    agente --> guard --> motor
    motor -->|"answers"| outw
    motor -->|"needs a human"| filah --> atend --> outw
    outw --> resp
    inw & motor & atend --> pg
    pg --> expw --> dw

    class lead,resp,atend canal
    class wh,inw,mb,outw,filah,expw app
    class motor destaque
    class agente ia
    class guard seg
    class qin infra
    class pg,dw dados
    style p_in fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style p_bot fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style p_human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style p_out fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style p_data fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Backend | Node.js 20, strict TypeScript, Fastify 5, Zod, Pino | HTTP API validated on every endpoint, structured logs<br>🇧🇷 API HTTP validada em todo endpoint, log estruturado |
| Queues and state<br>🇧🇷 Filas e estado | Redis 7 (`noeviction`), BullMQ 5 | async processing, bot session, presence, dedup, rate limit<br>🇧🇷 processamento assíncrono, sessão do bot, presença, dedup, rate limit |
| Database<br>🇧🇷 Banco | PostgreSQL 17 + pgvector, `pg` + custom query builder, node-pg-migrate in plain SQL | operational data and embeddings, no ORM<br>🇧🇷 dados operacionais e embeddings, sem ORM |
| Real time<br>🇧🇷 Tempo real | Socket.IO 4 with redis-adapter and redis-emitter | live inbox across replicas and from the worker<br>🇧🇷 inbox ao vivo entre réplicas e a partir do worker |
| AI<br>🇧🇷 IA | OpenAI, Anthropic and Gemini SDKs; Whisper; pgvector; Google Sheets API | agents with tools, RAG, transcription, vision<br>🇧🇷 agentes com ferramentas, RAG, transcrição, visão |
| Sandbox | quickjs-emscripten (WASM) | user code with no network and no secrets<br>🇧🇷 código de usuário sem rede nem segredos |
| Voice<br>🇧🇷 Voz | WebRTC in the browser + Meta Calling API | WhatsApp calls without a physical phone<br>🇧🇷 ligação pelo WhatsApp sem telefone físico |
| Frontend | React 18, Vite, TanStack Query, shadcn/ui + Tailwind, React Flow | agent console and visual bot builder<br>🇧🇷 painel e construtor visual de bots |
| Widget | plain TypeScript in Shadow DOM, IIFE build | chat embeddable in the websites<br>🇧🇷 chat embutível nos sites |
| Cloud<br>🇧🇷 Nuvem | AWS EKS, Karpenter, KEDA, RDS Multi-AZ, ElastiCache, S3, CloudFront, ECR, SES, Route 53 | managed hosting in a dedicated account<br>🇧🇷 hospedagem gerenciada numa conta dedicada |
| Delivery<br>🇧🇷 Entrega | GitHub Actions, merge queue, OIDC, Argo CD, Helm | `main` = production with gates and GitOps<br>🇧🇷 `main` = produção com gates e GitOps |
| Secrets<br>🇧🇷 Segredos | Vault + External Secrets, IRSA, AES-256-GCM vault | no static key in pods or CI<br>🇧🇷 nenhuma chave estática no pod nem no CI |
| Observability<br>🇧🇷 Observabilidade | CloudWatch, SNS, Lambda, Slack, Amazon Inspector | alarms by severity and CVE watch<br>🇧🇷 alarmes por gravidade e vigilância de CVEs |
| Data<br>🇧🇷 Dados | NDJSON.gz export with manifest → lake → Snowflake | hourly ELT of 15 tables<br>🇧🇷 ELT horário de 15 tabelas |
| Quality<br>🇧🇷 Qualidade | Vitest 4, Playwright, Spec Kit + OpenSpec, Python gates | SDD + TDD, mutation testing, lint ratchet<br>🇧🇷 SDD + TDD, mutantes, catraca de lint |

### Engineering highlights · Destaques de engenharia

- **Webhooks never touch the database** → Meta retries slow responses and the database can wobble → 200 in milliseconds, two-layer dedup (Redis + unique key) and no message lost on retry.<br>🇧🇷 **Webhook nunca toca o banco** → a Meta reenvia evento se a resposta demora e o banco pode oscilar → resposta 200 em milissegundos, dedup em duas camadas (Redis + chave única) e nenhuma mensagem perdida em retry.
- **KEDA on the inbound queue, not CPU** → 1,500 queued messages were measured at 5% CPU (LLM I/O-bound load) → worker scales 2 to 4 replicas on what actually delays the lead.<br>🇧🇷 **KEDA pela fila de entrada, não por CPU** → mediu-se 1.500 mensagens acumuladas com 5% de CPU (carga de E/S de LLM) → worker de 2 a 4 réplicas que escala pelo que de fato atrasa o lead.
- **Inverted priority and a per-phone-number cap** → in BullMQ a prioritized job runs later, and Meta rate-limits per number → conversations never wait behind campaigns and the cap holds across the whole fleet.<br>🇧🇷 **Prioridade invertida e teto por número de telefone** → no BullMQ job com prioridade sai depois, e a Meta limita por número → conversa nunca espera atrás de campanha e o teto vale para toda a frota.
- **Distribution by conditional UPDATE in Postgres** → API and worker assign concurrently, and counters kept outside the database can drift → atomic claim with an explainable rule (fewest conversations, longest idle).<br>🇧🇷 **Distribuição por UPDATE condicional no Postgres** → API e worker atribuem em paralelo, e contador fora do banco pode dessincronizar → claim atômico e critério explicável (menos conversas, há mais tempo sem receber).
- **AI guardrails in the engine, not the prompt** → a lead could dictate a price and 6.7% of checkout links came out with one wrong character → per-turn output contract (injection attacks resisted in 12 of 12 tests) and URL repair against the turn's sources.<br>🇧🇷 **Guardas de IA no motor, não no prompt** → um lead ditava preço e 6,7% dos links de checkout saíam com um caractere trocado → contrato de saída por turno (ataques de injeção resistidos em 12 de 12 testes) e reparo de URL contra as fontes.
- **Nothing closes a conversation on a timer** → a timeout would mark waiting customers as resolved, trigger NPS for service that never happened and hide delays → delay alerts to supervisors and honest indicators.<br>🇧🇷 **Nada encerra conversa por tempo** → um timeout marcaria como resolvido quem esperava, dispararia NPS de atendimento que não houve e esconderia a demora → alerta de demora ao supervisor e indicadores honestos.
- **`main` = production, no staging, with a gate** → without staging, every change must prove itself before reaching production, with the API live before the frontend → merge queue, CD that waits for `/healthz` to serve the new SHA and ships only what changed.<br>🇧🇷 **`main` = produção, sem staging, com porta** → sem staging, toda mudança precisa se provar antes de chegar à produção, com a API no ar antes do front → fila de merge, CD que espera o `/healthz` servir o SHA novo e sobe só o que mudou.
- **SDD + TDD enforced by machine** → manual review cannot prove a test tests anything → "red first" gate in a base-branch worktree, L1/L2/L3 risk scale and mutation testing; the first surviving mutant pointed to a login edge case, handled before it reached any user.<br>🇧🇷 **SDD + TDD cobrados por máquina** → revisão manual não prova que o teste testa algo → gate de "vermelho antes" numa worktree da base, régua L1/L2/L3 e mutantes; o primeiro mutante sobrevivente apontou um caso de borda no login, tratado antes de chegar a qualquer usuário.
- **Migrations in a Job before the code** → the schema must always be ahead of the code that uses it → "database before code" and full replay from zero in CI.<br>🇧🇷 **Migrations num Job antes do código** → o schema precisa estar sempre à frente do código que o usa → "banco antes do código" e replay do zero no CI.
- **Explicit business unit and removable modules** → 9 fronts in 4 units share one codebase → CI gate that fails shared code naming a module, and 44 legacy pieces renamed in an all-or-nothing transaction.<br>🇧🇷 **Unidade de negócio explícita e módulos removíveis** → 9 frentes de 4 unidades dividem o mesmo código → gate de CI que reprova o comum citando um módulo, e 44 peças legadas renomeadas em transação tudo-ou-nada.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor (November 2026 · novembro de 2026) |
|---|---|
| Backend modules / workers / console pages<br>🇧🇷 Módulos de backend / workers / páginas do painel | 44 / 11 / 43 |
| PostgreSQL tables / migrations<br>🇧🇷 Tabelas no PostgreSQL / migrations | 48 / ~100 |
| Bot builder blocks<br>🇧🇷 Blocos do construtor de bots | 29 |
| Service fronts / AI agents in production<br>🇧🇷 Frentes de atendimento / agentes de IA em produção | 9 / 9 |
| Automated tests in CI<br>🇧🇷 Testes automatizados no CI | 4,517 (October 2026), including integration against real Postgres and Redis and E2E<br>🇧🇷 4.517 (outubro de 2026), incluindo integração com Postgres e Redis reais e E2E |
| Change specs / living specs<br>🇧🇷 Specs de mudança / specs vivas | 105 / 23 |
| Data warehouse export<br>🇧🇷 Export ao data warehouse | 15 tables, every 1 h<br>🇧🇷 15 tabelas, a cada 1 h |
| Per-number send cap<br>🇧🇷 Teto de envio por número | 80 msg/s, counted in Redis across the fleet<br>🇧🇷 80 msg/s, contado no Redis para toda a frota |
| PR CI / merge → production<br>🇧🇷 CI da PR / merge → produção | p50 2.6 min / 5.4 min (54 PRs, before the next optimization)<br>🇧🇷 p50 2,6 min / 5,4 min (54 PRs, antes da otimização seguinte) |
| Cutover to dedicated AWS account<br>🇧🇷 Virada para conta AWS dedicada | 7 min 43 s of paused writes; reads kept online (old database read-only until DNS switched)<br>🇧🇷 7 min 43 s de escrita pausada; leitura mantida (banco antigo em somente leitura até o DNS virar) |
| Synthetic load on the new database<br>🇧🇷 Carga sintética no banco novo | 50× peak with CPU under 15%<br>🇧🇷 50× o pico com CPU abaixo de 15% |
| Cost levers<br>🇧🇷 Alavancas de custo | `t4g.small` database and cache proven under load, queue-driven worker scaling (KEDA), Karpenter node consolidation, cost measured by tags<br>🇧🇷 banco e cache `t4g.small` provados com carga, worker escalado pela fila (KEDA), consolidação de nós pelo Karpenter, custo medido por tags |

### Challenges solved · Desafios resolvidos

1. **Campaigns and live service on the same WhatsApp line.** At scale, a campaign of a few thousand templates competed with agents' messages, raising confirmation time from 3 s to minutes. Fix: inverted priority on the outbound queue, concurrency from 5 to 50, deferral without burning an attempt, per-number cap and KEDA. Result: the same day, a load 13× the previous record went through with queues draining in under 1 s and zero 429 errors.<br>🇧🇷 **Campanhas e atendimento na mesma linha de WhatsApp.** Em escala, uma campanha de alguns milhares de templates disputava a saída com as mensagens dos atendentes, e a confirmação passava de 3 s para minutos. Solução: prioridade invertida na fila de saída, concorrência de 5 para 50, adiamento sem gastar tentativa, teto por número e KEDA. Resultado: no mesmo dia, uma carga 13× maior que o recorde anterior passou com filas drenando em menos de 1 s e zero erros 429.
2. **Making the sales AI resistant to manipulation and exact with links.** Rules inside a prompt of tens of thousands of characters are not a guarantee: leads tried to dictate prices, and the model miscopied some checkout links. Fix: move the rules into a contract attached to every turn and have the engine repair URLs against the turn's sources. Result: injections resisted in every test battery and checkout links repaired against the sources.<br>🇧🇷 **IA de vendas resistente a manipulação e exata nos links.** Regra dentro de um prompt de dezenas de milhares de caracteres não é garantia: leads tentavam ditar preço, e o modelo copiava errado parte dos links de checkout. Solução: mover as regras para um contrato anexado a cada turno e fazer o motor reparar URLs contra as fontes do turno. Resultado: injeções resistidas em todas as baterias e links de checkout reparados contra as fontes.
3. **Isolating the database from a shared cluster.** Concurrent load from another system held the shared Aurora at 81% CPU for 71 h. Fix: a dedicated RDS PostgreSQL 17 Multi-AZ, proven with synthetic load at 50× peak. Result: cutover with 3 min 53 s of paused writes and, as a bonus, database connections moved to TLS 1.3.<br>🇧🇷 **Isolar o banco de um cluster compartilhado.** A carga concorrente de outro sistema manteve o Aurora compartilhado 71 h com CPU em 81%. Solução: RDS PostgreSQL 17 Multi-AZ próprio, provado com carga sintética de 50× o pico. Resultado: virada com 3 min 53 s de escrita pausada e, de quebra, conexão ao banco passando a usar TLS 1.3.
4. **Moving AWS accounts with the system live.** Fix: parallel build, sanitized copy, two timed rehearsals, a script that defaults to dry run with every step approved in writing, and a rehearsed rollback. Result: 7 min 43 s of paused writes, nothing lost, first deploy through the new account 26 min later.<br>🇧🇷 **Mudar de conta AWS com o sistema no ar.** Solução: construção paralela, cópia saneada, duas rodadas de ensaio cronometradas, script com simulação por padrão e cada passo aprovado por escrito, volta ensaiada. Resultado: 7 min 43 s de escrita pausada, nada perdido, primeiro deploy pela conta nova 26 min depois.

## Full documentation · Documentação completa

| Document · Documento | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, audience, service fronts per business unit, scope in and out, requirements, timeline<br>🇧🇷 contexto, problema, público, frentes por unidade de negócio, escopo dentro e fora, requisitos, linha do tempo |
| [02 — Arquitetura](docs/02-arquitetura.md) | Context, component, sequence (inbound, distribution, gateway, export, voice) and deployment diagrams; where each piece of state lives<br>🇧🇷 diagramas de contexto, componentes, sequência (inbound, distribuição, gateway, export, voz) e implantação; onde mora cada estado |
| [03 — Funcionalidades](docs/03-funcionalidades.md) | Catalog of the 44 modules, 11 workers, API prefixes, 43 pages and each front's material pattern<br>🇧🇷 catálogo dos 44 módulos, 11 workers, prefixos da API, 43 páginas e o padrão de material de cada frente |
| [04 — Dados e integrações](docs/04-dados-e-integracoes.md) | Data model, ELT pipeline with manifest, external integrations and CRM contracts<br>🇧🇷 modelo de dados, pipeline ELT com manifesto, integrações externas e contratos com o CRM |
| [05 — Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | AWS services and configuration, Kubernetes, CI/CD, merge queue, measured times, flags, cost optimization<br>🇧🇷 serviços AWS e configuração, Kubernetes, CI/CD, fila de merge, tempos medidos, flags, otimização de custo |
| [06 — Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, four-layer authorization, secrets, input protection, LGPD, threats addressed, risk management<br>🇧🇷 autenticação, autorização em quatro camadas, segredos, proteção de entrada, LGPD, ameaças tratadas, gestão de risco |
| [07 — Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Signals, alarms by severity, runbook, six production validation procedures<br>🇧🇷 sinais, alarmes por gravidade, runbook, seis procedimentos de validação em produção |
| [08 — Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Tests, SDD + TDD constitution, risk scale, CI gates, conventions, AI-assisted development<br>🇧🇷 testes, constituição SDD + TDD, régua de risco, gates de CI, convenções, desenvolvimento assistido por IA |
| [09 — Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | 25 summarized ADRs, engineering challenges solved, trade-offs, lessons and next steps<br>🇧🇷 25 ADRs resumidos, desafios de engenharia resolvidos, trade-offs, lições e próximos passos |
| [10 — Agentes de IA](docs/10-agentes-de-ia.md) | Agents in production, tools, conversation with structured classification, guardrails, copilots, evaluation<br>🇧🇷 agentes em produção, ferramentas, conversa com classificação estruturada, guardas, copilotos, avaliação |
| [11 — Motor de fluxos de bot](docs/11-motor-de-fluxos-de-bot.md) | Visual builder, execution, session, Master Bot, 29 blocks, flow size, edge cases<br>🇧🇷 construtor visual, execução, sessão, Master Bot, 29 blocos, tamanho dos fluxos, casos de borda |
| [12 — Filas e distribuição](docs/12-filas-e-distribuicao.md) | Conversation lifecycle, fair distribution, presence, accept timeout, delay alert, NPS<br>🇧🇷 ciclo de vida da conversa, distribuição justa, presença, timeout de aceite, alerta de demora, NPS |
| [13 — Canais e voz](docs/13-canais-e-voz.md) | Multi-line WhatsApp, BSUID and Brazil's 9th digit, Instagram and Messenger, Telegram, webchat, sales attribution, voice calls<br>🇧🇷 WhatsApp multi-linha, BSUID e 9º dígito, Instagram e Messenger, Telegram, webchat, atribuição de venda, ligação de voz |
| [14 — Templates, campanhas e CRM](docs/14-templates-campanhas-e-crm.md) | Template lifecycle with Meta, single builder, campaigns, gateway, service guard, events<br>🇧🇷 ciclo de vida de templates com a Meta, builder único, campanhas, gateway, guarda de atendimento, eventos |
| [15 — Migrações de produção](docs/15-migracao-para-conta-aws-dedicada.md) | Dedicated database and move to a dedicated AWS account: stages, rehearsal, timed cutover, rollback<br>🇧🇷 banco próprio e mudança para conta AWS dedicada: etapas, ensaio, virada cronometrada, volta |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/brand-kit-design-system-para-ia">⬅️ 🎨 <b>Brand kit para IA</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/desco-business-plataforma-kpis"><b>Desco Business</b> 📈 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| 📍 **💬 DescoFlow** | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
