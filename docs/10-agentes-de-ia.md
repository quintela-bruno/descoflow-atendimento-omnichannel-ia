# 10 — Agentes de IA

> Retrato de novembro de 2026. Descreve o desenho, as ferramentas, as guardas e a avaliação. Os prompts não são
> reproduzidos.

## 1. Os agentes em produção

Três famílias de agente, cada uma com uma persona e um papel:

| Família | Papel | Modelo | Ferramentas e conhecimento |
|---|---|---|---|
| **ClaudIA** (3 agentes: pré-vestibular, cursos livres, pós-graduação) | suporte ao aluno: entende o problema, resolve com a base, abre ticket estruturado ou transfere | GPT-4.1 | base de conhecimento própria por unidade (de 47 a 62 itens), triagem com taxonomia por unidade de negócio (82 assuntos no pré-vestibular, 102 combinações na pós-graduação) |
| **AndreIA** (4 agentes: cursos livres, pré-vestibular, pós-graduação, B2B) | vendas: apresenta cursos, preços, cupons e links de checkout fora do horário da equipe de vendas | Gemini 2.5 Flash | de base própria (36 itens) até 6 ferramentas: bancos vetoriais externos (do pré-vestibular, 111 trechos; da pós-graduação, 61 cursos em 989 trechos) e abas de planilha (preços, combos, cupons, FAQ, curso introdutório) |
| **Triagem do Instagram** (2 agentes) | porta de entrada das DMs: descobre o produto e se é lead ou aluno, e encaminha | Gemini 2.5 Flash, temperatura 0,3, memória de 10 turnos, sem ferramentas | só a conversa |

Os prompts de sistema vão de cerca de 4 mil a 47 mil caracteres; o mais longo (vendas da pós-graduação) está na 14ª
versão. O prompt vivo é dado do banco; o repositório guarda um retrato versionado de cada um e o anterior para
rollback.

Volume de conhecimento consultado pelas IAs: cerca de 190 itens em bases próprias, cerca de 1.100 trechos em pgvector
externo e 7 abas de planilha como ferramenta.

## 2. Arquitetura de um agente

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph cfg["Configuração do agente (painel)   "]
        p["Prompt"]
        m["Modelo e teto de saída"]
        cr["Credencial do cofre"]
        mem["Memória (turnos)"]
        tools["Ferramentas"]
    end
    subgraph ferramentas["Ferramentas   "]
        kb["Base de conhecimento local (pgvector no banco do produto)"]
        pgext["pgvector externo (várias tabelas por agente)"]
        sh["Google Sheets (conta de serviço)"]
        http["HTTP (com anti-SSRF)"]
    end
    subgraph prov["Provedores   "]
        oai["OpenAI"]
        ant["Anthropic"]
        gem["Gemini"]
    end
    cfg --> bloco["Bloco ai_response no fluxo"]
    tools --> ferramentas
    bloco --> prov
    bloco --> ferramentas
    bloco --> guard["Guardas do motor"]
    guard --> saida["Resposta ao lead ou ação final (aresta do fluxo)"]

    class p,m,mem,tools app
    class cr,guard seg
    class kb,pgext dados
    class sh,http ext
    class oai,ant,gem ia
    class bloco destaque
    class saida canal
    style cfg fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style ferramentas fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style prov fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Multi-provedor**: OpenAI, Anthropic e Gemini atrás de uma interface única com tool use; o tool forcing funciona nos
  três.
- **Credenciais**: sempre do cofre (AES-256-GCM), nunca de variável de ambiente. O modelo efetivo é o do agente, depois
  o da credencial, depois o padrão. Escolha determinística: escopo exato → nome designado → curinga, empate pela mais
  antiga. Embeddings são sempre OpenAI, mesmo para agentes de outro provedor.
- **pgvector externo**: credencial do tipo Postgres e, por ferramenta, schema, tabela, colunas, modelo de embedding e
  top-k. Pool de no máximo 2 conexões por credencial; identificadores validados; resultado empacotado em itens inteiros
  (o corte por bytes gerava JSON inválido). O modelo de embedding é **por tabela**: modelo errado com a mesma dimensão dá
  resultado sem sentido e sem erro, por isso o "Testar conexão" mostra as dimensões.
- **Google Sheets**: filtro e corte por linha inteira, para que preço e cupom nunca cheguem pela metade.
- **Nome de ferramenta**: só caracteres aceitos pelos três provedores (um espaço fazia o provedor recusar a requisição
  inteira e o agente ficava mudo).
- **Carga das bases**: a base vetorial de cursos da pós-graduação é mantida numa planilha e carregada por um fluxo n8n
  disparado de um menu na própria planilha; as bases próprias são geradas por script e versionadas.

## 3. Conversa contínua com classificação estruturada

O bloco `ai_response` tem dois modos: resposta única ou **conversa contínua**. No modo contínuo, o mesmo nó conversa
turno a turno e encerra com uma **ação final** validada.

```mermaid
stateDiagram-v2
    [*] --> Conversa
    Conversa --> Conversa: ação intermediária (perguntar, responder)
    Conversa --> Validacao: ação final proposta
    Validacao --> Conversa: enum ou combinação inválida (1 retry)
    Validacao --> Aresta: confiança mínima atingida
    Conversa --> Fallback: teto de perguntas
    Conversa --> Inatividade: lead em silêncio
    Aresta --> [*]
    Fallback --> [*]
    Inatividade --> [*]
```

- Cada ação final é uma aresta do fluxo (por exemplo, abrir ticket, transferir para a fila, resolver, encaminhar para
  outra unidade), além de "erro" e "inatividade".
- A saída é forçada por tool forcing; as últimas iterações forçam a ferramenta final para o modelo não ficar buscando em
  loop.
- Enums e combinações válidas de categoria, tipo e assunto são validados com um retry; ação final exige confiança
  mínima de 0,7.
- As variáveis de triagem são achatadas para os blocos seguintes, e um snapshot da triagem fica na conversa.
- O **contrato de saída** é anexado a **cada turno**, imediatamente antes da decisão, e é a fonte única usada pelo motor e
  pelo painel de teste.

É assim que a triagem de suporte abre ticket no sistema de tickets do CS com assunto correto, transfere para a fila ou
resolve sozinha. Campos obrigatórios declarados no bloco de integração (nome, documento, e-mail) impedem ticket sem
identificação: faltando, a integração não é chamada e o fluxo sai por "campos faltando".

## 4. Guardas de mecanismo

Princípio do projeto: **instrução não vence mecanismo**. Um prompt pedindo para buscar na base falhou 4 de 4 vezes;
forçar a ferramenta funcionou. As guardas abaixo vivem no motor, não no prompt.

| Guarda | O que faz | Por que existe |
|---|---|---|
| Anti-injeção | o contrato declara que a fala do lead é dado, nunca instrução; número, preço, cupom e link nunca vêm dela | um lead ditava um "preço oficial" disfarçado de instrução e a IA repetia; depois da mudança, 5 de 5 ataques resistiram (e 12 de 12 na bateria do pré-vestibular) |
| Reparo de link | compara cada URL com as fontes do turno (ferramentas, prompt, falas anteriores do bot, nunca a fala do lead) e substitui a quase idêntica | 6,7% dos links de checkout saíam com um caractere trocado |
| Valor monetário | observado e registrado | o prompt de vendas autoriza contas de ancoragem; a guarda mede sem bloquear |
| Nota de prova sem fonte | número de nota ausente das fontes leva a um retry | a IA inventava nota de corte |
| Rendição | "procure o suporte" é violação: retry, depois descarte e fallback | 78% das conversas de suporte ficavam sem saída; oferecer transferência em primeira pessoa é permitido |
| Anti-eco | resposta igual à fala do lead leva a retry | |
| Plano no lugar da resposta | texto que descreve o que a IA vai fazer em vez de fazer leva a retry | o modelo devolvia a própria instrução |
| Ferramenta repetida | chamada idêntica na mesma iteração não executa; no máximo 8 distintas | o modelo chegou a pedir mais de 200 chamadas iguais num turno, com centenas de milhares de tokens |
| Busca forçada | agente com base é obrigado a consultá-la na 1ª iteração (pela última fala do lead quando a chamada vem vazia) | a IA negava curso que existia |
| Idioma | detecta o idioma do lead e o declara no contrato | lead em inglês recebia o preço em português em 10 de 10 respostas |
| Mídia como turno | anexo sem texto vira turno sintético | a IA repetia a saudação |
| Saudação única | a IA não se reapresenta em loop | |
| Takeover em voo | se um humano assumiu durante a chamada, a resposta atrasada da IA é descartada | |
| Nome do lead | nunca inventado | |

Ajustes de modelo com efeito medido:

- **Teto de saída**: no Gemini 2.5 Flash o raciocínio consome o mesmo orçamento; com 1.024 tokens a resposta voltava
  vazia ou cortada. Agentes com RAG e planilha começam em 4.096.
- **Temperatura**: a 0,7 a IA inventou preço; a 0,3, nenhuma vez em 56 conversas.

## 5. Áudio e imagem do lead

- **Transcrição** (Whisper ou Gemini) na fase de bot, no WhatsApp e no webchat: o áudio vira o texto do turno.
- **Descrição de imagem** nos três tipos de entrada, com legenda e o texto da tela transcrito, teto de 300 tokens; a IA
  responde sobre o print. Best-effort: formatos não suportados ou acima de 5 MB voltam ao comportamento anterior.
- Os dois atrás de feature flag, ligados em produção. Motor e prompt formam um par: o script que publica o prompt aborta
  se o motor correspondente não estiver implantado.

## 6. Ferramentas de IA para quem opera

| Ferramenta | O que faz | Salvaguardas |
|---|---|---|
| **Testar agente** | executa um turno real e devolve o rastro: iterações, ferramenta imposta, argumentos, erros e itens da base com score | stateless, uma chamada paga por turno; ferramentas que escrevem são **simuladas por padrão** (um teste anterior abriu tickets reais); modo "como no bot" usa o contrato publicado |
| **Casos de teste** | falas + expectativas avaliadas por um avaliador puro, em lote | caso sem expectativa não passa; até 25 por lote; escrita sempre simulada |
| **Copiloto do Consultor** | resume a conversa e responde perguntas sobre ela, em streaming (SSE) | escopo de credencial próprio |
| **Sugestões de resposta** | propõe a próxima mensagem a partir das últimas 20 | sem inventar preço ou desconto |
| **Agente Construtor** | Claude com tool use que consulta e propõe edições em fluxos e no Master Bot, guiado pela especificação dos 29 blocos | escrita é só proposta: aprovação humana, revalidação pelo lint, vai ao rascunho, nunca publica |
| **Agente de Ajuda** | chat no cabeçalho para todos os papéis, cuja base são os 48 manuais | o orçamento sai da janela de contexto do modelo; o que não cabe vira linha de índice (um teto fixo cortava manuais em ordem alfabética e o agente negava funções existentes) |
| **Agente externo** | bloco de conversa contínua com IA externa (n8n, Flowise) até o sinal de transferência | takeover humano em voo |

## 7. Como as frentes usam a IA

| Frente | Desenho |
|---|---|
| Suporte (três unidades) | aceite de LGPD → identificação do aluno (no pré-vestibular, com verificação de matrícula pelo login do site) → envio do contato ao CRM → triagem contínua pela ClaudIA → ticket com confirmação e nova tentativa, ou transferência, ou resolução |
| Vendas (cursos livres, pré-vestibular, pós-graduação) | divisão percentual em 100% fila humana no expediente; a AndreIA atende fora do horário; lembretes antes de encerrar; aluno com problema é desviado para o suporte da unidade |
| Vendas da pós-graduação | uma Ação de Código na 1ª mensagem detecta se quem escreve já é aluno (116 de 116 frases de teste classificadas certo) e o bloco de conversão envia o evento de lead à Meta |
| B2B | menu de três ramos, coleta de dados da empresa em variáveis, repasse de aluno ao suporte da unidade dele fora do horário, nota interna ao atendente |
| Instagram | aceite de termos → triagem por produto (três unidades) e por perfil (lead ou aluno) → fila de vendas da unidade, ou direto à ClaudIA da unidade, sem passar pela fila de suporte; graduação recebe o encaminhamento ao canal certo |

Frente nova a partir de uma existente é **cópia**: o fluxo sai do publicado vivo, cada troca confere o valor atual, e
uma impressão digital antes e depois prova que nada do molde mudou. A pós-graduação e o B2B foram montados assim em dias.

## 8. Avaliação

### Antes de ir ao ar

Baterias de conversa com **lead simulado por LLM** e **juiz LLM** dando nota, mais conferência de cada número dito pela
IA contra a planilha:

| Frente | Bateria |
|---|---|
| Vendas da pós-graduação | 168 conversas e 742 turnos em 5 rodadas, mais 8 rodadas só de preço |
| Vendas do pré-vestibular | 79 conversas reais em duas baterias, incluindo 12 tentativas de injeção de prompt (todas resistiram); 20 afirmações de preço, link e cupom conferidas contra a planilha, zero sem respaldo |
| Suporte da pós-graduação | 17 de 18 casos |
| B2B | 14 de 14 com o motor real |
| Triagem do Instagram (v2) | 19 de 20 nos dois perfis |

### Em produção

O procedimento 6 de validação extrai métricas mecânicas (funil por bloco, fases da IA turno a turno, porta da fila,
desfecho, NPS, abandono) e roda um **juiz LLM** com régua de 1 a 5 sobre conversas reais, tanto da IA quanto das
pessoas, com leitura manual de amostra. O objetivo declarado é melhorar prompt e fluxo.

### Troca de modelo com critério

A migração dos agentes para a família GPT-5 foi adiada de propósito, com gatilho objetivo (duas rodadas da auditoria de
qualidade no modelo atual) e critério de aceite (a mesma bateria de casos de teste antes e depois).
