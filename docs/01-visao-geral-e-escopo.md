# 01 — Visão geral e escopo

> Retrato de novembro de 2026.

## Contexto

A edtech atende alunos e interessados (leads) em vários canais de mensagem ao mesmo tempo: WhatsApp, Instagram,
Messenger, Telegram e o chat dos próprios sites. Até meados de 2026 esse atendimento rodava numa **plataforma SaaS de
atendimento** contratada, com licença paga, fluxos de bot presos ao fornecedor e dados que só saíam por views
limitadas. O CRM interno (Zé Spot) também disparava suas réguas de WhatsApp por essa plataforma.

O DescoFlow nasceu para substituí-la: uma plataforma própria, idealizada e construída pelo Bruno e operada pelo time
de dados, que cobre o que
a anterior fazia e acrescenta o que ela não fazia (agentes de IA com ferramentas, ligação de voz pelo WhatsApp,
exportação completa ao Data Warehouse, regras de distribuição auditáveis).

## O problema

| Dor | Efeito |
|---|---|
| Licença paga por uma plataforma fechada | custo recorrente e dependência de roadmap de terceiro |
| Fluxos de bot e prompts presos ao fornecedor | cada mudança dependia da ferramenta e não tinha versionamento, teste nem revisão |
| Dados de atendimento com acesso parcial | o time de dados lia duas views agregadas; não havia como reconstruir o caminho de um lead |
| IA limitada ao que a plataforma oferecia | sem RAG próprio, sem planilha como ferramenta, sem guardas contra alucinação de preço e link |
| Distribuição de leads opaca | sem como responder "por que este lead foi para esta pessoa?" |

## Objetivos

1. Receber a conversa onde ela nasce (cinco canais) e responder com bot, agente de IA ou pessoa, sem perder mensagem.
2. Permitir que cada unidade de negócio monte suas próprias frentes de atendimento (bot + IA + fila humana) sem deploy.
3. Distribuir leads entre atendentes de forma justa, explicável e sem corrida entre réplicas.
4. Ser o **gateway de WhatsApp do CRM**: trocar o disparador antigo sem reescrever o CRM.
5. Entregar todos os dados operacionais ao Data Warehouse de hora em hora, por um padrão único de ELT.
6. Operar em produção com rastreabilidade: método de mudança cobrado por máquina, alarmes, runbooks e procedimentos de
   validação repetíveis.

## Público

| Público | O que faz no sistema |
|---|---|
| Leads e alunos | conversam pelos canais; nunca veem o painel |
| Atendentes (consultores de vendas e CS) | atendem no inbox, recebem leads pela distribuição, ligam por voz, disparam templates |
| Supervisores | configuram a própria fila, acompanham demora, aprovam acesso a conversas, leem indicadores |
| Administradores | criam bots, agentes de IA, canais, templates, campanhas, credenciais e permissões |
| Time de dados e BI | consome as tabelas exportadas no Snowflake |
| CRM interno (Zé Spot) | dispara templates pelo gateway e recebe eventos de status e de ticket |

## Unidades de negócio atendidas

Nove frentes de atendimento em produção (novembro de 2026), em quatro unidades de negócio: **pré-vestibular/ENEM**,
**cursos livres**, **pós-graduação** e **soluções corporativas (B2B)**. A graduação aparece apenas como destino de
encaminhamento. Cada frente é um conjunto bot + agente de IA + fila humana + regra de roteamento.

| Frente | Unidade | Tipo |
|---|---|---|
| Vendas | cursos livres | bot + agente de vendas (AndreIA) + fila humana |
| Suporte ao aluno | cursos livres | bot + agente de suporte (ClaudIA) + ticket + fila |
| Entrada do Instagram | cursos livres | aceite de termos + IA de triagem por produto e por perfil (lead ou aluno) |
| Vendas | pré-vestibular/ENEM | bot + AndreIA com 5 ferramentas + fila humana |
| Suporte ao aluno | pré-vestibular/ENEM | bot + ClaudIA com triagem estruturada + ticket |
| Entrada do Instagram | pré-vestibular/ENEM | triagem por IA |
| Vendas | pós-graduação | bot + AndreIA com 6 ferramentas + fila humana |
| Suporte ao aluno | pós-graduação | bot + ClaudIA + ticket |
| Atendimento corporativo | soluções corporativas (B2B) | árvore de decisão + coleta de dados da empresa + AndreIA |

Detalhe das IAs em [10-agentes-de-ia.md](10-agentes-de-ia.md).

## Escopo

### Dentro

- **Canais**: WhatsApp Cloud API com várias linhas por conta, Instagram Direct, Facebook Messenger, Telegram e um
  webchat próprio embutível, com designer visual.
- **Voz**: ligação pelo WhatsApp (Meta Calling API) feita e recebida pelo navegador do atendente, por WebRTC.
- **Bots**: construtor visual com 29 blocos, motor de execução próprio, roteador de entrada (Master Bot), publicação
  versionada e restaurável, simulador fiel ao motor.
- **IA**: agentes multi-provedor (OpenAI, Anthropic, Gemini) com RAG em pgvector, banco vetorial externo, Google Sheets
  e HTTP como ferramentas; transcrição de áudio e descrição de imagem; copiloto do atendente; agente que constrói
  fluxos; agente de ajuda alimentado pelos manuais.
- **Atendimento humano**: filas com distribuição justa, presença, pausa por fila, alerta de demora, adiamento,
  transferência, encerramento em massa, NPS, notificações, download de conversas.
- **Disparo**: criador de templates sincronizado com a Meta, campanhas internas, disparo pontual na conversa e gateway
  de envio para o CRM.
- **Dados**: exportação horária de 15 tabelas ao Data Warehouse, consentimento LGPD granular, cookies de atribuição de
  venda no webchat, eventos de conversão para Meta e Google Ads.
- **Plataforma**: RBAC em duas dimensões, cofre de credenciais, auditoria, API pública por chave, webhooks de saída,
  login pela conta Google da empresa.

### Fora (decisões explícitas)

| Fora do escopo | Por quê |
|---|---|
| Multi-tenant | o único cliente é a própria empresa; a separação que importa é por unidade de negócio |
| Ambiente de staging | `main` é produção; mudança arriscada entra atrás de feature flag e passa por gates de CI |
| ORM | controle total do SQL com query builder próprio e migrations em SQL puro |
| Importar fluxos da plataforma anterior | cada fluxo foi reconstruído em blocos nativos, com teste |
| Ferramenta externa executando fluxos (n8n, Flowise) | o motor é próprio; o n8n ficou só como carregador de base de RAG e como agente externo opcional |
| Ser dono da base de marketing | a base, a segmentação e as réguas são do CRM; o DescoFlow envia e devolve eventos |
| Uma trilha de ingestão por consumidor | um padrão único de export; consumidor novo ganha view, não pipeline |

### Construído, aguardando dependência externa

WhatsApp Flows, pagamentos pelo WhatsApp e canal de comentários do Instagram têm estrutura pronta e estão desligados
por flag até liberação da Meta ou escolha de parceiro.

## Requisitos

### Funcionais (principais)

- Toda mensagem recebida gera no máximo uma mensagem gravada (deduplicação em duas camadas).
- Toda conversa nasce roteada por regra explícita e auditável, com fallback.
- Nenhuma conversa é encerrada por tempo enquanto um lead espera atendimento humano.
- Toda peça de configuração declara a unidade de negócio dona.
- Toda função nova entra nos manuais de uso no mesmo pull request (são a base do agente de ajuda).
- Toda mudança em tabela exportada percorre as camadas do pipeline de dados no mesmo pull request.

### Não funcionais

| Requisito | Como é atendido |
|---|---|
| Webhook responde rápido e nunca perde evento | resposta 200 sem tocar o banco; processamento em fila BullMQ com retry e dedup |
| Escala sob disparo de campanha | worker escalado por tamanho de fila (KEDA, 2 a 4 réplicas); teto de envio por número contado no Redis para toda a frota |
| Disponibilidade da API | 2 réplicas mínimas em nós diferentes, PDB, probes, rollout sem indisponibilidade |
| Segurança | SSO corporativo, RBAC, HMAC nos webhooks, Zod em todo endpoint, cofre AES-256-GCM, IRSA |
| Privacidade (LGPD) | consentimento granular append-only, opt-out que suprime marketing, PII controlada por grant no DW |
| Rastreabilidade de mudança | spec + teste que falhou antes + régua de risco cobrados no CI; `main` só pela fila de merge |
| Custo | dimensionamento pela medição: banco e cache `t4g.small`, worker escalado pela fila (KEDA), nós consolidados pelo Karpenter e custo medido por tags (ver [05](05-infraestrutura-e-deploy.md)) |

## Linha do tempo

| Período | Marco |
|---|---|
| mar–abr/2026 | fundação: backend Fastify, saída do Supabase para Postgres direto, Socket.IO, primeiro deploy no EKS |
| mai–jun/2026 | motor de bots, Master Bot, cofre de credenciais, gateway de WhatsApp do CRM, várias linhas por conta, primeira auditoria de segurança |
| jul/2026 | distribuição justa, webchat próprio, Ações de Código, pipeline ao Snowflake em produção, primeira frente com IA no ar |
| ago/2026 | Instagram e Messenger completos, RBAC em duas dimensões, KEDA, cursos livres no ar, "nada encerra conversa por tempo" |
| set/2026 | ligação de voz, banco próprio (RDS Multi-AZ), CI/CD com fila de merge e gates SDD/TDD, pós-graduação como módulo removível |
| out/2026 | B2B no ar, unidade de negócio explícita em toda peça, migração para conta AWS dedicada, SSO Google como única porta |
| nov/2026 | pool de nós dedicado, alertas por fila no Slack, triagem do Instagram em duas unidades de negócio |
