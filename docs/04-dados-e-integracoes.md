# 04 — Dados e integrações

> Retrato de novembro de 2026.

## 1. Modelo de dados operacional

PostgreSQL 17 com a extensão pgvector. 48 tabelas, sem ORM, cerca de 100 migrations em SQL puro (node-pg-migrate),
imutáveis depois de mergeadas e reaplicadas do zero no CI a cada pull request.

| Domínio | Tabelas (nomes genéricos) | Destaques de modelagem |
|---|---|---|
| Identidade e acesso | usuários, histórico de identidade, papéis, chaves de API, tokens de reset, credenciais, configurações, constantes, auditoria | usuário guarda presença escolhida, permissões de menu, `token_version` e o identificador fixo da conta Google |
| Canais | canais, contas WhatsApp, snapshots de saúde das linhas, Flows, chamadas, permissões de chamada | uma conta tem várias linhas; cada linha é um canal com nível de throughput |
| Contatos | contatos, blacklist, consentimentos | identidade dupla (telefone + BSUID); blacklist com dois tipos (opt-out × bloqueio); consentimento append-only |
| Conversas | conversas, mensagens, eventos de conversa, avaliações (NPS), pedidos e concessões de acesso, notificações, respostas rápidas | conversa tem protocolo, janela de 24 h, adiamento, atribuição de campanha, identificador de clique de anúncio e desfecho (`resolved_by`) |
| Bots e IA | bots, versões de bot, variáveis, testes A/B, regras do Master Bot, Ações de Código, agentes de IA, itens de conhecimento (com embedding), casos de teste, integrações | publicado e rascunho separados; versões só de acréscimo |
| Filas e campanhas | filas, membros de fila, templates, campanhas, destinatários | horário por dia da semana; pausa é atributo da filiação, não da pessoa |
| Pipeline | estado do export (watermark por tabela) | o watermark viajou no restore durante as migrações de banco, sem reexportar |

Entidades-raiz carregam a coluna `bu` (código da unidade de negócio, `ALL` por padrão, com restrição de valores), para
separar configuração por unidade sem ramificar código.

```mermaid
erDiagram
    CONTATO ||--o{ CONVERSA : "tem"
    CONTATO ||--o{ CONSENTIMENTO : "registra"
    CANAL ||--o{ CONVERSA : "recebe"
    CONTA_WHATSAPP ||--o{ CANAL : "agrupa linhas"
    CONVERSA ||--o{ MENSAGEM : "contém"
    CONVERSA ||--o{ EVENTO_CONVERSA : "registra"
    CONVERSA }o--o| FILA : "espera em"
    CONVERSA }o--o| USUARIO : "atribuída a"
    FILA ||--o{ MEMBRO_FILA : "tem"
    USUARIO ||--o{ MEMBRO_FILA : "participa"
    BOT ||--o{ VERSAO_BOT : "publica"
    REGRA_MASTER_BOT }o--|| BOT : "roteia para"
    AGENTE_IA ||--o{ ITEM_CONHECIMENTO : "consulta"
    AGENTE_IA }o--|| CREDENCIAL : "usa"
    CAMPANHA ||--o{ DESTINATARIO : "dispara"
    CAMPANHA }o--|| TEMPLATE : "usa"
    TEMPLATE }o--|| CANAL : "pertence à linha"
    CONVERSA ||--o| AVALIACAO_NPS : "recebe"
```

### Regras de dados que o repositório impõe

- Toda mudança em tabela ou coluna exportada percorre as camadas do pipeline **no mesmo pull request**.
- Todo SQL entregue ou executado em tabela do produto sai com garantia escrita de que não perde dado nem quebra
  consumidor (checklist de 8 itens), e todo script de escrita confere o número de linhas afetadas antes do commit.
- Nome vivo muda por expand/contract; `DROP` e `RENAME` só com marcador explícito.
- Ensaios de escrita em produção rodam em `BEGIN … ROLLBACK` antes do commit real.

## 2. Pipeline ao Data Warehouse (ELT)

### Desenho

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph oltp["Operacional   "]
        pg[("PostgreSQL: 15 tabelas exportadas")]
    end
    subgraph worker["Worker snowflake-export (1 h)   "]
        inc["fatos: incremental por watermark"]
        snap["configuração: snapshot"]
        red["remove segredos (tokens, hash de senha, config de canal)"]
    end
    subgraph pouso["Pouso   "]
        s3[("Bucket bruto do lake: NDJSON.gz por tabela e dia + manifesto por rodada")]
    end
    subgraph lake["Data Warehouse   "]
        ing["Ingestão diária do Dataverse"]
        raw["Camada bruta (schema-on-read)"]
        cons["Tabelas e views de consumo"]
    end
    crm["CRM Zé Spot: atribuição de venda por consultor"]

    pg --> inc & snap --> red --> s3
    s3 --> ing --> raw --> cons
    s3 --> crm

    class pg,s3,raw,cons dados
    class inc,snap app
    class red seg
    class ing,crm ext
    style oltp fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style worker fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style pouso fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style lake fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

| Etapa | Como funciona |
|---|---|
| Extração | worker repetível de 1 hora; fatos (mensagens, conversas, eventos, destinatários…) saem incrementais pela marca d'água; tabelas de configuração (usuários, filas, canais, templates…) saem como snapshot completo |
| Formato | uma linha = um JSON, compactado (NDJSON.gz), particionado por dia (`dt=AAAA-MM-DD`) |
| Manifesto | um arquivo por tabela e rodada, com número de linhas, arquivos, bytes e o intervalo de watermark; a ingestão confere linhas carregadas contra a soma dos manifestos |
| Consistência | o watermark só avança depois de gravar; falha devolve o lote na rodada seguinte (duplicata deduplicada por id no destino) |
| Carga | a plataforma de dados da empresa carrega uma vez por dia na camada bruta e expõe tabelas de consumo |
| Segredos | o export remove token da conta WhatsApp, configuração e verify token de canal, hash de senha e identificadores de login |

**Tabelas exportadas (15):** mensagens, conversas, eventos de conversa, contatos, usuários, filas, membros de fila,
campanhas, destinatários, avaliações NPS, consentimentos, chamadas, templates, contas WhatsApp e canais.

Não exportada por decisão: a tabela de permissões de chamada (é uma projeção do que a Meta autoriza no momento,
reescrita a cada consulta; o fato da ligação está em chamadas).

### Por que ELT e não tabelas espelho

A carga leva as tabelas **cruas** (uma linha = um JSON numa coluna semiestruturada) e a transformação acontece no Data
Warehouse. Coluna nova no produto não quebra a carga e o schema não é duplicado no banco transacional.

### Evolução

| Período | Estado |
|---|---|
| jul/2026 | pipeline em produção: S3 → integração de storage → camada curada (VARIANT, append-only) → views de consumo com deduplicação por id e grants de PII; substituiu as duas views agregadas da plataforma anterior |
| ago/2026 | export passou de 15 min para 1 h (gerava milhares de objetos pequenos por pouco volume); configuração passou a sair como snapshot, formato mais simples e estável para os consumidores |
| set/2026 | segundo destino: o bucket bruto da plataforma de dados da empresa, com manifesto por rodada |
| out/2026 | destino legado desligado; o export passou a ir só ao lake corporativo, e o repositório mantém uma tabela de **leitores do destino** que precisam ser avisados (por pull request no repositório de cada leitor) antes de qualquer mudança de formato, prefixo ou partição |

A plataforma de dados e o CRM estão documentados em `dataverse-plataforma-de-dados` e `zespot-crm-e-analytics`, neste
portfólio.

### Perguntas que o modelo responde

- **"O bot resolve ou só empurra para humano?"**: desfecho explícito por conversa (atendente, bot, expirado pela
  varredura, sistema) e o instante da primeira atribuição a humano, gravado por trigger.
- **"Quanto custou a campanha?"**: campanha → template → linha → conta, com a categoria cobrada vinda do webhook de
  status da Meta.
- **"Qual consultor atendeu o lead que comprou?"**: view de atribuição que liga a conversa do webchat aos cookies de
  atribuição gravados no navegador do lead (ver [13-canais-e-voz.md](13-canais-e-voz.md)).
- **"O lead consentiu?"**: consentimento granular por tipo (termos, privacidade, marketing), append-only, pela mesma
  trilha padrão.

### Regra de entrega de schema

**Commitar o DDL não é aplicá-lo.** Toda mudança de schema no Data Warehouse é conferida pela contagem na view de
consumo logo depois do merge. Como a camada bruta absorve colunas novas, nenhum dado depende da ordem em que as camadas
são aplicadas.

## 3. Integrações externas

| Sistema | Direção | Uso | Notas de engenharia |
|---|---|---|---|
| **WhatsApp Cloud API** (Meta Graph) | entrada e saída | mensagens, mídia, interativos, templates, status, perfil de negócios, saúde das linhas | uma URL de callback para todas as linhas; HMAC-SHA256; versão da Graph configurável |
| **Messenger Platform** (Instagram Direct e Messenger) | entrada e saída | DMs, mídia, story reply, referral, recibo de leitura | o envio sai pela Página mesmo no Instagram; janela 24 h / 7 dias respeitada antes de chamar a Meta |
| **Meta Calling API** | entrada e saída | ligação de voz pelo WhatsApp | cliente HTTP separado, porque a Calling API só existe a partir da v23 |
| **Meta Pricing API** | saída | custo oficial por categoria e linha | alimenta a tela de saúde e o custo de campanha |
| **Meta Conversions API** e **Google Ads** | saída | evento de conversão (lead) a partir do fluxo do bot | um bloco monta a requisição aceita pelos dois, com hash de e-mail e telefone |
| **Telegram Bot API** | entrada e saída | bot por webhook | secret token por canal |
| **OpenAI, Anthropic, Gemini** | saída | LLM, embeddings, transcrição (Whisper/Gemini), visão | credencial vinda do cofre, nunca de variável de ambiente; embeddings sempre OpenAI |
| **pgvector externo** | saída | bases vetoriais mantidas fora do produto | pool de no máximo 2 conexões por credencial; identificadores SQL validados |
| **Google Sheets API** | saída | planilhas como ferramenta da IA (preço, cupom, FAQ) | conta de serviço; filtro e corte por linha inteira |
| **Google OIDC** | entrada | login com a conta Google da empresa | PKCE, domínio gerenciado obrigatório |
| **CRM Zé Spot** | entrada e saída | gateway de disparo de templates; eventos de status, ticket e recusa de marketing; chave do contato do CRM no disparo | troca drop-in do disparador anterior; close de reforço porque a fila do CRM não garante ordem |
| **Sistema de tickets do CS** | saída | os bots de suporte abrem ticket com taxonomia por unidade de negócio | campos obrigatórios declarados no bloco HTTP impedem ticket sem identificação do aluno |
| **API de contratos** (outro time) | saída | verificação de matrícula do aluno logado no site | o token do aluno vira veredito e é descartado; 401/403 significa "não deu para verificar", nunca "não é aluno" |
| **Slack** | saída | bloco de notificação no fluxo; alerta de demora e lista de reabertura por fila; alarmes de infraestrutura | canal escolhido por fila |
| **AWS SES v2** | saída | e-mail transacional (convite, recuperação de senha, avisos de publicação de bot) | remetente fixo restrito pela política IAM |
| **n8n / Flowise** | saída | agente externo opcional num bloco de conversa contínua; carga da base vetorial de cursos | o motor de fluxos é próprio; o n8n não executa fluxos |

### Contratos com o CRM

| Evento | Quando | Garantia |
|---|---|---|
| Status de mensagem | a cada webhook de status da Meta | erro real da Meta na falha |
| Ticket criado / respondido / resolvido | ciclo do atendimento humano e da conversa com a IA | ticket do bot e ticket humano com identificadores distintos; o encerramento fecha os dois |
| Close de reforço | 10 min depois do encerramento | a fila do CRM não garante ordem; o reforço fecha o ticket mesmo quando o "fechar" chega antes do "abrir" |
| Recusa de marketing | quando o lead recusa no bloco de consentimento | vira opt-out em todos os canais do CRM |
| Disparo recusado por atendimento | lead em conversa recebe template de marketing | resposta `in_attendance`, nunca "suprimido" (o CRM leria como descadastro) |
