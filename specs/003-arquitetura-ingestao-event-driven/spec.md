# Spec 003 — Arquitetura de Ingestão Event-Driven

**Status:** Arquitetura de referência (jul/2026) | **PRDs:** A16 · A17 · A18 | **Fonte:** Plataforma de
Dados Farmarcas · Captador \| Prisma · Ingestão · Orquestrador → Eng. Dados

> **Atualização Elven (14/07/2026):** decisão de arquitetura tomada na reunião Farmarcas/Elven — o
> **produtor do evento S3 deixa de ser o Orquestrador e passa a ser o Captador**, que grava o objeto raw
> diretamente no bucket via **URL pré-assinada** (emitida e rotacionada pelo Orquestrador: renovação a
> cada 1h, expiração em 3h). Isso **contradiz** a descrição original abaixo ("Produtor · S3 — Orquestrador
> grava o objeto raw") — mantida no texto por rastreabilidade, mas superada pela decisão desta seção. Ver
> tabela de deltas e decisões abertas em [§10 — Atualização Elven](#atualização-elven-14072026) e a
> [ata completa](../../assets/atas/2026-07-14-farmarcas-elven.md).

## Resumo

Ingestão event-driven serverless: o `PUT` no S3 é o gatilho. Topologia **S3 Event → EventBridge → SQS →
ETL**, com DLQ por fila. A mensageria escala transparente até 1700 lojas; o esforço de escala está na
escrita (small-files), tratado de forma faseada. Custo ~US$60–90/mês, sem piso fixo. Idempotência por
`instruction_id` absorve a entrega at-least-once.

A gravação de um objeto no S3 raw é o próprio gatilho do pipeline. Sem broker, sem produtor de
mensagens ativo — o evento nasce do `PUT` e é roteado por serviços gerenciados até os consumidores da
Engenharia de Dados.

## 1. Visão arquitetural

### Princípios

| Princípio | Implicação de projeto |
|---|---|
| S3 raw = fonte de verdade | Evento carrega um **ponteiro** (URI), nunca o payload. Replay sempre a partir do S3. |
| Claim Check Pattern | Mensageria = "livro de protocolo" (só URI + metadados); S3 = "cofre" (o dado). |
| Desacoplamento total | Orquestrador não conhece consumidores; consumidores escalam sozinhos. |
| Idempotência end-to-end | Chave `instruction_id` em toda a cadeia; entrega at-least-once é tratada, não evitada. |
| Serverless-first | Zero infraestrutura always-on; custo proporcional ao uso; escala transparente. |
| Imutabilidade enforced (WORM) | Camada raw nunca reescrita — garantida por **S3 Object Lock**, não só por convenção. |

### Componentes e responsabilidades

- **Produtor · S3** — ~~Orquestrador grava o objeto raw~~ **Captador grava o objeto raw diretamente**
  (Hive-partitioned), via URL pré-assinada emitida pelo Orquestrador *(Atualização Elven 14/07/2026 — ver
  nota no topo do documento)*.
- **Gatilho · S3 Event** — emite evento no `ObjectCreated`.
- **Roteador · EventBridge** — filtra e distribui (fan-out). Substitui os *topics* do Kafka.
- **Buffer · SQS + DLQ** — fila durável por consumidor, com retry. DLQ = A16.
- **Consumidor · ETL** — baixa o objeto, processa, deleta a mensagem.
- **Observabilidade · CloudWatch** — métricas, alarmes, reconciliação (+ X-Ray).

### Claim Check Pattern — por que o evento é só um ponteiro

Trafegar só a URI do S3 não é estética — é imposição técnica. Um resultado pode ter centenas de MB, e
**SQS/SNS têm teto de 256 KB por mensagem**: um payload desse tamanho não cabe na fila.

- **Livro de protocolo:** mensageria — URI + metadados.
- **Cofre:** S3 — o dado completo.

Latência mínima no roteamento, resiliência máxima e nenhum limite de tamanho de payload.

### Imutabilidade enforced — S3 Object Lock (WORM)

Como a raw é a fonte de verdade para auditoria/replay, a imutabilidade é garantida por **S3 Object Lock
(Write Once, Read Many)** — não só por disciplina de escrita: integridade (sem deleção, mesmo admin),
retenção legal (ex.: 5 anos), consistência (fonte única da verdade).

## 2. Fluxo end-to-end

`Captador --PUT (URL pré-assinada)--> S3 raw --ObjectCreated--> EventBridge --rule→target--> SQS --poll--> Consumidor (ETL)`

> *(Atualização Elven 14/07/2026: o diagrama original tinha o Orquestrador como produtor do PUT. O
> Orquestrador segue no fluxo, mas fora do caminho de escrita — emite/rotaciona a URL pré-assinada pelo
> WebSocket e recebe de volta apenas a confirmação/metadados do upload, não o dado.)*

- DLQ (A16) em falha ≥ N.
- Consumidor faz `GetObject` no S3 raw · replay a partir do S3.

### Sequência

1. **Captador** grava o objeto raw `raw/[contexto]=.../[instruction_id].json` diretamente no S3, via URL
   pré-assinada emitida pelo Orquestrador — dado já convertido para **Parquet** e com **checksum** nos
   metadados do objeto (idempotente — A17). *(Atualização Elven 14/07/2026 — antes o Orquestrador
   remontava/validava a resposta e gravava; ver nota no topo do documento.)*
1a. Captador confirma ao Orquestrador, via WebSocket, o sucesso/erro do upload (metadados apenas —
    `instruction_id`, checksum, status).
2. O S3 emite `s3:ObjectCreated:*` para o EventBridge.
3. Uma regra do EventBridge filtra (prefixo `raw/`, sufixo `.json`) e entrega ao(s) target(s).
4. O evento cai na fila SQS do consumidor. Cada consumidor lógico tem sua própria fila.
5. O consumidor lê, extrai a URI, faz `GetObject`, processa e **deleta a mensagem**.
6. Falha transitória → mensagem volta à fila após o *visibility timeout* (retry automático).
7. Falha persistente (`> maxReceiveCount`) → **DLQ (A16)** + alarme.

> O produtor não publica mensagem. O `PUT` no S3 é o único ato de escrita; a notificação é automática.
> Remove do Captador a lógica de publicação, retry de publish e idempotência de envio *(Atualização Elven
> 14/07/2026 — antes esta frase se referia ao Orquestrador, que era quem fazia o PUT)*.

## 3. PUT S3 event trigger

Notificação no bucket raw para `s3:ObjectCreated:*`, com destino no EventBridge
(`PutBucketNotificationConfiguration` → `EventBridgeConfiguration`).

Padrão do evento (filtro): prefixo `raw/`, sufixo `.json`.

> **Pendência (Atualização Elven 14/07/2026):** a ata decide a conversão do dado para **Parquet** no
> Captador antes do envio, mas não define a extensão/sufixo final do objeto nem o ajuste do filtro
> EventBridge (hoje `sufixo .json`) e do SerDe da tabela externa (hoje `JsonSerDe`, seção 6). Tratar como
> **decisão em aberto**, não resolvida por este documento — precisa ser fechada com a Eng. de Dados antes
> da implementação (ver [Decisões a confirmar](#decisões-a-confirmar)).

### Por que EventBridge (e não S3→SQS/SNS direto)

- Filtragem rica por event pattern — evita loops de compactação.
- Multi-target nativo: vários consumidores sem SNS.
- Roteamento cross-account declarativo (Orquestrador ↔ Eng. Dados).
- Archive & Replay do barramento.

### Garantias de entrega

- Notificações do S3 são **at-least-once**; podem atrasar ou duplicar.
- Projeto: **consumidores idempotentes** por `instruction_id`.
- O PUT idempotente do A17 garante que reentregas apontem ao mesmo dado.

## 4. SQS / SNS / EventBridge — topologia

| Serviço | Papel | Observação |
|---|---|---|
| EventBridge | Roteador (o "tópico") | Filtra e distribui; substitui os *topics* do Kafka. |
| SQS | Fila por consumidor (o "consumer group") | Retry, visibility timeout, DLQ. |
| SNS | Fan-out opcional | Só se precisar de push HTTP/e-mail/SMS. EventBridge multi-target já cobre a maioria. |

**Fan-out sem SNS** — cada consumidor = uma fila via target adicional (isolamento de falha e retenção
independentes, equivalente a *consumer groups*, sem SNS):

```
EventBridge rule
  ├→ SQS: etl-financeiro   → ETL
  ├→ SQS: auditoria        → reconciliação
  └→ SQS: real-time (fut.) → agregação
```

**Configuração de fila:** tipo Standard · VisibilityTimeout ≥ 6× proc. médio · maxReceiveCount 5 → DLQ ·
MessageRetention 4–14 dias · 1 DLQ por fila.

**Ordenação:** se um consumidor exigir ordem por loja, usar **SQS FIFO** com `MessageGroupId = store_id`.
Não é necessário hoje.

## 5. Contrato do evento

Evento nativo (EventBridge/S3):

```json
{
  "source": "aws.s3",
  "detail-type": "Object Created",
  "time": "2026-07-07T13:45:02Z",
  "detail": {
    "bucket": { "name": "farm-dados-raw" },
    "object": {
      "key": "raw/contexto=estoque/loja=.../ano=2026/mes=07/dia=07/hora=.../abc-123.json",
      "size": 51234,
      "etag": "9a0364b9e99bb480..."
    }
  }
}
```

Contrato lógico (derivado da `key`):

| Campo | Origem |
|---|---|
| `s3_uri` | `s3://{bucket}/{key}` |
| `contexto` | partição `contexto=` (domínio) |
| `store_id` / `cnpj` | partição `loja=` |
| `agent_id` | partição `agente=` |
| `instruction_id` | nome do arquivo |
| `coletado_em` | ano/mes/dia/hora |
| `versao_payload` | metadado (A17) |
| `checksum` | metadado do objeto S3, gerado pelo Captador no upload *(Atualização Elven 14/07/2026 — garante integridade do arquivo enviado direto ao S3)* |

> **Idempotência:** o consumidor deduplica por `instruction_id` antes de processar (tabela de controle /
> *conditional write*), tornando reentregas at-least-once seguras.
>
> **Claim Check:** o envelope tem poucos KB (URI + metadados), muito abaixo do teto de 256 KB do
> SQS/SNS. O dado — de qualquer tamanho — permanece no S3 e nunca transita pela fila.

## 6. Notação de partição & consulta

A `key` do objeto segue a convenção **Hive-style partitioning** (`chave=valor`). Cada segmento vira uma
coluna de partição no catálogo (AWS Glue); o motor de consulta (Athena/Trino/Spark) usa isso para ler
apenas os prefixos relevantes (*partition pruning*).

```
s3://farm-dados-raw/
  raw/                              # camada (fonte de verdade / WORM)
    contexto=estoque/                # partição → domínio (estoque · preco · despesas ...)
      loja=00012345000199/           # partição → store_id (CNPJ)
        agente=3d12f8a0/              # partição → agent_id (coletor)
          ano=2026/mes=07/dia=07/hora=13/  # partições temporais
            abc-123.json                   # objeto → {instruction_id}.json (1 resposta)
```

Cada nível `chave=valor` é reconhecido nativamente pelo Glue Crawler / `MSCK REPAIR TABLE` e registrado
como partição — sem mapeamento manual. A ordem importa: `contexto` vem primeiro por ser o filtro mais
grosso e frequente, maximizando o *pruning* antes de descer para loja, agente e tempo.

| Segmento da key | Coluna | Papel na consulta/operação |
|---|---|---|
| `contexto=` | domínio | Separar por bounded context (`estoque`, `preco`, `despesas`...) — consulta e governança por domínio. |
| `loja=` | store_id (CNPJ) | Isolar/replay por loja — troubleshooting, LGPD, exclusão seletiva. |
| `agente=` | agent_id | Auditar um coletor específico; reprocesso por agente. |
| `ano/mes/dia/hora` | coletado_em | Janelas temporais, cargas incrementais, S3 Lifecycle. |
| `{instruction_id}.json` | instruction_id | Endereça 1 resposta — chave de idempotência e `GetObject` direto. |

### Tabela externa (Athena/Glue)

```sql
CREATE EXTERNAL TABLE farm_raw.respostas (
  instruction_id  string,
  payload         string,
  versao_payload  int
)
PARTITIONED BY (
  contexto string,
  loja     string, agente string,
  ano      string, mes    string,
  dia      string, hora   string
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://farm-dados-raw/raw/';
```

### Partition projection (recomendado)

Com milhões de partições, evita o custo de crawler/MSCK. `contexto` vira `enum` (conjunto fixo de
domínios); temporais viram `integer` por range; `loja`/`agente` (alta cardinalidade) usam `injected` —
precisam vir no `WHERE`.

**Regra de ouro:** sem filtro de partição, o Athena faz *full scan* de milhões de arquivos — lento e
caro (cobra por TB lido). Sempre filtre no mínimo por `loja` + data.

## 7. Escala

A mensageria escala transparente de 20 → 1700 lojas. O evento é um ponteiro — throughput de notificação
baixo por natureza.

| Cenário (1700 lojas) | Estimativa | Eventos/s | Situação |
|---|---|---|---|
| Query a cada 5 min | 1700 × 8 × 12/h ≈ 163k/h | ~45/s | Ruído p/ SQS |
| Query horária | 1700 × 8 × 1/h ≈ 13,6k/h | ~4/s | Trivial |

Limites de referência: SQS ~ilimitado (sem provisionar) · EventBridge 10k eventos/s (soft, elevável) ·
S3 3,5k PUT / 5,5k GET por prefixo/s (Hive espalha prefixos) · Consumidores com auto-scaling por
profundidade da fila.

### O vetor real de escala — small-files

O A17 grava um objeto pequeno por `instruction_id`. A 1700 lojas → milhões de arquivos ínfimos/dia,
degradando Athena/Glue/Spark. Estratégia faseada:

| Fase | Escrita | Ação |
|---|---|---|
| Fase 1 · 20 lojas | A17 como está | Small-files não impacta; mantém idempotência por chave. |
| Escala · →1700 | **Compactação (Glue)** landing → raw Parquet | Consolida sem quebrar o modelo do A17. Firehose é alternativa se a dedup migrar ao ETL. |

A consolidação em Apache Parquet (colunar, comprimido) reduz muito o volume armazenado e acelera as
consultas Athena/Glue — atacando de uma vez o custo de storage e o small-files.

> **Atualização Q3:** o escopo saltou de 20 para **1.000 lojas** (com domínios adicionais de pricing e
> estoque, aumentando ainda mais o volume de objetos/dia). Isso significa que o projeto **não passa pela
> "Fase 1 · 20 lojas" sem impacto** — entra direto no regime descrito como "Escala · →1700", em que a
> compactação (Glue) landing → raw Parquet deixa de ser um item de backlog futuro e passa a ser
> **necessária já para a entrega de 11/09/2026**. Ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#atualizações-q3).

## 8. Monitoramento

| Camada | Métrica | Alarme/uso |
|---|---|---|
| SQS | `ApproximateAgeOfOldestMessage` | Lag/SLA — alarme > 5 min. |
| SQS | `ApproximateNumberOfMessagesVisible` | Backlog; auto-scaling. |
| DLQ (A16) | `Messages > 0` | Alarme → falha persistente. |
| EventBridge | `FailedInvocations`, `Throttles`, `MatchedEvents` | Entrega/roteamento. |
| S3 | `4xx/5xxErrors`, `PutRequests` | Saúde da escrita. |
| Consumidor | duração, erro, dedup hits (EMF) | Saúde do ETL. |

**Reconciliação (defesa em profundidade):** como o A17 registra a referência do objeto em
`instruction_responses`, um job periódico compara objetos gravados × mensagens processadas e detecta
*silent drops* — garantia que um broker não daria de graça. Entrega: dashboard CloudWatch + alarmes →
SNS/Slack. Opcional: X-Ray correlacionando por `instruction_id` fim a fim.

## 9. Custo

Custo proporcional ao uso, sem piso fixo. Ordem de grandeza (us-east-1, ~50M eventos/mês na escala
plena — validar no sizing final):

| Item | Base de cálculo | Custo/mês |
|---|---|---|
| SQS | 50M × ~3 req × US$0,40/M | ~US$ 60 |
| EventBridge | eventos nativos AWS no default bus | ~US$ 0 |
| SNS (opcional) | 50M × US$0,50/M | ~US$ 25 |
| CloudWatch | alarmes + métricas custom | ~US$ 2–5 |
| **Subtotal mensageria** | | **~US$ 60–90** |

S3 PUT (~US$5/M), GET (~US$0,40/M) e storage (~US$0,023/GB) pertencem ao A17/lake e existem
independente da mensageria.

**Piso fixo evitado** — comparativo: MSK (Kafka) ~US$300–700+ (always-on, mesmo ocioso) · Amazon MQ
(RabbitMQ) ~US$140+ (dobra com HA) · S3 Event → EventBridge → SQS ~US$60–90 (sem piso ocioso).

> Os valores são ordem de grandeza para dimensionar a decisão. O **parecer de custo preciso será
> verificado junto à Elven** (infra), que fará o sizing final.

### Storage — S3 Lifecycle (custo da raw a longo prazo)

A raw é imutável e sempre crescente — a 1700 lojas, o storage é a maior alavanca de custo do lake. Uma
política de S3 Lifecycle move o dado por classes conforme envelhece, sem perder a retenção de auditoria:

| Classe | Janela | Uso |
|---|---|---|
| S3 Standard | 0–30 dias | Dado "quente" — troubleshooting e reprocesso recente. |
| Standard-IA | 31–90 dias | Acesso infrequente, storage mais barato. |
| Glacier Flexible | 91–365 dias | Arquivo ativo para auditorias periódicas. |
| Deep Archive | +365 dias | Custo mínimo para retenção legal de longo prazo. |

Combina com o Object Lock: o dado migra de classe para baixar custo, mas segue protegido contra
alteração/deleção durante a retenção.

## 10. Impacto no planejamento

### PRDs

- **A17** — Gravação S3 raw. ~~Mantido na Fase 1.~~ **Atualizado (Q3): a compactação/Firehose deixa de
  ser item de backlog da fase de escala — entra no escopo de entrega de 11/09/2026**, dado o salto direto
  para 1.000 lojas (ver nota de escala na seção 7).
- **A18** — Publicação/notificação. **Reescopo:** (a) habilitar EventBridge no bucket; (b) regra + target
  SQS; (c) contrato lógico do evento. Remove produtor/retry/idempotência de envio. Tecnologia fechada:
  **S3 Event + EventBridge + SQS**.
- **A16** — Dead Letter Queue. Mantido; DLQ nativa por fila SQS + alarme de profundidade.

### Novas tarefas de infra (Elven)

- [ ] Bucket raw + habilitar `EventBridgeConfiguration`.
- [ ] S3 Object Lock (WORM) + versionamento no bucket raw (retenção de auditoria).
- [ ] Política de S3 Lifecycle (Standard → IA → Glacier → Deep Archive).
- [ ] Regra EventBridge (event pattern prefixo/sufixo) + target SQS.
- [ ] Fila SQS + DLQ + redrive (`maxReceiveCount = 5`).
- [ ] IAM: EventBridge→SQS (`SendMessage`); consumidor→S3 (`GetObject`); política cross-account de
      leitura p/ Eng. Dados.
- [ ] Dashboard CloudWatch + alarmes (lag, DLQ, EventBridge failures).
- [ ] *(Atualização Elven 14/07/2026)* Geração e rotação de URLs pré-assinadas de upload pelo Orquestrador
      (renovação a cada 1h, expiração em 3h).
- [ ] *(Atualização Elven 14/07/2026)* Política IAM restrita para o Captador — permissão de upload apenas
      ao(s) path(s)/bucket(s) do próprio agente; credenciais embutidas no binário (Go), rotação a cada 90
      dias via atualização de versão.
- [ ] *(Atualização Elven 14/07/2026)* Rate limit AWS validado: 3.500 PUTs/s suporta o volume esperado de
      queries simultâneas (checado em reunião, sem sizing final).

### Decisões a confirmar

| Tipo | Decisão |
|---|---|
| **Bloqueante** | Dado bruto precisa morar na conta AWS da Eng. Dados (→ replicação + S3 Event no destino) ou basta leitura cross-account (→ bucket único)? *(Atualização Elven 14/07/2026: a ata confirma **um único bucket S3 para todas as farmácias**, organizado por diretórios/partições — mas **não esclarece** se esse bucket vive na conta da Eng. Dados ou é lido cross-account. Segue bloqueante, não resolvido por esta ata.)* |
| **Contrato** | Schema do evento e granularidade (um evento por objeto vs. micro-batch) com a Eng. Dados. |
| **Escala** | Compactação (Glue) — preferido — vs. Firehose, na fase de escala. |
| **Formato do dado** *(Atualização Elven 14/07/2026)* | Migração de JSON para Parquet decidida na ata, mas sem definição de sufixo/filtro EventBridge, SerDe da tabela externa (seção 6) e granularidade do checksum — em aberto. |
| **Segurança de credenciais** *(Atualização Elven 14/07/2026)* | Uso de *service account* vs. alternativa para a rotação de credenciais AWS do Captador — avaliação pendente (Janderson Silva, Elven). |
| **Zero Trust / captura de URL** *(Atualização Elven 14/07/2026)* | Risco levantado (Janderson Silva) de captura da URL pré-assinada em servidor de loja comprometido; mitigação provisória (payload criptografado) discutida, sem decisão final registrada. |

### Atualização Elven (14/07/2026)

> **Atualização Elven:** reunião Farmarcas/Elven redefiniu quem grava o objeto raw no S3. Fonte: ata em
> [assets/atas/2026-07-14-farmarcas-elven.md](../../assets/atas/2026-07-14-farmarcas-elven.md).

| Item | Antes (arquitetura de referência, jul/2026) | Depois (decisão Elven 14/07/2026) |
|---|---|---|
| Produtor do objeto S3 raw | Orquestrador | **Captador**, via URL pré-assinada emitida pelo Orquestrador |
| Papel do Orquestrador na escrita | Grava o objeto raw | Emite/rotaciona URLs pré-assinadas (renovação 1h, expiração 3h); recebe só metadados de confirmação via WebSocket |
| Canal WebSocket | Instrução + resultado completo da coleta | Mantido só para controle (status, comandos, metadados) — dado pesado não trafega mais por ele |
| Formato do dado | JSON | **Parquet** (conversão no Captador antes do envio — sufixo/SerDe da tabela ainda em aberto, ver Decisões a confirmar) |
| Integridade do upload | Não especificado | **Checksum** do arquivo nos metadados do objeto S3 |
| Credenciais AWS no Captador | Fora de escopo (Captador não acessava AWS) | Embutidas no binário compilado, permissão restrita a upload; rotação a cada 90 dias via atualização de versão |
| Bucket S3 | Não detalhado neste nível | Bucket único para todas as farmácias, organizado por diretórios/partições (Captador concatena o path) — **não resolve** a decisão bloqueante de conta AWS (Eng. Dados vs. cross-account) |

Esta mudança **contradiz** a descrição de "Produtor · S3 — Orquestrador" que era a arquitetura de
referência deste documento — registrada aqui como decisão explícita da reunião de 14/07/2026, não como
correção silenciosa do texto original. Ver também os ajustes de escopo em
[001-captador](../001-captador/spec.md) e [002-orquestrador](../002-orquestrador/spec.md).

## Riscos relevantes

| Risco | Prob. | Impacto | Nível | Estratégia | Responsável | Ação de contorno |
|---|---|---|---|---|---|---|
| Dados - Contratação de Recurso (Cognitivo) | 4 | 4 | 16 | Aceitar | Dados | Realocar recurso de outra demanda (ação até 16/07/2026) |
| Dados - Remoção de colunas na estrutura de dados ERP | 3 | 5 | 15 | Aceitar | Dados | Ajustar Ingestões e Modelagens de Dados (DBT) |
| Dados - Adição de colunas na estrutura de dados ERP | 5 | 3 | 15 | Aceitar | Dados | Ajustar Ingestões e Modelagens de Dados (DBT) |

## Dependências

- [001-captador](../001-captador/spec.md) — produtor do evento (grava o objeto raw diretamente via URL
  pré-assinada) *(Atualização Elven 14/07/2026)*.
- [002-orquestrador](../002-orquestrador/spec.md) — emite/rotaciona as URLs pré-assinadas de upload e
  recebe a confirmação/metadados via WebSocket *(Atualização Elven 14/07/2026 — deixou de ser o produtor
  direto do objeto S3)*.
- [004-pipeline-dados](../004-pipeline-dados/spec.md) — consumidor ETL do evento.
