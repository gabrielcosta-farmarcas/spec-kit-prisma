# Spec 002 — Orquestrador

**Status:** Em desenvolvimento | **Épicos:** Orquestrador, Elven | **Entrega Q3:** 11/09/2026

> **Atualização Q3:** volume-alvo ampliado de 20 lojas piloto para **1.000 lojas Alpha7**. Ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#atualizações-q3).

> **Atualização Elven (14/07/2026):** o Orquestrador **deixa de gravar o objeto raw no S3** — passa a
> **emitir e rotacionar URLs pré-assinadas** de upload (renovação a cada 1h, expiração em 3h) e a receber
> apenas metadados de confirmação via WebSocket. Quem grava o objeto no S3 é o
> [Captador](../001-captador/spec.md). Isso **contradiz** a descrição anterior deste spec e de
> [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md) (Orquestrador
> como produtor único do evento) — registrado como decisão explícita, não resolvido silenciosamente. Ver
> [detalhamento e tabela de deltas](../003-arquitetura-ingestao-event-driven/spec.md#atualização-elven-14072026)
> e a [ata completa](../../assets/atas/2026-07-14-farmarcas-elven.md).

## Contexto

O Orquestrador é o **cérebro do projeto**: a aplicação em nuvem (AWS) que tem **autonomia sobre o
Captador** e realiza todo o gerenciamento da captura de dados. Gerencia a comunicação com os Captadores
instalados nas lojas, controla as autorizações necessárias para leitura, decide quando e o quê cada
Captador executa, e encaminha os dados coletados para processamento pela Engenharia de Dados. A
infraestrutura subjacente (AWS) é entregue pela Elven, parceiro de infraestrutura do projeto.

## Objetivo

Ter autonomia total sobre os Captadores em 1.000 lojas Alpha7 — autenticando, comandando e gerenciando
agentes/queries/lojas/GEs — e disparar o pipeline de ingestão de forma idempotente (ver
[003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md)) por meio de
URLs pré-assinadas de upload ao S3, gravadas diretamente pelo Captador *(Atualização Elven 14/07/2026 —
antes o próprio Orquestrador gravava o resultado no S3 raw; ver nota no topo do documento)*. O Captador
executa apenas o que o Orquestrador decide; toda a inteligência de coordenação vive aqui.

## Escopo

### Dentro do escopo

- Modelagem de banco de dados do Orquestrador.
- CRUD de agentes, queries, lojas e GEs (grupos econômicos).
- Validador de blocklist SQL (segurança das queries executadas no ERP).
- Autenticação e criptografia do canal WebSocket com os Captadores.
- Engine de consulta por query (dispara coletas no horário configurado).
- Push de comando de execução via WebSocket para o agente conectado.
- Endpoint de health check e endpoint de atualização (suporte ao OTA do Captador).
- Autenticação da aplicação Orquestrador.
- Balanceamento de carga no envio de queries; rate limiting e quotas por franquia.
- ~~Gravação S3 raw~~ **Emissão e rotação de URLs pré-assinadas de upload ao S3** (renovação a cada 1h,
  expiração em 3h) *(Atualização Elven 14/07/2026 — antes o Orquestrador gravava o objeto raw
  diretamente; agora só emite a URL, o Captador grava — ver spec 003)*.
- Recebimento de metadados/confirmação de upload via WebSocket (`instruction_id`, checksum, status) para
  controle de estado e último registro processado *(Atualização Elven 14/07/2026)*.
- Dead Letter Queue (DLQ) para mensagens com falha.
- Gerenciamento de pods vs. captura.
- Integração com lojas Radar (identificação/roteamento de lojas).

### Fora do escopo

- Publicação ativa de mensagem em fila (o PUT no S3 é o único ato de escrita — ver spec 003).
- **Gravação direta do objeto raw no S3** — responsabilidade passa a ser do
  [Captador](../001-captador/spec.md) *(Atualização Elven 14/07/2026)*.
- Armazenamento de credenciais de acesso ao ERP nas lojas.
- Processamento, transformação pesada ou modelagem de dados (responsabilidade do
  [pipeline de dados](../004-pipeline-dados/spec.md)).
- Interface de monitoramento e comando — coberta pelo
  [006-painel-de-controle](../006-painel-de-controle/spec.md), entrega de Q4.

## Requisitos funcionais (tarefas dos épicos Orquestrador / Elven)

| Tarefa | Complexidade | Esforço | Épico |
|---|---|---|---|
| Modelagem de DB | 3 | 2 | Orquestrador |
| CRUD de agentes | 1 | 2 | Orquestrador |
| CRUD de queries | 1 | 2 | Orquestrador |
| CRUD de lojas | 1 | 2 | Orquestrador |
| CRUD de GEs | 1 | 2 | Orquestrador |
| Validador blocklist SQL | 2 | 2 | Orquestrador |
| Autenticação e criptografia do websocket | 2 | 3 | Orquestrador |
| Engine de consulta por query (dispara coletas no horário configurado) | 3 | 3 | Orquestrador |
| Push de comando de execução via WebSocket para o agente conectado | 2 | 2 | Orquestrador |
| Autenticação aplicação orquestrador | 3 | 3 | Orquestrador |
| Endpoint de envio de health check | 1 | 2 | Orquestrador |
| Endpoint de atualização | 3 | 3 | Orquestrador |
| ~~Gravação S3 raw~~ Emissão/rotação de URL pré-assinada de upload S3 *(Atualização Elven 14/07/2026)* | 2 | 2 | Orquestrador |
| Recebimento de metadados/confirmação de upload via WebSocket *(Atualização Elven 14/07/2026)* | 1 | 2 | Orquestrador |
| Balanceamento de carga envio de query | 3 | 3 | Orquestrador |
| Rate limiting e quotas por franquia | 3 | 2 | Orquestrador |
| Integração lojas Radar | 2 | 2 | Orquestrador |
| Arquitetura Elven | — | — | Elven |
| Dead Letter Queue (DLQ) para mensagens com falha | 2 | 2 | Elven |
| Gerenciamento de pods vs. captura | 3 | 3 | Elven |

## Impacto da escala (Q3)

Com o volume-alvo saltando de 20 para 1.000 lojas, os itens abaixo passam de "nice-to-have" a
críticos para a entrega de 11/09:

- **Balanceamento de carga no envio de query** e **rate limiting e quotas por franquia** — essenciais
  para não sobrecarregar o Alpha7 nem os próprios captadores.
- **Gerenciamento de pods vs. captura** (Elven) — dimensionamento de infraestrutura para 1.000 conexões
  WebSocket simultâneas em vez de 20.
- Os cenários de escala já estimados em
  [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md#7-escala)
  (para até 1700 lojas) cobrem a ordem de grandeza de 1.000 lojas — reaproveitar as mesmas estimativas de
  throughput/custo, sem necessidade de novo dimensionamento da mensageria.

## Riscos relevantes

| Risco | Prob. | Impacto | Nível | Estratégia | Responsável | Ação de contorno |
|---|---|---|---|---|---|---|
| Investimento de infraestrutura | 5 | 5 | 25 | Aceitar | Gabriel | Inclusão de verba |
| Investimento de recurso | 5 | 5 | 25 | Aceitar | Gabriel | Alteração de 40h para fulltime (inclusão de verba) |
| Atraso na disponibilização da infraestrutura *(TAP)* | — | — | — | — | Elven | Acompanhamento próximo do cronograma de entrega AWS |
| Restrições técnicas do Alpha7 *(TAP)* | — | — | — | — | — | Validação antecipada de acesso e estrutura de dados com o ERP |

## Decisão bloqueante (herdada da arquitetura de ingestão)

O dado bruto precisa morar na **conta AWS da Engenharia de Dados** (exigindo replicação + S3 Event no
destino) ou basta **leitura cross-account** (bucket único)? Ver detalhamento em
[003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md#decisões-a-confirmar).

> **Atualização Elven (14/07/2026):** a ata confirma um **bucket único no S3 para todas as farmácias**,
> organizado por diretórios/partições — mas **não esclarece** se esse bucket vive na conta AWS da
> Engenharia de Dados ou é lido cross-account. A decisão bloqueante acima **segue aberta**, não resolvida
> por esta reunião.

## Critérios de aceite

- Orquestrador autentica e coordena os Captadores das 1.000 lojas Alpha7 via WebSocket.
- Queries disparadas no horário configurado, com push de comando e recebimento de resultado.
- Falhas de comunicação identificáveis via monitoramento operacional.
- Dados gravados no S3 raw de forma idempotente (chave por `instruction_id`), via upload direto do
  Captador com URL pré-assinada *(Atualização Elven 14/07/2026 — antes o próprio Orquestrador gravava)*.
- URLs pré-assinadas emitidas e rotacionadas corretamente (renovação 1h, expiração 3h)
  *(Atualização Elven 14/07/2026)*.

## Dependências

- Infraestrutura AWS entregue pela Elven conforme cronograma.
- Contrato de dados (Receita/Despesa) definido pelo Projeto antes da gravação em produção.
- [001-captador](../001-captador/spec.md) — grava o objeto raw no S3 usando a URL pré-assinada emitida
  aqui *(Atualização Elven 14/07/2026)*.
