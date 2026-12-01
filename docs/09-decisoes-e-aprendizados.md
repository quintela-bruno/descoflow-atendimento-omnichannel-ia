# 09 — Decisões e aprendizados

> Retrato de novembro de 2026. ADRs resumidos, desafios de engenharia resolvidos e lições, na ordem em que aconteceram.

## 1. Decisões de arquitetura (ADRs resumidos)

| # | Quando | Decisão | Alternativas descartadas | Por quê / consequência |
|---|---|---|---|---|
| 1 | mar/2026 | **Fastify** no backend | Express | performance e TypeScript nativo; hooks por requisição sustentaram depois rate limit por sessão, modo manutenção e log de uma linha |
| 2 | mar/2026 | **Single-tenant** | multi-tenant desde o início | o cliente é a própria empresa; a separação que importou foi por unidade de negócio |
| 3 | abr/2026 | **Sair do Supabase para Postgres direto, sem ORM**, com query builder próprio compatível com a API que o código já usava | manter Supabase; adotar ORM | o frontend inicial (gerado com Lovable) falava com Supabase; o builder manteve o código e deu controle do SQL; consequência: a regra "SQL se prova em Postgres real", com integração contra Postgres no CI |
| 4 | abr/2026 | **Realtime por Socket.IO com adapter Redis; workers publicam por emitter** | servidor de socket no worker | fan-out entre réplicas e eventos que sobrevivem a deploy |
| 5 | abr/2026 | **Dois processos, mesma imagem** | monólito único | carga de fila escala separado da HTTP; o CD passou a promover as duas juntas |
| 6 | mar–abr/2026 | **Motor de bots próprio e webhook direto na API** (BullMQ na frente) | n8n ou Flowise como motor; API Gateway + SQS | menos peças; idempotência em duas camadas; fluxos da plataforma anterior reconstruídos, nunca importados |
| 7 | jun/2026 | **DescoFlow como gateway de WhatsApp do CRM**, com endpoint drop-in do disparador anterior | reescrever o CRM | a plataforma anterior saiu do caminho sem tocar no CRM |
| 8 | jun–set/2026 | **Cofre de credenciais central** com escolha determinística (escopo exato → nome designado → curinga, empate pela mais antiga) | chaves em variáveis de ambiente | cadastrar credencial nova nunca troca o modelo que a produção usa |
| 9 | jul/2026 | **Export ao Data Warehouse por padrão único (ELT)**; consumidor novo ganha view, não trilha | uma trilha por consumidor | um caminho para auditar; uma trilha dedicada de consentimento, redundante, foi removida |
| 10 | jul/2026 | **Distribuição justa em push + drain** com claim atômico no Postgres | contadores de carga no Redis | contadores dessincronizavam; o UPDATE condicional fecha a corrida entre API e worker |
| 11 | ago/2026 | **Nada encerra conversa por tempo**: o timeout da fila virou alerta de demora | encerramento automático por inatividade | o timeout resolvia quem esperava, disparava NPS de atendimento que não houve, fechava ticket e escondia a demora dos indicadores |
| 12 | ago/2026 | **Prioridade invertida na fila de saída e teto por número de telefone** | prioridade para a conversa; teto por fila | no BullMQ, job com prioridade é servido depois do sem prioridade; o teto por número é como a Meta conta e vale para toda a frota |
| 13 | ago/2026 | **KEDA pelo tamanho da fila de entrada** | gatilho de CPU ou memória; fila de saída | carga de E/S: 1.500 mensagens acumuladas com 5% de CPU |
| 14 | set/2026 | **Banco próprio**: RDS PostgreSQL 17 Multi-AZ, saindo do Aurora compartilhado | ficar no compartilhado | carga concorrente de outro sistema manteve o banco compartilhado 71 h com CPU em 81%; Multi-AZ custa o mesmo que Aurora sem réplica; virada com 3 min 53 s de escrita pausada |
| 15 | set/2026 | **`main` = produção, sem staging, com porta**: ruleset, fila de merge, deploy dependente do CI, API antes do front | ambiente de staging | flags e gates protegem melhor que um ambiente que diverge; a API sobe antes do front, e rota nova já existe quando a tela chega |
| 16 | set–out/2026 | **SDD + TDD cobrados por máquina** com régua L1/L2/L3 e mutantes | revisão manual | o gate prova que o teste falhava antes; a esteira foi aliviada depois de medida |
| 17 | set/2026 | **Migrations num Job do chart, antes do código**, replay do zero no CI, migration imutável | migration manual depois do rollout | "banco antes do código"; Job falho para o deploy |
| 18 | set–out/2026 | **Fila de tarefas como fonte única do que está aberto** e runbook separado do guia | pendências espalhadas em documentos | 42 tarefas migradas de uma vez; 50 lições viraram runbook com âncoras |
| 19 | set–out/2026 | **Módulos removíveis por unidade de negócio** e **unidade explícita em toda peça** | ramificar código por BU | gate de CI reprova o comum citando o módulo; 44 peças legadas renomeadas por ID em transação tudo-ou-nada |
| 20 | out/2026 | **CD sobe só o que mudou** | sempre reiniciar tudo | 20 de 38 merges não tocavam código e reiniciavam tudo |
| 21 | out/2026 | **Migração para conta AWS dedicada**: construir em paralelo, ensaiar, virar numa janela com escrita pausada, observar com o antigo intacto | ligar o cluster novo ao banco atual; snapshot entre contas na virada; replicação lógica | nunca duas fontes de escrita; nada muda no antigo antes da virada (ver [15](15-migracao-para-conta-aws-dedicada.md)) |
| 22 | out/2026 | **SSO Google como única porta**; o cadastro ativo continua sendo a trava | manter login por senha | zero migration, zero indisponibilidade; troca de e-mail vira novo cadastro confirmado, para não reescrever relatórios |
| 23 | out/2026 | **Listas de permitidos** para segredo de canal e para campos de erro no log | listas de proibidos | lista de permitidos falha fechada: campo novo fica fora até ser liberado |
| 24 | ago/2026 | **RBAC em duas dimensões** (papel × páginas) | só papéis | permite dar a um agente uma página de supervisor sem promovê-lo; super admin nunca contornável |
| 25 | nov/2026 | **NodePool dedicado** sem consolidação em horário comercial | janela de silêncio na infraestrutura compartilhada | o pedido de janela afetaria outros times; na conta dedicada o isolamento ficou barato |

## 2. Desafios de engenharia resolvidos

| Quando | Desafio | Solução adotada | Resultado e regra |
|---|---|---|---|
| abr/2026 | tempo real entre várias réplicas, com o autoscaler de nós consolidando pods | emitter via Redis para os workers, reentrada automática na sala ao reconectar, anotação contra despejo, JOIN explícito no builder | tempo real que sobrevive a reconexão e a reescalonamento |
| jun/2026 | comandos bloqueantes do BullMQ dividindo conexão com um cliente Redis configurado com timeout global | conexão dedicada por worker, sem timeout de comando | consumo contínuo das filas; regra: conexão do BullMQ nunca tem timeout de comando |
| jun/2026 | garantir que o cluster rode exatamente a imagem esperada (a API ficou 44 dias numa versão anterior porque um objeto do GitOps não sincronizava) | Job de migration refeito; verificação que compara a imagem em execução com o SHA esperado; revisão exposta no `/healthz` | toda entrega conferida pelo SHA; CRD conferido antes de usar tipo novo |
| ago/2026 | rate limit atrás de balanceador, com a empresa inteira saindo pelos mesmos IPs | limite por sessão; refresh que separa credencial recusada de falha transitória; polling do webchat fora da cota do painel | sessões estáveis no pico; regra: IP nunca é chave atrás de proxy |
| ago/2026 | no BullMQ, o intervalo faz parte da identidade do job repetível | upsert que remove agendamentos divergentes | mudança de agenda idempotente, medida depois de aplicada |
| ago/2026 | durabilidade dos jobs guardados no Redis | política `noeviction` e alarme crítico de memória | nenhuma chave de fila despejada |
| ago/2026 | autoscaling da API comprovado de ponta a ponta | servidor de métricas instalado com o time de infraestrutura; HPA conferido no cluster | regra: a prova é o HPA declarar que escala, não o pod de pé |
| ago/2026 | disparo de milhares de templates na mesma linha do atendimento de vendas | prioridade invertida, concorrência 50, adiamento sem gastar tentativa, teto por número, KEDA | no mesmo dia, carga 13× maior que o recorde passou sem 429 |
| ago/2026 | envio idempotente com retentativas na fila de saída | guarda pelo ID do provedor: mensagem já aceita não é reenviada | pergunta padrão de revisão: "o que acontece se este job rodar duas vezes?" |
| ago/2026 | carga concorrente de outro sistema no Aurora compartilhado (CPU em 81% por 71 h) | diagnóstico por delta de 24 h; banco próprio RDS PostgreSQL 17 Multi-AZ | isolamento do banco e virada com 3 min 53 s de escrita pausada |
| ago/2026 | precisão da IA de vendas em preço e links de pagamento (o modelo errava a cópia de 6,7% dos links) | contrato de saída anexado a cada turno; reparo de URL contra as fontes | regra: instrução não vence mecanismo |
| set/2026 | pico de disparo coincidindo com o autoscaler criando nós e consolidando os antigos | piso de 2 réplicas, balde próprio para webhook, espalhamento por nó e, depois, pool dedicado | capacidade provada no minuto do pico |
| set/2026 | escolha de credencial determinística no cofre central | regra pura e testada: escopo exato, nome designado, curinga, empate pela mais antiga | cadastrar credencial nova nunca muda o comportamento da produção |
| set/2026 | eventos entre sistemas chegando fora de ordem na fila do CRM | close de reforço 10 min depois da abertura | tickets do CRM consistentes; "saiu" não é "pegou lá" |
| set/2026 | contador de tentativas de login resiliente a oscilação do Redis entre incremento e TTL | chave sem expiração ganha a janela de volta na leitura; chave vencida libera | caso encontrado por teste de mutação, antes de chegar a qualquer usuário |
| ago e out/2026 | sequência de protocolo e relógio das filas no `Intl` do Node de produção | sequência sem truncar; leitor único de relógio com ciclo de 24 h | testes com relógio fixo e o `Intl` da produção |
| out/2026 | aviso automático de espera concorrendo com a distribuição | checar e gravar no mesmo UPDATE | mensagem automática que depende de estado confere o estado no comando que grava |
| set–nov/2026 | integrações assíncronas verificáveis de ponta a ponta | teste que confere o prefixo das 11 filas; aprovação de template num worker; sync paginado com trava por conta; lista vazia de números (comum durante a migração de moeda da conta WhatsApp) não desativa nada | regra: integração assíncrona tem verificação ativa |

## 3. Trade-offs assumidos

- **Sem staging**: cada mudança vai direto à produção, compensada por flags, gates e procedimentos de validação.
  Resultado: o que está no ar é medido (revisão no `/healthz`), não suposto.
- **Single-tenant**: menos complexidade agora; a arquitetura stateless, o RBAC em duas dimensões e a unidade explícita
  em toda peça deixam a porta aberta.
- **Chart corporativo de outro time**: menos YAML próprio, mas mudanças no chart viram pull request em outro
  repositório e entregas precisam esperar o merge de lá.
- **ArgoCD por polling**: sem webhook (o servidor é privado), a revisão nova leva de 2 a 5 minutos para chegar.
- **IA com custo controlado**: modelo de raciocínio rápido para vendas (Gemini 2.5 Flash) e GPT-4.1 para suporte;
  migração para a família GPT-5 adiada de propósito, com gatilho objetivo e critério de aceite definidos.

## 4. Lições que viraram regra

1. **Instrução não vence mecanismo.** O que precisa acontecer sempre vai para o motor (busca forçada, contrato por turno,
   reparo de link), não para o prompt.
2. **Medir antes de afirmar.** Toda alegação de capacidade, causa ou correção vem com a consulta que a prova.
3. **Mock não prova SQL.** Integração com Postgres e Redis reais no CI; ensaio em `BEGIN … ROLLBACK` antes de escrever.
4. **Validar com o papel de quem pediu, não com admin.** Toda tela de escopo é conferida com o papel do usuário final.
5. **A tela precisa saber dizer "não sei".** Dado ausente, conversa arquivada e erro de carga têm representação
   própria na interface, distinta de "vazio".
6. **Duas travas para todo botão.** Toda opção oferecida ao lead passa pela regra do sistema e pela do desenho do
   fluxo.
7. **Quem relaxa uma validação assume o que ela passou a prometer.**

## 5. Próximos passos (registrados no repositório)

- Desligar a conta AWS antiga, em plano separado.
- GitOps sabendo do deploy na hora (em novembro de 2026, por polling).
- Grupos de acesso e escopo de dados por time.
- Migrar o envio de marketing do WhatsApp para a Marketing Messages API antes da mudança de política da Meta prevista
  para 2027.
- WhatsApp Flows e pagamentos pelo WhatsApp (dependem de liberação e de parceiro); canal de comentários do Instagram.
- Receber ligação do lead aberta ao time (pronto no código, depende de decisão de operação).
- Migração dos agentes para a família GPT-5, com a mesma bateria de casos de teste antes e depois.
- Novas frentes de atendimento a partir do padrão existente (pós-graduação e B2B foram montados em dias a partir de
  frentes anteriores).
