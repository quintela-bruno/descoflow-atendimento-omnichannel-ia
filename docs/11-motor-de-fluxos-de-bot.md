# 11 — Motor de fluxos de bot

> Retrato de novembro de 2026. O construtor visual, o motor que executa os fluxos e o roteador de entrada.

## 1. Visão geral

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    nasce["Conversa nasce"] --> zero{"Já tem fila?"}
    zero -->|"sim"| dono["Bot dono da fila"]
    zero -->|"não"| mb["Master Bot: primeira regra habilitada que casa, em ordem"]
    mb -->|"nenhuma"| fb["Fallback padrão"]
    mb --> bot["Bot escolhido"]
    dono --> motor
    fb --> motor
    bot --> motor["Motor: atalhos de entrada, depois nós até bloco de espera ou terminal"]
    motor --> espera["Espera resposta do lead (sessão no Redis)"]
    motor --> fila["Transferência para fila humana"]
    motor --> fim["Encerra ou arquiva"]
    espera -->|"próxima mensagem"| motor

    class nasce,fila canal
    class zero,dono,mb,fb,bot,fim app
    class motor destaque
    class espera dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## 2. Construtor visual

- Editor em React Flow (`@xyflow/react` 12, versão pinada) com **29 blocos** (28 na paleta + o nó de início), undo/redo,
  auto-organizar e diff antes de publicar.
- **Saídas com dono único**: um módulo define as saídas de cada bloco; o que o canvas desenha é exatamente o que o lint
  confere. Aresta órfã aparece em vermelho em vez de sumir.
- **Lint** barra aresta com saída que o nó não desenha, destino inexistente e conflito entre atalhos; o canvas se
  autocorrige ao carregar.
- **Simulador fiel ao motor**: "Testar fluxo" e o dry-run do Agente Construtor usam o mesmo motor puro e headless da
  produção, aplicam atalhos e declaram quando o aceite de LGPD foi simulado como lead novo.
- **Publicar = ativar + versionar**: rascunho e publicado ficam separados; publicar grava um snapshot completo numa
  tabela de versões; restaurar publica o snapshot antigo como versão nova (histórico só de acréscimo). Publicar,
  despublicar, restaurar e editar notificam no painel e por e-mail.
- Referências entre peças são por ID: renomear não quebra nada.

## 3. Execução

| Aspecto | Regra |
|---|---|
| Ordem do turno | atalhos globais antes do primeiro nó; depois o loop executa nós até um bloco de espera ou terminal |
| Limites | 50 nós por turno; 5 trocas de bot por conversa |
| Ciclo | revisitar um nó no mesmo turno é tratado como ciclo e manda o lead para a fila |
| Beco sem saída | caminho sem aresta também vai para a fila |
| Falha do bot | erro do executor, fluxo sem início ou bot não resolvido nunca deixam conversa "na fila sem fila" (estado invisível para a distribuição) |
| Concorrência | lock de turno por contato no Redis (30 s) |
| Quando roda | só com a conversa no estado "bot"; com atendente, a mensagem vai ao painel |

### Sessão

- No Redis, chave por contato, TTL de 24 h (configurável): nó atual, variáveis e conjuntos usados nas estatísticas ao
  vivo do construtor.
- Encerram a sessão: a transferência para fila e o "Assumir" do atendente (que também cancela o timer de inatividade e
  registra a tomada).
- Variável com escopo de contato é gravada no banco e atualiza a memória no mesmo turno, só se a gravação deu certo.
- Desenho de memória: variáveis de sessão valem para a sessão do bot, e os dados do contato persistem quando o lead volta
  da fila para o meio do fluxo. Por isso integrações declaram campos obrigatórios.

### Saída garantida pelo motor

Todo texto passa por um ponto único de saída que adapta a formatação ao canal: Markdown saneado, link com rótulo
reescrito, negrito convertido para o padrão do WhatsApp, cabeçalhos e citações removidos, menus com o formato de cada
canal, títulos truncados por **grafema** (um emoji nunca é cortado ao meio), menu que casa sem acento e interpolação com valor
padrão (para não virar "Oi, !"). A formatação não depende do prompt: **formato de saída é responsabilidade do motor**.

## 4. Master Bot (roteador de entrada)

- Roda só no nascimento da conversa. Antes dele, conversa que já tem fila volta ao bot dono da fila.
- Entre as regras habilitadas vence a primeira que casa, em ordem numérica; nenhuma casando, vale o fallback.
- Condições: canal, tipo de canal, tag, idioma, horário, campo customizado, variável, plataforma e texto da mensagem;
  operadores de igualdade, contém, começa com, contém algum/todos, vazio e regex (só sobre o texto). Combinação AND/OR,
  padrão OR.
- Operação: rollout numa ordem livre sem renumerar as outras; **rollback em cerca de 2 minutos** desligando a regra;
  sempre publicar o bot antes de ligar a regra (regra ligada para fluxo vazio deixa o lead sem resposta).
- Toda peça leva o código da unidade de negócio no início do nome; o fallback é de todas.

## 5. Peças do motor

| Peça | Comportamento |
|---|---|
| **Atalhos de entrada** | lista global de interrupções presa ao início: disparam com frase igual ao gatilho, começando por ele, ou frase curta (até 6 palavras) sem negação, ignorando acento e pontuação; a ordem é a prioridade e o lint avisa palavra engolida por regra acima; escopo "só a 1ª mensagem" para entrada de anúncio; ficam segurados até o aceite de LGPD (exceto lead de campanha e atalhos de saída) |
| **Divisão %** | sorteio criptográfico entre duas saídas, uma vez por conversa; 0 e 100 funcionam como kill-switch; escape para humano nunca volta ao sorteio |
| **Horário por dia** | modo "mesmo horário" ou "personalizado por dia", gravados no mesmo formato de intervalos com feriados; faixa que atravessa a meia-noite vira duas; leitura de relógio única com ciclo de 24 h |
| **Fila como variável** | todo bloco que consulta fila publica nome, horário em texto, próxima abertura, aberta, status (aberta, fora do horário, sem agentes), disponíveis e online; é proibido horário literal em texto |
| **Transferência** | para fila ou agente, com saída de fora do horário; pode **segurar o lead até a fila abrir** (até 96 h); fila que não aceita espera sai pela aresta de fora do horário |
| **Inatividade** | lembretes configuráveis; silêncio total = intervalo × (lembretes + 1); lembretes só das 8h às 21h; encerramento por inatividade em silêncio, sem NPS |
| **Ações de Código** | JavaScript reutilizável em sandbox QuickJS (WASM) sem rede, segredos nem filesystem; só vê variáveis, entrada, constantes e log; timeout, teto de memória e de saída |
| **Integração com campos obrigatórios** | o bloco HTTP declara o que não pode faltar; faltando, a integração não é chamada e o fluxo sai por "campos faltando" |

## 6. Os 29 blocos

| Categoria | Blocos |
|---|---|
| Estrutura | **Início** (entrada fixa) · **Atalhos de entrada** (card das interrupções globais) |
| Mensagens | **Texto** (interpolado) · **Mídia** (imagem, vídeo, áudio, documento) · **Menu** (botões até 3 ou lista de 4 a 10, casando por título, ID ou número, sem acento) · **Template** (template aprovado do WhatsApp) |
| Coleta e lógica | **Validação de entrada** (e-mail, documento, telefone, data, número, regex, opções) · **Definir variável** (sessão ou contato) · **Condição** (verdadeiro/falso) · **Ir para** · **Espera** (retoma depois de N segundos) · **Divisão %** · **Filtro de telefone** (anti-spam por DDI/DDD) · **Horário de atendimento** (opcionalmente exigindo agente online com vaga) · **Timeout de inatividade** |
| IA | **Resposta de IA** (LLM nativo ou webhook; único ou contínuo com triagem estruturada) · **Agente externo** (n8n/Flowise) · **Visão de imagem** (descreve e grava em variável) · **Atribuir bot** (passa a outro bot no mesmo turno) |
| Integrações | **API HTTP** (credencial do cofre, mapeamento de resposta, campos obrigatórios) · **Ação de Código** · **Slack** · **Conversão** (Meta Conversions API e Google Ads, com hash de e-mail e telefone) |
| Gestão da conversa | **Tag** · **Nota interna** · **Consentimento** (termos, privacidade, marketing; aceite único que vale para vários tipos) · **Transferir** · **Encerrar** · **Arquivar** |

A especificação completa (campos, saídas e comportamento) existe também em formato para LLM: é o que o Agente
Construtor lê para propor fluxos válidos.

## 7. Tamanho dos fluxos em produção

Contado nos snapshots publicados (outubro de 2026), mais as triagens do Instagram (novembro de 2026):

| Fluxo | Nós | Arestas | Notável |
|---|---|---|---|
| Suporte de cursos livres | 52 | 87 | LGPD → identificação → envio ao CRM → triagem pela IA → ticket com confirmação e nova tentativa |
| B2B | 44 | 68 | 14 blocos de coleta, 3 passagens de bot para o suporte de cada unidade fora do horário |
| Suporte da pós-graduação | 38 | 63 | mesmo desenho do suporte, sem os portões de login do pré-vestibular |
| Vendas da pós-graduação | 28 | 38 | Ação de Código que detecta aluno na 1ª mensagem + evento de conversão |
| Triagem do Instagram | 25 | 29 | aceite de termos + IA de triagem com sete ações finais |
| Vendas do pré-vestibular | 24 | 30 | entrada direta do anúncio, menus de fila fechada (ocupada × fora do horário), aluno desviado ao suporte |
| Vendas de cursos livres | 20 | 25 | divisão %, AndreIA fora do horário, 3 lembretes antes de encerrar |

Os seis fluxos versionados de outubro somavam 206 nós e 311 arestas, usando 20 dos tipos de bloco.

## 8. Casos de borda tratados no motor

| Caso | Tratamento |
|---|---|
| Lembrete de inatividade que precisa se reagendar enquanto o próprio job está travado | o job se reagenda preservando o ID |
| Frases como "não consigo sair…" diante do atalho de saída | gatilho exige frase igual, começo da frase ou frase curta sem negação |
| Título com emoji no limite de caracteres | corte por grafema |
| Anexo sem texto como turno de conversa | mídia vira turno sintético |
| Regra do Master Bot com dois canais (em AND, nunca casaria) | padrão OR e aviso no lint |
| Dados do lead ao abrir ticket depois de voltar da fila | campos obrigatórios declarados na integração |
| Horário da fila validado de ponta a ponta | contrato único entre front e back e prévia vinda do backend |
| Diagnóstico rápido de "mandei mensagem e nada aconteceu" | conversa antiga ativa captura o inbound do contato; scripts de diagnóstico de canal respondem em um comando |
