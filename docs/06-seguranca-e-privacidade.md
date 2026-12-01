# 06 — Segurança e privacidade

> Retrato de novembro de 2026. Descreve os controles implantados e o processo contínuo de gestão de risco.

## 1. Superfícies expostas

| Superfície | Quem chama | Como autentica |
|---|---|---|
| Painel (SPA) e API `/api/*` | atendentes, supervisores, admins | SSO Google + JWT + RBAC + permissões de menu |
| Webhooks de entrada dos canais | Meta e Telegram | HMAC-SHA256 timing-safe sobre o corpo cru (Meta); secret token por canal (Telegram) |
| Widget `/api/webchat/*` | visitantes dos sites | token de sessão do visitante em header; CORS sem credenciais |
| API pública `/api/v1/*` | CRM e integrações | chave de API com escopos, comparação timing-safe |
| Socket.IO | painel | mesma regra de sessão do HTTP no handshake |
| `/healthz`, `/readyz` | orquestrador e CD | públicos, sem dado sensível |

## 2. Autenticação e sessão

- **SSO com a conta Google da empresa** como única porta em produção desde outubro de 2026: Authorization Code com
  PKCE, estado no Redis por 600 s com uso único, `iss` validado, e-mail verificado e **conta gerenciada do domínio da
  empresa** obrigatórios.
- **Passar no Google não dá acesso**: só entra quem já está cadastrado e ativo; o vínculo é pelo identificador fixo da
  conta Google. Troca de e-mail exige confirmação do admin e cria um novo cadastro, preservando o histórico.
- Login por senha dormente atrás de flag (rollback de uma linha). O corte do login por senha foi feito com zero
  migration e zero indisponibilidade, depois de garantir administradores com conta Google antes da virada.
- **JWT HS256 com algoritmo fixado**; acesso de 15 min e refresh de 7 dias; uma guarda descarta TTLs curtos demais
  vindos de configuração.
- **Revogação por `token_version`**: logout, troca e reset de senha invalidam todas as sessões; toda requisição confere
  conta ativa e troca de senha obrigatória no servidor.
- Senhas com bcrypt; reset e convite por link de uso único (24 h e 72 h); não existe senha temporária.
- Falha transitória no refresh (429, 5xx, rede) **não desloga**.

## 3. Autorização (quatro camadas, todas no servidor)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    req["Requisição"] --> c1["① Sessão: JWT válido, token_version, conta ativa"]
    c1 --> c2["② Papel: agent, supervisor, admin, super_admin"]
    c2 --> c3["③ Permissão de menu por usuário (página)"]
    c3 --> c4["④ Recurso: escopo por fila, grant por conversa, guarda de nível"]
    c4 --> ok["Executa"]

    class req canal
    class c1,c2,c3,c4 seg
    class ok app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

| Camada | Regra |
|---|---|
| Papel | hierarquia `agent < supervisor < admin < super_admin`; papéis customizados |
| Permissões de menu | lista vazia = padrão do papel; a lista pode tirar páginas e também conceder páginas **acima** do papel; 18 páginas delegáveis e 7 não delegáveis (credenciais, chaves de API, Ações de Código, configurações, integrações, webhooks, papéis); exigência de `super_admin` nunca é contornável |
| Verificação | em três pontos: menu, rota do front e API; a checagem de API fica dentro do middleware de autenticação, lendo do banco |
| Escopo por fila | o agente vê só conversas atribuídas a ele, das filas de que é membro, as concedidas, ou as que ficaram só com o bot da sua fila; conversa sem acesso volta com campos zerados **no servidor** |
| Grant por conversa | o agente pede acesso, supervisores são notificados, a aprovação libera **só aquela conversa** |
| Guarda de nível | um admin não reseta nem edita outro admin; promover a `super_admin` não tem tela |
| Segredos | revelar segredo de canal é exclusivo do `super_admin`, auditado e **fail-closed** (se a auditoria falha, o segredo não sai) |

### Grupos de acesso e escopo de dados por time (desenhado)

Plano com decisões de produto fechadas em setembro de 2026 e implementação prevista em fases (ainda não entregue no
retrato de novembro de 2026):

- Um **grupo de acesso** reúne páginas (subconjunto das delegáveis), **escopo** (linhas, filas, bots, agentes de IA) e
  membros. Usuário em vários grupos recebe a **união**, como em políticas IAM.
- Grupo só **acrescenta** páginas; página não delegável nunca entra por grupo; admin e `super_admin` nunca são escopados;
  usuário sem grupo mantém o comportamento atual (o rollout não tem efeito até alguém entrar num grupo).
- Tipo de recurso vazio no escopo significa "vê nenhum" (**negar por padrão**); recurso criado por membro entra nos
  grupos dele.
- O supervisor passa a ver as conversas das linhas do grupo; o agente mantém a regra atual restrita a essas linhas;
  analytics, notificações, tempo real e listas de usuários filtram pelo universo do grupo.
- Escopo lido do banco a cada requisição (nada no JWT), **fail-closed** (503 se não carregar), 403 com motivo; grupo só
  pode ser excluído vazio, porque excluir um grupo com membros **ampliaria** o acesso deles; mudanças auditadas; 12
  invariantes travados por teste; kill-switch por flag.
- Fases: fundação sem efeito → páginas via grupo → escopo por linha → escopo por recurso → contatos → conversas e tempo
  real → analytics e notificações → endurecimento.

## 4. Segredos

| Tipo | Onde | Controles |
|---|---|---|
| Chaves de LLM e de terceiros | **cofre no banco, AES-256-GCM** | respostas mascaradas (últimos 4 caracteres); escolha determinística por escopo; o worker decifra no motor |
| Segredos de infraestrutura | Vault, materializados pelo External Secrets Operator | caminho próprio por ambiente; a propriedade precisa existir antes do merge |
| Credenciais AWS do pod | IRSA | nenhuma chave estática |
| Credenciais AWS do CI | GitHub OIDC | trust só na branch `main` |
| Senhas do banco | SSM Parameter Store | separadas da aplicação |
| Segredos de canal | banco | saem da API só por **lista de permitidos por tipo de canal**; edição preserva o que a tela não vê |

Princípio adotado: **lista de permitidos, que falha fechada**. Segredo de canal e campos de erro no log só saem
pelo que está explicitamente liberado; campo novo fica de fora até ser revisado.

## 5. Proteção de entrada

| Controle | Detalhe |
|---|---|
| Validação | **Zod em todo endpoint**; query builder próprio com identificadores escapados, allowlist de colunas no parser de filtros e SQL cru sempre parametrizado |
| Webhooks | HMAC timing-safe; boot falha se o segredo estiver vazio fora de desenvolvimento; dedup no Redis + chave única no banco |
| CORS | allowlist com credenciais no painel; rotas do widget refletem a origem **sem** credenciais e validam contra os domínios permitidos do canal |
| Headers | Helmet com CSP (`default-src` e `script-src 'self'`, `object-src`, `frame-src` e `frame-ancestors 'none'`); HSTS conferido no smoke |
| Rate limit | baldes no Redis compartilhado (não por processo), **por sessão** (hash do token), não por IP; limites próprios para login (por origem e por e-mail); recuperação de senha por e-mail; SSO; gateway do CRM; webhooks com balde dedicado; endpoints de LLM pagos com teto próprio; `trustProxy` restrito a redes locais |
| Anti-SSRF | bloqueio de hosts internos (inclusive IPv4 mapeado em IPv6), **revalidado a cada redirect**; tool use da IA sem redirect |
| Anti-IDOR | chave de mídia precisa conter o ID da conversa; rotas de mídia fail-closed; allowlist de MIME no upload (sem HTML nem SVG) |
| IA | contrato de saída anexado a cada turno contra injeção de prompt; escritas simuladas no teste de agente; o agente construtor só **propõe**, humano aprova e o servidor revalida |
| Código do usuário | Ações de Código em sandbox QuickJS/WASM sem rede, filesystem nem variáveis de ambiente, com timeout, teto de memória e de saída |
| Logs | serializador por **lista do que pode sair** para erros HTTP (cabeçalhos de autorização nunca chegam à linha de log); `redact` de caminhos sensíveis; URLs com segmentos de segredo mascarados; stack trace só no log |

## 6. Privacidade e LGPD

- **Consentimento granular** no fluxo do bot (termos, privacidade, marketing), registrado **append-only**; quem já aceitou
  não é perguntado de novo, e atalhos de entrada ficam segurados até o aceite.
- **Recusa de marketing** vira opt-out que suprime campanha, gateway e ligação ativa sem interromper o atendimento, e é
  propagada ao CRM. A blacklist tem dois tipos: opt-out (só caminhos proativos) e bloqueio por abuso (também os
  reativos). A separação mantém o atendimento ativo para quem recusou marketing.
- **Guarda de atendimento**: template de marketing é recusado para lead com conversa aberta.
- **Data Warehouse**: um único caminho de ELT para todas as tabelas, inclusive consentimento; o export remove segredos;
  acesso à PII controlado por grant de view, com grants reaplicados sempre que uma view é recriada.
- **Verificação de matrícula**: o token do aluno nunca é persistido; vira um veredito e é descartado.
- **Cookies de atribuição** gravam data, ID da conversa e ID do consultor, nunca e-mail.
- **Download de conversas** e acesso fora do escopo passam por permissão explícita.

## 7. Auditoria

Log de auditoria imutável com o e-mail do autor no momento da ação; revelação de segredo registra ator, IP e
user-agent; mudanças de recebimento de fila (pausa por fila) auditadas; mudanças em grupos de acesso (quando entrarem)
auditadas.

## 8. Ameaças tratadas

Algorithm confusion no JWT · SQL injection, inclusive de segunda ordem · webhook forjado · clickjacking · abuso de
volume (limite de taxa distribuído entre réplicas) · sequestro de sessão e escalonamento entre administradores · IDOR
· SSRF (inclusive por redirect e por endereços IPv6) · upload de conteúdo ativo · vazamento de segredo por log ou por
API · revogação imediata de sessão em tempo real · injeção de prompt · imagem de contêiner com CVEs (vigilância
contínua pelo Amazon Inspector).

## 9. Processo de gestão de risco

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    aud["Auditoria periódica (procedimento 1)"] --> tri["Triagem por impacto real"]
    tri -->|"alta e média"| fix["Correção com teste de regressão"]
    tri -->|"quebra função, exige decisão de produto ou mudança arriscada"| reg["Registro como pendência de decisão humana"]
    reg --> fila["Uma tarefa por arquivo na fila versionada, com critério de aceite"]
    fila --> dec["Decisão de quem responde pelo projeto"]
    dec -->|"corrigir"| fix
    dec -->|"aceitar o risco"| ace["Aceite registrado com justificativa e verificação"]
    fix --> fecha["PR que resolve apaga a tarefa; CI reprova ponteiro solto"]

    class aud,tri obs
    class fix,fecha app
    class reg,fila dados
    class dec canal
    class ace seg
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

- **Auditoria como procedimento repetível.** Um roteiro para um auditor de IA que chega sem contexto: mapa das
  superfícies expostas e 19 domínios de verificação (10 genéricos: autenticação, autorização/IDOR, entrada, segredos,
  exposição, erros, dependências, comunicação, armazenamento, rate limit; 9 específicos: webhooks, SQL injection no query
  builder próprio, sandbox de código, injeção de prompt, cofre, uploads, identidade multi-linha, filas, export e LGPD).
  Cada achado precisa do caminho da entrada controlável pelo atacante até o ponto de impacto, severidade por impacto
  real, marca de "observado ou inferido" e, para severidade alta, o contra-argumento mais forte. A correção não pode
  remover funcionalidade sem confirmação humana e exige teste de regressão. Uma rodada completa usou dezenas de agentes
  em paralelo.
- **Rodadas realizadas**: junho de 2026 (44 achados triados por impacto real e tratados pelo fluxo acima), julho de
  2026 (auditoria adversarial, 9 endurecimentos) e as revisões de segurança do ensaio da migração de conta (outubro de
  2026), que consolidaram as listas de permitidos para segredos de canal e campos de log.
- **Formato de cada pendência**: severidade, onde está, risco, por que não foi corrigida, mitigação atual, decisão a
  tomar com alternativas e implicações. Exposição encontrada em sistema de terceiros é escalada ao time dono, nunca
  usada como atalho.
- **Quem decide**: um grupo fechado de responsáveis pelo projeto. Ação destrutiva ou irreversível em conta, cluster,
  banco ou produção exige aprovação escrita, na hora, por tarefa; aprovação de uma tarefa não vale para a seguinte.
  Leitura é livre.
- **Trava humana em produção que dispara sozinha**: réguas do CRM, Master Bot, campanha, template e bot publicado mudam
  só com aprovação explícita e ensaio em transação desfeita, com o "antes → depois" mostrado.
