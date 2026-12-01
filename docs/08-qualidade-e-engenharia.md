# 08 — Qualidade e engenharia

> Retrato de novembro de 2026.

## 1. Testes

| Tipo | Volume | O que cobre |
|---|---|---|
| Unitários do backend (Vitest 4) | cerca de 3.400 testes em quase 300 arquivos | todos os módulos, os 29 executores de bloco via orquestrador, E2E do motor de bots, regras puras de filas, presença, notificações e analytics, parsers dos canais, workers |
| Unitários do frontend (Vitest) | cerca de 1.000 testes em mais de 120 arquivos | regras puras do front (presença, acesso, conversas, analytics, idioma, marca) e componentes críticos |
| Integração | cerca de 85 testes | Postgres 17 e Redis reais no CI: inbound de WhatsApp da fila ao banco, Master Bot, campanhas, corrida entre varreduras |
| E2E | 3 fluxos Playwright | canal, Master Bot e campanha, rodando na fila de merge |
| Replay de migrations | todas | do zero num Postgres 17 com pgvector, mais o replay incremental base → PR |
| Baterias de IA | centenas de conversas por frente | lead simulado por LLM + juiz LLM (ver [10-agentes-de-ia.md](10-agentes-de-ia.md)) |

Total no CI em outubro de 2026: **4.517 testes**. O pre-commit (husky) roda typecheck e os testes afetados por
workspace e bloqueia o commit em falha.

Testes que viraram regra:

- Um teste varre os 11 workers e reprova fila sem o prefixo comum (o BullMQ não acusa fila sem
  produtor, então a verificação precisa ser ativa).
- Um teste-catraca reprova leitura de presença fora da função única de elegibilidade.
- Um teste trava a prioridade invertida da fila de saída contra quem tentar "consertar" dando prioridade à conversa.
- Testes que simulam o `Intl` do Node de produção com relógio fixo (o formato de meia-noite difere entre a máquina
  local e o Node de produção).
- Cada indicador do Analytics tem "o que é", "como é calculado" e "o que fazer", cobrados por teste.

## 2. O método: SDD + TDD cobrados por máquina

O método foi estruturado por José Gomes depois da entrada em produção, e vale para todo o time.

O repositório tem uma **constituição** (Spec Kit) que manda sobre método. Seus nove artigos nasceram de casos reais
documentados:

| Artigo | Regra |
|---|---|
| I | Test-first não negociável: o teste precisa falhar antes da implementação |
| II | `main` é produção, e o único caminho até ela é o CI verde |
| III | O teste tem dono, e o gate nunca passa vazio (gate que não resolve o diff sai com erro) |
| IV | Mock não prova semântica de SQL: migration se prova em Postgres real e todo script de escrita confere linhas afetadas |
| V | Nome vivo muda por expand/contract; migration mergeada é imutável |
| VI | Medir antes de afirmar: número sem consulta é hipótese, e "200 da Meta" não é entrega |
| VII | Produção que dispara sozinha tem trava humana |
| VIII | Inglês em tudo que nasce no código; português em tudo que se lê |
| IX | Toda peça de configuração diz de qual unidade de negócio é |

### Régua de risco

| Nível | O que é | O que exige |
|---|---|---|
| **L1** | só conteúdo (texto, cor, manual, doc, seed) | spec de uma página |
| **L2** | código em superfície existente, sem tráfego externo novo | spec + teste vermelho antes |
| **L3** | superfície nova, worker ou fila nova, migration em objeto vivo, contrato de rota com tráfego | contratos, análise, até 12 mutantes por classe de defeito, revisão cética |

### Gates do CI

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    pr["Pull request"] --> spec["gate de spec: o diff na superfície vigiada aponta uma spec"]
    pr --> obr["teste obrigatório para código"]
    pr --> verm["vermelho antes: os testes novos rodam no código da base, numa worktree, e precisam falhar lá"]
    pr --> runner["teste alcançável pelo runner"]
    pr --> l3["régua L3: mutantes cobrados"]
    pr --> delta["spec viva: delta e archive do OpenSpec"]
    pr --> conc["tarefa não disputada por outro PR aberto"]
    pr --> lint["catraca de lint: a dívida medida só encolhe"]
    pr --> mig["migrations: imutáveis, lint, replay do zero"]
    pr --> bu["cercado por unidade de negócio: o código comum não cita módulo de BU"]
    spec & obr & verm & runner & l3 & delta & conc & lint & mig & bu --> ok["veredito + sdd verdes"]

    class pr canal
    class spec,obr,verm,runner,l3,delta,conc,lint,mig,bu seg
    class ok destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Vermelho antes** com controle: um teste não tocado roda junto para provar que o ambiente da base funciona; se só o
  controle falha, o gate não conclui nada.
- **Mutantes**: o primeiro mutante sobrevivente, na primeira aplicação da régua L3, apontou um caso de borda real (a
  chave do limite de login precisava recuperar a janela mesmo se o Redis oscilasse entre o incremento e o TTL), tratado
  antes de chegar a qualquer usuário.
- **Esteira leve** (outubro de 2026): a medição mostrou CI com p50 de 1,9 min, 5% de reprovações quase todas espúrias e
  17 de 40 merges com conflito no changelog. Ajuste: mudança pequena (até 50 linhas, sem migration) passa só com o
  teste, L3 tem uma rodada de mutantes e o autor mergeia.

### Specs

- **105 specs de mudança**, uma pasta por mudança com carimbo de data e hora (proposta, aceite, testes).
- **23 specs vivas por capacidade** (OpenSpec), atualizadas por delta e arquivamento: login, conversão, fidelidade à
  fonte, horário da fila, conversa com IA, transferência, unidade de negócio explícita, segredos de canal, adiamento,
  citação, não lidas, consentimento de marketing, eventos de ticket, ticket por WhatsApp, aviso de fila no Slack,
  distribuição, logs sem segredo, envio de mensagens, migração de conta WhatsApp, modo manutenção, pipeline de CI/CD,
  pipeline SDD, sincronização de templates.

## 3. Convenções de código

- TypeScript estrito no backend e no frontend, ESM, Node 20.
- Backend é a fonte da verdade dos contratos; frontend nunca acessa o banco.
- Toda rota com autenticação e RBAC; Zod em toda entrada; workers capturam e logam erro, nunca deixam subir.
- Erros da Graph API da Meta tratados e traduzidos; cliente HTTP nunca loga erro cru.
- Typecheck do front é `tsc -b` (com project references, o `tsc --noEmit` na raiz não checa os subprojetos).
- Dependência do front só muda com lock novo commitado, e o PR roda o build (quebra de empacotamento não aparece no
  typecheck).
- Cores da marca vivem em exatamente dois lugares (tokens CSS e um módulo TypeScript).
- Toda peça de configuração começa pelo código da unidade de negócio; `ALL` marca o que é comum.

## 4. Documentação como superfície de engenharia

Cada tipo de conhecimento tem um lugar e um gatilho:

| Superfície | Gatilho |
|---|---|
| Manuais de uso (48) | função nova ou alterada, no mesmo PR; geram a base do Agente de Ajuda no build |
| Especificação dos blocos para LLM | mudança em bloco do bot; é o que o Agente Construtor lê |
| Arquitetura por módulo | worker, fila, flag ou módulo novo |
| Runbook | incidente, armadilha descoberta, mudança de infra ou processo |
| Changelog | decisão de arquitetura ou regra nova de processo |
| Fila de tarefas | tudo o que fica em aberto |
| Pipeline de dados | mudança em tabela exportada |

Regras: cada regra vive em um lugar só (os outros apontam para ela); contradição entre arquivos é corrigida na fonte no
mesmo PR; material de histórico (specs, prompts anteriores, changelog) não se reescreve.

## 5. Desenvolvimento assistido por IA

A maior parte do código foi escrita em par com o Claude Code, sob travas humanas explícitas:

- O guia do repositório começa pelas travas: nada destrutivo ou irreversível em conta, cluster, banco ou produção sem
  aprovação escrita na hora; leitura é livre; abrir PR e mergear com os checks verdes não precisa de permissão.
- **Todo plano reproduz as travas antes do primeiro passo.**
- As instruções do projeto para o assistente são versionadas e mudam por PR.
- Os gates de CI valem igual para código humano e gerado: spec, teste vermelho antes, mutantes, catraca.
- Operações de produção feitas com o assistente (por exemplo, a virada de conta AWS) foram executadas passo a passo,
  cada passo aprovado por escrito, com arquivo de estado e cronômetro.

## 6. Avaliação contínua das IAs

Antes de ir ao ar, cada frente passa por baterias de conversa com lead simulado por LLM e **juiz LLM** dando nota, e
cada número dito pela IA (preço, link, cupom) é conferido contra a fonte. Em produção, o procedimento 6 de validação
julga as conversas reais da IA e das pessoas. Detalhes em [10-agentes-de-ia.md](10-agentes-de-ia.md).
