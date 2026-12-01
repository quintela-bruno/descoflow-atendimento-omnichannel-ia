# 12 — Filas humanas e distribuição justa

> Retrato de novembro de 2026. Como o lead chega a uma pessoa, quem recebe, e o que acontece quando ninguém pode
> receber.

## 1. Ciclo de vida da conversa

```mermaid
stateDiagram-v2
    [*] --> Bot: conversa nasce (Master Bot)
    Bot --> Fila: transferência
    Bot --> Encerrada: bot resolve
    Bot --> Arquivada: abandono (varredura) ou inatividade
    Fila --> Atendimento: claim atômico (distribuição)
    Fila --> Bot: fila fechada que não aceita espera
    Atendimento --> Fila: transferência ou devolução por timeout de aceite
    Atendimento --> Adiada: snooze com prazo
    Adiada --> Atendimento: lead responde ou prazo vence
    Atendimento --> Encerrada: atendente resolve (NPS)
    Encerrada --> Atendimento: lead volta em até 5 min
    Encerrada --> [*]
    Arquivada --> [*]
```

Todo encerramento declara **quem** encerrou: atendente, bot, expirado (varredura de abandono) ou sistema. O desfecho é
parâmetro obrigatório e é zerado ao reabrir.

## 2. Distribuição justa (push + drain)

Critério de escolha, nesta ordem:

1. menos conversas ativas;
2. quem recebeu o último lead (de qualquer status) há mais tempo;
3. prioridade do agente;
4. ID, só para o resultado ser determinístico.

| Elemento | Desenho |
|---|---|
| Carga do agente | contada no Postgres por índice parcial, não por contador no Redis (os contadores dessincronizavam) |
| Claim atômico | um único UPDATE só atribui se a conversa ainda está na fila **e** o agente ainda tem vaga; fecha a corrida entre os drains da API e do worker |
| Gatilhos de drain | entrada na fila, vaga liberada, agente ficando online, agente entrando na fila, retomada de pausa |
| Ordem | FIFO; transferência vai para o fim da fila, sem devolução automática |
| Elegibilidade | uma função única responde "recebe desta fila agora?" (uma única implementação); um teste-catraca reprova leitura de presença fora dela |
| Feature flag | ligada em produção |

Casos reais que moldaram o desenho:

- O desempate conta conversas em qualquer status, para quem acabou de resolver não empatar com quem está ocioso.
- Entrar na fila dispara o drain na hora, sem esperar a próxima varredura, inclusive em fila de uma pessoa.
- Devolução sem alternativa (medido: 16 de 17 devoluções num dia) não reinicia a espera: sem outro agente, a conversa é
  retida, preservando tempo de espera e contador.

## 3. Presença e pausa

- **Presença no Redis** com TTL de 300 s e heartbeat de 60 s rodando num Web Worker (o navegador estrangula timers em
  aba oculta). Painel aberto conta como presença; a única condição de saída automática é 2 h sem interação, com a
  pergunta "ainda está aí?" 10 min antes.
- **Escolha persistida** (disponível, ausente, offline) gravada só quando muda. O heartbeat leva etiqueta própria: com a
  escolha em ausente ou offline, ele não renova presença, não drena e não regrava a escolha. Trocar o status avisa todas
  as abas.
- **Pausa por fila**: atributo da filiação, não da pessoa; o atendente escolhe de quais filas recebe pelo botão de
  status. Atribuição nominal ignora a pausa.
- **Ausente conta como alguém da fila**: a pausa de almoço segura o lead na fila em vez de devolvê-lo ao bot.
- O cabeçalho mostra o estado real (inclusive "Disponível (pausado)"); a tela de usuários separa "Offline (escolha)" de
  "Sem sinal".

Regras de presença travadas por teste: um ping isolado não renova a presença de quem está ausente; atualizar a página
não muda a escolha do atendente; só o heartbeat etiquetado conta, e ele nunca regrava "online" nem drena para quem se
marcou offline.

## 4. Timeout de aceite e posse

- Sem a primeira resposta em 4 min, a conversa volta ao fim da fila, com no máximo 2 devoluções; na terceira, fica, e o
  supervisor recebe os nomes de quem não respondeu.
- Quem falou com algum lead nos últimos 4 min ganha uma prorrogação.
- Sem outro agente disponível, a conversa é retida (teto de cerca de 1 h). Pode ser desligado por fila.
- **Quem responde primeiro fica**: responder conversa sem dono, ou de dono que nunca falou, transfere a posse, sem
  saudação duplicada (a saudação do agente tem claim por agente; antes saía em dobro, sempre com 4 min de intervalo).
- **Quem pede a ligação fica com o lead**, mesmo offline (ver [13-canais-e-voz.md](13-canais-e-voz.md)).

## 5. Nada encerra conversa por tempo

Até agosto de 2026, o "timeout da fila" **resolvia** a conversa de quem ainda esperava. Isso disparava NPS de um
atendimento que não aconteceu, fechava o ticket no CRM e apagava a demora dos indicadores. A decisão:

| Antes | Depois |
|---|---|
| timeout da fila resolvia o lead | **alerta de demora** ao supervisor: varredura de 1 min, tempo do mais antigo, atendentes disponíveis, cooldown, nada fora do expediente |
| conversa com atendente podia ser fechada por tempo | nunca é fechada; é sinalizada depois de 24 h parada, sem repetição |
| varredura "resolvia" abandonadas | varredura só toca conversa sem atendente e **arquiva** (bot sem fala do lead há 4 h; fila parada há 24 h), fechando o ticket no CRM |

## 6. Horário, fila fechada e mensagens automáticas

- Horário por dia da semana, com feriados; status da fila e próxima abertura publicados como variáveis para os bots.
- **Transferência humana para fila fechada** que não aceita espera, ou fila sem ninguém online, leva o lead ao início do
  fluxo do **bot dono da fila**, com frase de ponte. O lead sempre recebe resposta, mesmo com a fila fechada.
- **Consultor disponível abre a fila** mesmo fora do horário.
- Mensagens automáticas: aviso de entrada (com versão própria fora do horário, que não promete prazo) e saudação do
  agente. O aviso de entrada prometia "em instantes" numa sexta à noite; ganhou texto próprio.
- **Aviso a quem escreve enquanto espera**: menu com até 3 opções, janela de 30 min para texto, cooldown de 20 min, até 3
  avisos; "voltar ao bot" injeta um texto que os atalhos capturam. O aviso confere o estado da conversa no mesmo UPDATE
  que grava, para não sair para quem acabou de ser atribuído.
- **Duas travas para oferecer espera**: a fila precisa aceitar espera **e** o menu de fora do expediente não pode ter o
  botão (um botão morto recebeu dezenas de cliques sem nenhuma entrada).

## 7. Ferramentas do atendente e do supervisor

| Função | Comportamento |
|---|---|
| Continuidade de 5 min | lead que escreve até 5 min depois do encerramento reabre a **mesma** conversa com o consultor anterior, se ele tem vaga; motivo medido: metade dos retornos rápidos terminava arquivada sem resposta |
| Adiamento | arquiva com prazo; a resposta do lead retoma na hora; prazo vencido notifica o dono; aba própria; reabertura sem fila volta ao bot |
| Encerramento em massa | até 100 conversas com confirmação digitada; autorização por conversa (admin: todas; supervisor: das suas filas; agente: as dele); mensagem opcional antes (texto na janela ou template validado); macro de encerramento com cupom configurável por fila |
| Assumir em lote | conversas paradas com o bot passadas a um humano, com claim atômico |
| Painel da fila | quem espera, quem atende, conversas com o bot, "ver todas", encerrar dali |
| Iniciar atendimento | o suporte começa a conversa com quem nunca escreveu |
| Nota na transferência | em destaque para quem recebe |
| Slack por fila | alerta de demora e lista diária de conversas para reabrir no canal escolhido pela fila |
| Supervisor configura a fila | admin edita qualquer fila; supervisor membro edita só a sua (a guarda fica no handler, porque concessão de página contornava o papel) |

## 8. Notificações

- Mensagem nova vai ao agente atribuído; na fila sem dono, a todos os agentes da fila; com o bot, a ninguém. O fan-out
  para supervisores foi removido por gerar ruído.
- Lead atribuído vira toast cumulativo em rajada, nunca janela modal.
- Três sons distintos (mensagem, atribuição, alerta), notificação do sistema operacional com a aba oculta, lista fechada
  de tipos que interrompem, contador de não lidas.

## 9. NPS

Disparado ao **resolver** (arquivar não dispara), pergunta de 0 a 10 por texto (a lista interativa do WhatsApp aceita no
máximo 10 itens), só um número isolado conta, captura antes de criar conversa nova (janela de 48 h), nota guardada num
snapshot que liga agente, fila, bot e canal. NPS só no atendimento finalizado, não em encerramento por inatividade.

## 10. Como a distribuição é auditada

O procedimento de validação 3 responde, com dados de produção: o funil completo de cada fila (11 seções, com a fila
**derivada** e não lida de uma coluna que cobre só uma parte dos casos), por que um lead específico foi para um
atendente (presença reconstruída pelo access log), lacunas da base de conhecimento e atendimento dentro e fora do
expediente. O procedimento 4 provou, antes de ligar o autoscaling, que várias réplicas do worker não duplicam
distribuição nem mensagens.
