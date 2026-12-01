# 15 — Migrações de produção: banco próprio e conta AWS dedicada

> Duas migrações de produção com o sistema atendendo: a saída do banco compartilhado (setembro de 2026) e a mudança
> inteira para uma conta AWS dedicada (outubro de 2026). Sem identificadores de conta ou recurso.

## 1. Banco próprio (setembro de 2026)

**Contexto.** O produto dividia uma instância Aurora com o banco do CRM e de outros sistemas. Em agosto, um job de
outro sistema em tempestade de retentativas manteve a CPU da instância em 81% por 71 horas. A primeira leitura foi "não
migrar agora", com critérios objetivos de reavaliação; a decisão final foi construir, provar e virar.

| Etapa | O que foi feito |
|---|---|
| Destino | RDS PostgreSQL 17 `db.t4g.small` Multi-AZ, parâmetros próprios, conexão só a partir do cluster, `CONNECT` público revogado |
| Prova de cópia | conferência tabela a tabela entre origem e destino |
| Prova de carga | carga sintética de **10× e 50× o pico** medido, com CPU até 15% e zero erros; o gargalo era WAL e fsync do disco, não CPU |
| Virada | **3 min 53 s** de escrita pausada, nada perdido; o watermark do export viajou no restore e o primeiro ciclo depois da virada exportou normalmente |
| Achado do caminho | a aplicação conectava ao banco **sem TLS**; passou a usar TLS 1.3 |

## 2. Conta AWS dedicada (outubro de 2026)

### Mandato e regras

A produção rodava numa conta compartilhada de engenharia de dados, num cluster e em nós divididos com outros projetos.
O mandato foi construir tudo em paralelo na conta nova, testar 100% sobre cópia, virar sem período inacessível de
leitura, observar com o antigo intacto e desligar em plano separado.

Regras inegociáveis:

1. **Nada muda no sistema atual até a virada** (rede, segredo, DNS, GitOps).
2. **Nunca duas fontes de escrita**, inclusive para cliente com DNS em cache.
3. O ambiente novo **não produz efeito externo** antes da virada (nenhuma mensagem, nenhum evento ao CRM).
4. Nada destrutivo sem aprovação escrita no dia.

O plano incorporou de forma explícita as lições de migrações anteriores na empresa: segredos provisionados no cofre
antes do primeiro sync, exclusão em cascata protegida na configuração do GitOps e build da SPA conferido por ambiente.

### Etapas

| Etapa | Conteúdo | Planejado |
|---|---|---|
| E0 Inventário | inventário normalizado das duas contas (IDs, endpoints e datas viram marcadores; segredos nunca lidos); diff estrutural em que toda diferença precisa de motivo escrito (40 aceitas); varredura do banco em transação somente leitura atrás de toda saída HTTP gravada | 2 d |
| E1 Fundação | rede, parameter groups, Redis, ECR, buckets, roles IRSA e OIDC (trust só na `main`), certificado, CloudFront sem alias, zona DNS filha com TTL curto, SNS | 2 d |
| E2 Ensaio | Applications com nomes próprios no cluster novo; **modo manutenção** no código, ativo só por flag | 3 d |
| E3 Cópia de teste | snapshot entre contas com chave temporária, recifrado e restaurado; **saneamento da cópia** (tokens e URLs de integração neutralizados, conferidos por contagem) | 1 d |
| E4 Teste 100% | cerca de 15 provas de isolamento ("nenhum efeito externo") e roteiro manual completo: login, inbox, bots com LLM real, campanhas, uploads, tempo real; latência e falha induzida | 3 d |
| E5 Ensaio da virada | janela de dados ida e volta, duas rodadas cronometradas; DNS e alias da SPA medidos | 2 d |
| E6 Go/no-go | preflight somente leitura, checklist assinado, congelamento de merges desde a véspera | 1 d |
| E7 Virada | janela única | 0,5 d |
| E8 Observação | 14 dias com o antigo parado em somente leitura; só migrations aditivas | 14 d |

O plano passou por nove revisões, uma delas depois de uma auditoria de 80 itens. O ensaio funcionou também como
revisão de prontidão do produto, e tudo entrou antes da virada: probes, PDB e espalhamento das duas réplicas por nó;
segredos de canal e campos de log por lista de permitidos; leitor único de relógio para o horário das filas. O
saneamento da cópia ganhou conferência por contagem de cada token e URL de integração neutralizados.

### Ferramentas

A janela virou um script com um subcomando por passo:

- alvo sempre explícito; **simulação por padrão**; produção exige duas flags, e confirmação vinda de variável de
  ambiente é ignorada;
- arquivo de estado com cronômetro em milissegundos, usado também para reverter o DNS;
- segredos só pela entrada padrão de pods efêmeros;
- scripts testados para inventário e diff entre contas, conferência do cofre, DNS (liberação de posse e delegação atômica
  para a zona filha), cópia de imagens e certificado, e repasse de jobs do Redis.

### Ensaio (E5)

| Medida | Rodada 1 | Rodada 2 |
|---|---|---|
| Escrita pausada | 4 min 45 s | 5 min 35 s |
| Volta depois da liberação | 3 min 30 s | 3 min 45 s |

A cópia em si é rápida (dump de 5 a 6 s, restore de 9 a 11 s, cerca de 50 MB em 48 tabelas e alguns milhares de chaves
no Redis); o DNS levou de menos de 1 a 2 minutos e a troca do alias da SPA cerca de 5 s.

### Virada (E7)

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Operação
        participant Op as Operador (script, passo a passo)
    end
    box rgb(254,226,226) Conta antiga
        participant Old as Ambiente antigo
    end
    box rgb(226,232,240) Transição
        participant T as Bucket de trânsito
    end
    box rgb(220,252,231) Conta dedicada
        participant New as Ambiente novo
        participant DNS as DNS e CloudFront
    end

    Op->>Old: pausa as 11 filas (webhooks seguem respondendo e enfileirando)
    Op->>Old: banco em somente leitura, sessões derrubadas
    Op->>T: dump do banco por URL pré-assinada
    Op->>T: dump do Redis e sync final da mídia
    Op->>New: restore, análise e sonda origem x destino (tabelas, sequências, migrations)
    Op->>New: ajuste das integrações e restore do Redis com filas pausadas
    Op->>New: primeiro sync do GitOps (segredos, migrations, pods)
    Op->>New: libera a escrita (retoma filas)
    Op->>DNS: delega o DNS da API e move o alias da SPA
    Op->>Old: repasse dos jobs que chegaram depois da cópia
    Op->>New: smoke de borda e roteiro curto
```

| Passo | Duração |
|---|---|
| Pausar as filas no antigo | 8 s |
| Banco antigo em somente leitura | 9 s |
| Dump (cerca de 50 MB) | 19 s |
| Dump do Redis (cerca de 6.500 chaves) | 13 s |
| Cópia final da mídia | 26 s |
| Restore, análise e sondas sem diferença | 68 s |
| Ajuste das integrações | 17 s |
| Restore do Redis | 18 s |
| Subida do ambiente definitivo | ajustada na janela para três tempos (ver abaixo) |
| DNS da API e alias da SPA | 78 s e 30 s |
| Smoke | 6 OK, 0 falhas |

- **Escrita pausada: 7 min 43 s**, já incluído o ajuste da subida. A leitura seguiu disponível por desenho (o antigo
  respondia em somente leitura até o DNS virar).
- Ajuste da subida: o autoscaler e o objeto do KEDA ficam "degradados" enquanto o Deployment não está pronto, o que
  interrompe o sync. A subida passou a ser feita em três tempos (Deployment, depois HPA e KEDA), e a mudança entrou na
  ferramenta com teste vermelho antes, junto com a contagem de mídia lida do log em vez da barra de progresso.
- Cada passo foi executado com assistente de IA e **aprovado por escrito** pelo Bruno, com o arquivo de estado como
  registro.

### Depois da virada

| Quando | O quê |
|---|---|
| T0 + 15 min | GitOps definitivo com sync automático |
| T0 + 26 min | primeiro deploy pela conta nova, verde; fim do congelamento de merges |
| mesma noite | integração de storage do Data Warehouse repontada, com zero arquivos recarregados em duplicidade |
| dias seguintes | observabilidade da conta nova (alarmes de banco, Redis, pods, 5xx e certificado), varredura de imagem, backup diário de 35 dias; ambiente de ensaio removido com snapshots finais guardados |
| novembro de 2026 | NodePool dedicado ao produto |

### Volta

- **Antes da liberação da escrita**: retomar as filas antigas, reverter o somente leitura e parar o novo. Nada se perde.
- **Depois da liberação**: janela inversa, ensaiada e medida em 3 min 30 s a 3 min 45 s: modo manutenção no novo (503
  em pt-BR na escrita, leitura e tempo real seguem), dump reverso, Redis restaurado sobre o antigo esvaziado, DNS
  revertido pelo arquivo de estado, alias da SPA de volta.
- O ambiente antigo ficou de pé e intocado durante a observação, com os values de deploy da volta travados por teste de
  CI.

### Custo

Os dois ambientes rodaram em paralelo só durante a observação, com o custo de cada um medido por tags de aplicação. O
desligamento da conta antiga é um plano separado, ainda não executado no retrato de novembro de 2026.
