# 03 — Funcionalidades

> Catálogo do que o sistema faz, por módulo, worker, rota e tela. Retrato de novembro de 2026: 44 módulos de backend,
> 11 workers, 43 páginas no painel, 29 blocos no construtor de bots.

## 1. Módulos de backend

Cada módulo tem `routes.ts` (contrato HTTP com Zod), `service.ts` (regra de negócio) e testes. Agrupados por domínio:

### Identidade, acesso e plataforma

| Módulo | O que faz |
|---|---|
| `auth` | login pela conta Google da empresa (OIDC com PKCE), login por senha atrás de flag, refresh, logout, `/me`, revogação por `token_version`, limite de tentativas por e-mail |
| `agents` | cadastro de usuários do painel, presença escolhida, pausa por fila, vínculo supervisor → agentes |
| `roles` | papéis hierárquicos (agent, supervisor, admin, super_admin) e papéis customizados |
| `api-keys` | chaves da API pública com escopos |
| `audit` | trilha de auditoria imutável de ações sensíveis |
| `settings` / `variables` | configurações da organização e constantes globais usadas nos fluxos |
| `credentials` | cofre de credenciais cifradas (AES-256-GCM) com escopos (bots, chat, ajuda) e regra determinística de escolha |
| `integrations` | integrações HTTP reutilizáveis pelos blocos de bot |
| `webhooks` | webhooks de saída assinados para sistemas externos |
| `billing` / `payments` | estrutura legada de planos e a base de pagamentos pelo WhatsApp (desligada) |
| `app-review` | página temporária, atrás de flag, que demonstra à Meta cada permissão pedida sem exibir token |
| `bu` | unidade de negócio explícita: coluna `bu` nas entidades-raiz e manifesto por módulo |

### Canais

| Módulo | O que faz |
|---|---|
| `channels` | cadastro de canais (WhatsApp, Instagram, Messenger, Telegram, webchat); segredo de canal só sai por lista de permitidos |
| `whatsapp-accounts` | contas WhatsApp Business: sincroniza as linhas pela Graph API, desativa removidas, preserva apelidos, perfil de negócios por linha |
| `whatsapp-gateway` | gateway de envio para o CRM (rota de envio e lista de templates), idempotência por campanha, guarda de atendimento |
| `whatsapp-flows` | estrutura de WhatsApp Flows (pendente de liberação) |
| `whatsapp-calls` | ligação de voz: permissões, chamada de saída e de entrada, sinalização WebRTC, pesquisa de qualidade |
| `webchat` | rotas públicas do widget (sessão do visitante, mensagens, upload), Designer com rascunho e publicação |
| `webhooks` (entrada) | rotas públicas de Meta e Telegram: HMAC ou secret token, dedup, enfileiramento |

### Atendimento

| Módulo | O que faz |
|---|---|
| `contacts` | contatos com campos customizados, tags, identidade dupla (telefone + BSUID), consentimento, blacklist com dois tipos (opt-out e bloqueio), importação e exportação CSV |
| `conversations` | inbox, posse, transferência, adiamento, encerramento (com desfecho obrigatório), encerramento em massa, citação, lida/não lida, disparo pontual de template, download em PDF/ZIP |
| `conversation-events` | linha do tempo de eventos da conversa (transferência, takeover, encerramento, bot) |
| `conversation-access` | pedido e concessão de acesso a uma conversa fora do escopo do agente, aprovados pelo supervisor |
| `queues` | filas, membros, horário por dia da semana, mensagens automáticas, distribuição justa, alerta de demora, Slack por fila |
| `quick-replies` | respostas rápidas com dono, status e arquivamento automático por falta de uso |
| `notifications` | notificações in-app com regra pura de quem recebe o quê |
| `media` | upload e entrega de mídia no S3 com checagem de acesso por conversa |
| `csat` | NPS 0–10 ao resolver e pesquisa de qualidade de áudio |
| `student-verification` | verificação de matrícula pela sessão do aluno logado no site, sem persistir o token |

### Bots e IA

| Módulo | O que faz |
|---|---|
| `bots` | CRUD de bots, rascunho × publicado, publicação versionada, restauração, diff antes de publicar |
| `bot-engine` | motor de execução: 29 executores de bloco, sessão no Redis, atalhos de entrada, guardas de IA, simulador headless |
| `master-bot` | regras de roteamento da conversa que nasce (canal, palavra-chave, tag, horário, campo, texto), com fallback |
| `code-actions` | Ações de Código: JavaScript reutilizável em sandbox QuickJS (WASM) sem rede, segredos nem filesystem |
| `ai` | camada multi-provedor (OpenAI, Anthropic, Gemini), tool use, transcrição, visão |
| `ai-agents` | agentes de IA com prompt, modelo, credencial, memória, ferramentas, base de conhecimento, casos de teste e "Testar agente" com rastro |
| `bot-copilot` | Agente Construtor: LLM com tool use que propõe edições em fluxos para aprovação humana |
| `chat-copilot` | Copiloto do Consultor (resumo e perguntas sobre a conversa, em SSE) e sugestões de resposta |
| `help-agent` | Agente de Ajuda: chat no cabeçalho cuja base são os manuais de uso |

### Disparo, dados e integrações

| Módulo | O que faz |
|---|---|
| `templates` | wizard de templates (padrão, carrossel, cupom, oferta por tempo limitado, autenticação), ciclo de vida sincronizado com a Meta, builder único de envio |
| `campaigns` | campanhas internas: assistente de 4 passos, público buscado ou colado, validação antes do disparo, agendamento, retomada, funil |
| `crm-events` | eventos ao CRM: status de mensagem, ciclo do ticket (criado, respondido, resolvido), recusa de marketing, close de reforço |
| `dashboards` | Analytics: indicadores com mediana e p90, drill-through, funil por bloco, NPS, tickets, campanhas |
| `snowflake-export` | export horário de 15 tabelas em NDJSON.gz com manifesto por rodada |

## 2. Workers

| Worker | Fila | Concorrência | O que faz |
|---|---|---|---|
| `inbound-worker` | inbound-messages | 10 | mensagens e status de todos os canais: dedup, contato, conversa, transcrição, visão, motor do bot, captura de NPS |
| `outbound-worker` | outbound-messages | 50 | entrega ao canal com teto por número, adiamento sem gastar tentativa, guarda de idempotência |
| `campaign-worker` | campaigns | 2 | disparo em massa e agendado; varredura de 1 min que agenda, retoma e finaliza |
| `bot-resume-worker` | bot-resume | 5 | retoma o fluxo depois do bloco de espera |
| `bot-inactivity-worker` | bot-inactivity | 10 | lembretes "ainda está aí?" e encerramento por silêncio do lead na fase de bot |
| `auto-timeout-worker` | auto-timeout | 20 | timeout de aceite do atendente e alerta de demora na fila |
| `snooze-worker` | conversation-snooze | 20 | reabre conversas adiadas, com guarda de estado |
| `meta-health-worker` | meta-health | 1 | snapshot horário de qualidade, limite e throughput das linhas; ressincronia de números |
| `quick-reply-sweep-worker` | quick-reply-sweep | 1 | a cada 12 h arquiva respostas rápidas sem uso há 60 dias |
| `conversation-sweep-worker` | conversation-sweep | 1 | de hora em hora arquiva conversas abandonadas, alerta conversa ativa parada e reenvia o close de reforço ao CRM |
| `snowflake-export-worker` | snowflake-export | 1 | export horário ao pouso do Data Warehouse |

Retries: entrada com 3 tentativas e backoff exponencial; saída com 5 tentativas e backoff exponencial, exceto credencial
recusada, que falha na primeira; jobs de varredura com 1 tentativa (a próxima rodada cobre).

## 3. API

Tudo sob `/api`, com JWT Bearer e RBAC, exceto o indicado.

| Prefixo | Domínio | Observação |
|---|---|---|
| `/api/auth` | login, refresh, logout, configuração de login | rotas de entrada públicas, com limite próprio |
| `/api/users`, `/api/roles`, `/api/api-keys`, `/api/credentials`, `/api/settings`, `/api/variables`, `/api/audit-logs` | administração | páginas não delegáveis exigem admin |
| `/api/channels`, `/api/whatsapp-accounts`, `/api/whatsapp-flows`, `/api/calls` | canais e voz | segredo de canal nunca sai em claro |
| webhooks de cada canal (Meta, Instagram, Messenger, Telegram) | entrada dos canais | **pública**, HMAC ou secret token, rate limit dedicado |
| `/api/webchat/*` | widget do visitante | **pública**, token de sessão, CORS sem credenciais |
| `/api/contacts`, `/api/conversations`, `/api/conversation-access`, `/api/notifications`, `/api/media`, `/api/quick-replies`, `/api/csat` | atendimento | escopo por fila e grants por conversa |
| `/api/bots`, `/api/master-bot`, `/api/code-actions`, `/api/ai-agents`, `/api/ai`, `/api/bot-copilot`, `/api/chat-copilot`, `/api/help-agent` | bots e IA | SSE nos copilotos; teto próprio nos endpoints de LLM |
| `/api/queues`, `/api/templates`, `/api/campaigns`, `/api/dashboards`, `/api/integrations` | operação | |
| `/api/v1/*` | API pública por chave e gateway do CRM | rate limit próprio |
| `/healthz`, `/readyz` | saúde | `/healthz` devolve a revisão do build (prova de deploy); `/readyz` checa Redis e banco |

## 4. Painel (43 páginas)

| Área | Páginas |
|---|---|
| Atendimento | Conversas (inbox), Janela de conversa, Contatos, Detalhe do contato, Respostas rápidas, Ligações, Download de conversas |
| Filas e equipe | Filas (com painel da fila), Usuários, Papéis |
| Bots | Bots, Construtor de bots, Master Bot, Ações de Código, Agentes de IA |
| Disparo | Templates, Wizard de template, Campanhas, Wizard de campanha, Detalhe da campanha |
| Canais | Canais, Contas WhatsApp, WhatsApp Flows, Saúde Meta, Designer do webchat, Pagamentos |
| Indicadores | Analytics e detalhes por agente, por bot e por fila |
| Administração | Credenciais, Chaves de API, Integrações, Webhooks, Configurações, Auditoria, Faturamento, App Review |
| Acesso | Login, retorno do Google, redefinição de senha, sem acesso, não encontrado |

27 páginas são controladas por permissão de menu por usuário (ver [06-seguranca-e-privacidade.md](06-seguranca-e-privacidade.md)).

## 5. Funções de destaque, por tema

### Atendimento humano

As melhorias de outubro e novembro de 2026 (painel da fila, conversas não lidas, citação de mensagens, anexos,
conversas adiadas e alertas no Slack por fila) foram construídas por Thiago.

- Inbox omnichannel em tempo real com chip de posse, histórico do lead costurado na mesma janela, busca e filtro de
  disparos sem resposta.
- Aviso explícito de janela de 24 h do WhatsApp fechada, com o motivo real da recusa traduzido na tela.
- Distribuição justa, presença honesta, pausa por fila, assumir em lote, a mesma mensagem para várias conversas.
- Citação de mensagem que chega ao WhatsApp como resposta, anexo com prévia e legenda (clipe, colar, arrastar).
- Abas Abertas, Adiadas e Encerradas; lida e não lida por conversa; tipo de encerramento, com NPS só no atendimento
  finalizado.
- Nota interna na transferência, em destaque para quem recebe.
- "Iniciar atendimento" para quem nunca escreveu e disparo pontual de template de dentro da conversa (inclusive
  encerrada).
- Download de conversas em PDF/ZIP e acesso por conversa com aprovação do supervisor.
- "Traduzir a tela": o painel é pt-BR e protege o React contra a quebra de DOM que a tradução do navegador causa.

### Supervisão

- Supervisor configura a própria fila: horário por dia, mensagens automáticas, macro de encerramento com cupom.
- Painel da fila com quem espera, quem atende, conversas paradas com o bot e passagem em lote para um humano.
- Alerta de demora e lista diária de conversas para reabrir no canal do Slack escolhido pela fila.
- Analytics com indicadores definidos em um só lugar, drill-through até as conversas e desfecho explícito de cada
  conversa.

### Bots e IA

Catálogo dos 29 blocos e do motor em [11-motor-de-fluxos-de-bot.md](11-motor-de-fluxos-de-bot.md); agentes, guardas e
avaliação em [10-agentes-de-ia.md](10-agentes-de-ia.md).

### Disparo e CRM

Templates, campanhas, gateway e eventos em [14-templates-campanhas-e-crm.md](14-templates-campanhas-e-crm.md).

### Canais e voz

WhatsApp multi-linha, Instagram, Messenger, Telegram, webchat e ligação de voz em
[13-canais-e-voz.md](13-canais-e-voz.md).

## 6. Material de cada frente de atendimento

Cada frente tem uma pasta própria de operação no repositório, fora do código da aplicação (nada nela é importado pelo
backend). A convenção é a mesma para todas:

| Artefato | Papel |
|---|---|
| README da frente | estado atual, peças em produção, o que é vivo e o que é histórico, procedimento de rollback |
| Retrato do prompt | cópia do prompt em produção (o prompt vivo é dado do banco; o arquivo é o retrato versionado) |
| Bases de conhecimento | conteúdo das bases de RAG, algumas geradas por script |
| Snapshot do fluxo + árvore de decisão | extraídos do fluxo publicado; nunca editados à mão, reextraídos a cada publicação |
| Scripts numerados | construção, validação, diagnóstico e publicação, na ordem em que foram usados; rodam dentro do pod da API usando os serviços compilados, sem reimplementar SQL |
| Baterias de avaliação | conversas com lead simulado por LLM e juiz LLM, com relatório |
| Histórico | plano executado, prompt anterior (rollback) e scripts que já rodaram, nunca reescritos |

Regras comuns: publicar o bot antes de ligar a regra do Master Bot (nunca o inverso); rollback é desligar a regra
(cerca de 2 minutos); frente nova a partir de outra é **cópia** com impressão digital antes e depois, provando que o
molde não mudou.
