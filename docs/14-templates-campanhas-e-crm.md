# 14 — Templates, campanhas e gateway para o CRM

> Retrato de novembro de 2026. As três portas de disparo de mensagem ativa e a integração com o CRM interno.

## 1. As três portas de disparo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    crm["CRM Zé Spot (réguas)"] -->|"① gateway de envio"| v["Validação única"]
    camp["Campanhas internas (painel)"] -->|"② assistente de 4 passos"| v
    conv["Atendente na conversa"] -->|"③ disparo pontual"| v
    v --> guard["Guardas: opt-out, atendimento em curso, janela, linha registrada"]
    guard --> b["Builder único de componentes"]
    b --> out["outbound-worker: prioridade abaixo da conversa, teto por número"]
    out --> meta["WhatsApp Cloud API"]
    meta -->|"status"| ev["Eventos ao CRM e status por destinatário"]

    class crm,meta,ev ext
    class camp,v,out app
    class conv canal
    class guard seg
    class b destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Todas usam o mesmo builder e a mesma validação: o que passa numa porta passa nas outras.

## 2. Templates

### Criador (wizard)

- Página inteira com preview ao vivo. Tipos: padrão, carrossel, cupom, oferta por tempo limitado e autenticação (Flow e
  pagamento com estrutura pronta, desabilitados).
- O backend é a fonte da verdade das regras da Meta: toda variável exige exemplo, rótulo de botão de código não é
  customizável, imagem 1,91:1 com recorte guiado (carrossel com proporção própria), corretor ortográfico por LLM que não
  bloqueia o salvamento.
- **UTM automático** no botão de link (origem, meio e campanha), com a ordem dos botões respeitada; a URL nunca passa pelo
  parser nativo, que codificaria a variável.
- **URL dinâmica**: uma variável por URL, só no fim; uma variável pode carregar vários parâmetros.
- O canal nasce **vazio** de propósito: a escolha da linha é sempre explícita, porque campo preenchido sozinho escapa da
  revisão.

### Ciclo de vida sincronizado com a Meta

| Operação | Comportamento | Por quê |
|---|---|---|
| Editar | decide a partir do estado atual na Graph API; nome e idioma são identidade; só aprovado, rejeitado e pausado aceitam edição; em aprovado os componentes são substituição total e o limite é uma edição por 24 h; nada é gravado antes do OK da Meta | a Meta é a fonte da verdade do template: a tela só confirma o que a Meta aceitou |
| Aprovar | o status chega pelo **webhook** de status de template, casando pelo ID | a aprovação chega em tempo real pelo worker, sem depender de tela aberta |
| Sincronizar | o auto-sync traz o status; o sync manual traz tudo, todas as páginas, com trava por conta | contas com mais de uma centena de templates exigem paginação completa da Graph API |
| Excluir | apaga primeiro na Meta, depois localmente; template em uso responde 409 nomeando quem usa (campanhas e bots, publicados e rascunhos); exige digitar o nome e avisa que o nome fica travado na Meta por 4 semanas | a exclusão na Meta vem primeiro, para o sync nunca trazer de volta um template removido |
| Pausar | pausado ou desabilitado viram "pendente", o que tira o template da lista que o CRM enxerga | |

### Envio: builder único

Os sete tipos de componente (cabeçalho de mídia ou texto com variável, botão de URL dinâmico, código de cupom,
expiração de oferta, código de verificação, token de Flow, carrossel com mídia e botões por card) são montados por **um
só builder**, usado pelo gateway, pelo bloco de template do bot, por campanhas, pelo teste e pelo atendente.

- Valida e devolve **todas** as pendências de uma vez, com 4xx acionável, antes de enfileirar.
- Mídia aprovada é re-hospedada e enviada por `media_id` (cache de 25 dias); o link de exemplo nunca é usado como URL de
  envio.
- Variáveis achatadas vindas do CRM: as N primeiras vão ao corpo (N declarado pelo template) e as seguintes aos botões. A
  ordem é o contrato: trocar duas posições mandaria o cupom para o link sem erro nenhum.
- Valor faltante é recusado pelo gateway: o exemplo aprovado nunca vira valor de envio.
- Texto renderizado gravado em todo caminho, para chat, PDF e Data Warehouse mostrarem o que o lead leu.

## 3. Campanhas internas

| Etapa | Desenho |
|---|---|
| Assistente | 4 passos: linha → template (filtrado por conta, com busca) → público (busca de contatos ou telefones colados; "toda a base" foi removido) → revisão |
| Validação antes de enfileirar | template aprovado, linha conectada e registrada, mesma conta, requisitos de envio, variáveis preenchidas |
| Pulados | uma linha com motivo, não ausência: opt-out, sem telefone, duplicata do 9º dígito; blacklist avaliada antes da deduplicação |
| Status por destinatário | espelha a mensagem e só anda para a frente; "pulado" nunca é sobrescrito; "enviado" exige que ainda esteja pendente, e o percentual reflete só o que a Meta confirmou |
| Agendar e retomar | varredura de 1 min inicia campanha agendada vencida, retoma campanha parada há 10 min e finaliza a órfã |
| Prioridade | abaixo da conversa na fila de saída; teto de envio por número vindo do nível de throughput da Meta |
| Repetir e desativar | repetir é duplicar como rascunho; desativar não é excluir (excluir apagaria a atribuição das conversas) |
| Funil | público, enviadas, não receberam (por motivo), entregues, lidas, respostas em até 72 h, com a janela pela data do disparo |

O worker de campanha grava pelo mesmo caminho das mensagens; isso sustenta o filtro "só quem interagiu", o texto
renderizado e a atribuição da resposta.

## 4. Gateway para o CRM

O CRM interno (Zé Spot, documentado em `zespot-crm-e-analytics` neste portfólio) é dono da base, da segmentação e das
réguas. O DescoFlow envia e devolve eventos.

- **Endpoint drop-in** do disparador anterior: autenticação por chave de API, template pelo nome, roteado pela linha do
  template, variáveis numeradas, fila com prioridade.
- **Lista de templates** para o CRM: só aprovados, deduplicados por nome, sem os não enviáveis.
- **Idempotência por campanha**: claim de 10 min (menor que a visibilidade da fila do CRM) e resultado por 24 h; o retry
  recebe "duplicado". Com o Redis fora, o envio é liberado (fail-open).
- **Chave do contato do CRM** gravada no disparo e exportada, para o Data Warehouse juntar os contatos sem casar por
  e-mail ou telefone.
- **Guarda de atendimento** (atrás de flag, ligada): template de **marketing** é recusado quando o lead tem atendente,
  está na fila ou falou com o bot nas últimas 48 h (a mesma janela do CRM). Utilidade e autenticação sempre passam. A
  resposta é exatamente `in_attendance`, nunca "suprimido", que o CRM leria como descadastro.
- **Atribuição de campanha na conversa**: o ID externo da campanha é gravado na conversa pela mensagem citada ou pelo
  disparo recente ao mesmo telefone, e a tela mostra "veio de um disparo nosso". Assim, toda conversa nascida de disparo entra na
  atribuição.

Durante a transição, o CRM disparou pelas duas plataformas ao mesmo tempo, escolhendo pelo template; desde agosto de
2026 o DescoFlow substitui a plataforma anterior nesse caminho.

## 5. Eventos para o CRM

| Evento | Quando | Notas |
|---|---|---|
| Status de mensagem | a cada webhook de status | falha de envio emitida com o erro real da Meta, pela mesma função compartilhada da API |
| Ticket aberto e fechado | conversa humana | fire-and-forget, endereço estável atrás de CDN |
| Ticket do bot | primeira fala com a IA (atrás de flag) | identificador de evento distinto do humano; o encerramento fecha os dois; claim por conversa e dia |
| Ciclo do ticket no endpoint de produto | criado, primeira resposta, resolvido | sempre com a fila; ticket de WhatsApp sai pelo celular quando o contato não tem e-mail |
| Recusa de marketing | bloco de consentimento | vira opt-out em todos os canais do CRM |
| Close de reforço | 10 min depois do encerramento, exceto se o mesmo contato tiver conversa viva | a fila do CRM não garante ordem; o reforço fecha o ticket mesmo quando o "fechar" chega antes do "abrir" |

## 6. Trava humana nas réguas

As réguas do CRM disparam sozinhas, o dia inteiro, para leads reais. Um nó apontando para template inexistente não dá
erro na tela de ninguém: o lead simplesmente não recebe. Por isso o repositório define uma trava explícita: trocar
template de régua viva, mexer no mapeamento de variáveis (a ordem é o contrato), excluir ou editar template em uso exige
aprovação escrita na hora, com o ensaio em `BEGIN … ROLLBACK` mostrando o antes e o depois, filtrando sempre pelo
identificador do workflow (o ID do nó não é único entre réguas e um ensaio mostrou que um filtro por nó alteraria a régua
de outro produto).
