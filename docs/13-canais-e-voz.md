# 13 — Canais e voz

> Retrato de novembro de 2026. Cinco canais de texto e ligação de voz pelo WhatsApp, todos pelo mesmo caminho de
> entrada assíncrono.

## 1. Caminho comum

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    wa["WhatsApp"] --> whm["Rota única para todas as linhas"]
    ig["Instagram"] --> whi["Rota do Instagram"]
    ms["Messenger"] --> whmsg["Rota do Messenger"]
    tg["Telegram"] --> wht["Rota por canal"]
    wc["Webchat"] --> wcr["Rotas públicas do widget"]
    whm & whi & whmsg --> hmac["HMAC-SHA256 no corpo cru"]
    wht --> tok["Secret token do canal"]
    wcr --> sess["Token de sessão do visitante"]
    hmac & tok & sess --> q["Fila inbound-messages"]
    q --> w["inbound-worker: dedup, contato, conversa, mídia, bot"]

    class wa,ig,ms,tg,wc canal
    class whm,whi,whmsg,wht,wcr,w app
    class hmac,tok,sess seg
    class q infra
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

Qualquer canal novo entra pelo mesmo caminho: resposta imediata, fila, worker idempotente.

## 2. WhatsApp

### Várias linhas por conta

| Elemento | Desenho |
|---|---|
| Unidade de cadastro | a conta do WhatsApp Business (um token por conta); cada número é um canal |
| Descoberta | sincronizar descobre as linhas pela Graph API, desativa as removidas e preserva apelidos; ressincronia horária |
| Callback | uma única URL atende todas as linhas; a linha é resolvida pelo número de destino do payload |
| Envio | só linha conectada **e** registrada na Cloud API envia ("verificada" não basta); cliente criado por factory a partir da linha e da conta |
| Saúde | qualidade, limite, status de conexão e throughput de cada linha ao vivo e em snapshots horários; custo oficial por categoria pela API de pricing (só admin) |
| Perfil de negócios | foto, sobre, descrição, endereço, e-mail, vertical e sites por linha, com upload resumível da foto |
| Migração de moeda da conta | durante a migração, a conta antiga devolve lista **vazia** de números: o worker desativaria todas as linhas e o webhook descartaria mensagens. Lista vazia não desativa nada, e uma janela de migração foi criada |

### Identidade do contato

- **BSUID / usernames** (mudança da Meta para leads com telefone oculto): identidade dupla telefone + BSUID; a resolução
  procura primeiro pelo BSUID; BSUID nunca é gravado na coluna de telefone; template de autenticação para contato só com
  BSUID é recusado sem retry.
- **9º dígito brasileiro**: a Meta devolve o número sem o 9 para parte dos DDDs. O sistema procura sempre pelas duas
  grafias; telefone fixo não ganha 9. Havia dezenas de pares de contato duplicados, com aceite de LGPD de um lado e
  disparo saindo pelo outro.
- **Clique de anúncio** (Click-to-WhatsApp): o identificador do clique fica na conversa, para atribuição.

### Janela de 24 h

- Fora da janela, o estado é "só template" (âmbar), nunca "fechado": é **aviso, não bloqueio**. Medido: parte das
  conversas sem inbound tinha resposta recente do mesmo contato em outra conversa; bloquear calaria quem podia falar.
  Quem decide é a Meta, e o motivo real da recusa aparece traduzido na tela.
- Template não abre janela; quem abre é a resposta do lead ou uma chamada conectada.

### Erros da Graph API tratados

Credencial recusada (falha definitiva, uma tentativa em vez de cinco), fora da janela, limitação de frequência, mídia
recusada (causa: usar o link de exemplo como URL de envio), template de autenticação para BSUID, linha não registrada,
ligação sem permissão, edição tratada como criação de template. A tela traduz sete códigos de falha de envio. O log nunca
recebe o erro HTTP cru: cabeçalhos e credenciais da conta ficam fora da linha de log.

## 3. Instagram Direct e Messenger

- Cliente próprio no formato da plataforma Messenger. **O envio sai pela Página, inclusive no Instagram**; o ID da conta
  do Instagram serve só para rotear o webhook. A Graph API responde ao envio por esse ID com um erro de
  "capability" pouco descritivo, por isso o cliente envia sempre pela Página.
- Janela: até 24 h envio normal; de 24 h a 7 dias, só atendente humano com a tag de agente humano (o bot nunca usa);
  depois disso, ninguém envia. A recusa acontece antes de chamar a Meta.
- Paridade com o WhatsApp: mídia copiada para o S3 na hora (a URL do webhook expira), perfil do contato, transcrição de
  áudio, NPS, recibo de leitura, resposta a story, referral; menu vira quick replies.
- **Só mensagem direta ativa o bot**: menção em story guarda só o contato (a trava é do canal, no worker de entrada).
- Acesso avançado às permissões de mensagens aprovado pela Meta em outubro de 2026, depois de um App Review com uma
  página de demonstração construída para isso (atrás de flag, sem exibir token). A partir daí entraram as frentes de
  triagem do Instagram em duas unidades de negócio.

## 4. Telegram

Bot conectado por webhook com header de segredo próprio por canal, registro com um clique, mesmo caminho de entrada dos
demais canais.

## 5. Webchat próprio

### Widget

- TypeScript puro em **Shadow DOM** (isola o CSS do site hospedeiro), build IIFE separado da SPA, com nome fixo e cache
  curto; polling adaptativo; API JavaScript global para definir variáveis e ações a partir do site.
- **Designer** no painel com três abas (janela, ícone flutuante, instalação), preview ao vivo, rascunho e publicado
  separados (o widget lê só o publicado, com cache de 60 s), upload de ícone com URL durável re-assinada a cada acesso.
- **A conversa só nasce na primeira mensagem ou anexo**, o que mantém o inbox livre de milhares de aberturas de widget
  sem conversa por mês.
- Visitante que volta vê o próprio histórico e ainda pode responder uma pesquisa pendente; upload de imagem e áudio pelo
  visitante; "digitando"; limite de 4.000 caracteres; notas internas filtradas.
- Segurança: CORS por escopo (rotas públicas refletem a origem sem credenciais e a validam contra os domínios permitidos
  do canal), token de sessão em header, anti-IDOR na mídia (a chave precisa conter o ID da conversa).

### Aluno logado

O site injeta o token de sessão do aluno no widget. O backend troca o token por um veredito na API de contratos de outro
time, **sem persistir o token**; chaves de veredito vindas do cliente são descartadas; 401 ou 403 significam "não deu
para verificar", nunca "não é aluno". É assim que o suporte do pré-vestibular verifica matrícula sem pedir dados.

### Cookies de atribuição de venda

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador do lead
        participant V as Navegador do lead
        participant W as Widget
    end
    box rgb(220,252,231) DescoFlow
        participant A as API
        participant C as Consultor
    end
    box rgb(254,243,199) Venda e dados
        participant K as Checkout do site
        participant D as Data Warehouse
    end

    C->>A: digita a primeira mensagem na conversa
    V->>W: próximo poll
    W->>A: busca mensagens
    A-->>W: regra de atribuição (dono atual que digitou)
    W->>V: grava 3 cookies first-party por 90 dias (data, ID da conversa, ID do consultor)
    V->>K: compra
    K->>D: evento de compra com o ID da conversa
    D->>D: join com a view de atribuição do atendimento
```

- Gravados só depois que o dono da conversa **digitou** (mediana de cerca de 1 min e meio); vence o último que digitou;
  nunca o e-mail do consultor.
- O domínio do cookie é configurado para chegar ao subdomínio do checkout; o Safari limita a 7 dias.
- A leitura no checkout e o consentimento ficam do lado do site.

## 6. Ligação de voz pelo WhatsApp

| Aspecto | Desenho |
|---|---|
| Ativação | atrás de flag; habilitação **por linha** na Meta, fora do deploy (o ícone pode levar até 7 dias para aparecer ao lead) |
| Versão da API | cliente HTTP separado, porque a Calling API só existe a partir da versão 23 e subir a versão global moveria tudo |
| Permissão | nunca se liga sem permissão do lead; dura 7 dias ou é permanente e cai depois de 4 chamadas não atendidas; limites de pedido (1 a cada 24 h, 2 a cada 7 dias); o pedido em texto livre só vale na janela de 24 h, fora dela por template pago com o componente de pedido |
| Fonte da verdade | a Meta decide se o botão aparece; a tela usa projeção local para mostrar e consulta ao vivo para agir |
| Mídia | WebRTC no navegador do atendente, sinalização servidor a servidor; SDP num blob único, sem trickle (o front espera a coleta de ICE por até 3 s); STUN e TURN por configuração |
| Atender | claim atômico; quem perde vê "atendida por outro"; dois eventos de fim de chamada são resolvidos com a condição de estado final dentro do UPDATE |
| Encerrar | obrigatório na Meta: chamada pendurada custa |
| Posse | **quem pede a ligação fica com o lead**, mesmo offline e sem consultar presença; isso impede o bot de acordar com o "oi" do lead. A correção foi de posse da conversa, não um `if` no motor |
| Pesquisa de qualidade | sim/não ao fim da chamada, separada do NPS; três estados (não perguntada, sem resposta, respondida) exportados ao Data Warehouse, para não confundir silêncio com aprovação |
| Custo | pulsos de 6 s arredondados para cima; chamada do lead é grátis; não há gravação |

Primeira ligação em produção em setembro de 2026, numa linha piloto. Chamada de saída e de entrada prontas; abrir ao
time é configuração por linha, não deploy.
