# Spec 002 — Integrador

**Status:** Em desenvolvimento | **Épicos:** Integrador, Elven | **Entrega Q3:** 11/09/2026

> **Atualização Q3:** volume-alvo ampliado de 20 lojas piloto para **1.000 lojas Alpha7**. Ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#atualizações-q3).

## Contexto

O Integrador é a aplicação em nuvem (AWS) responsável por coordenar o processo de captura de dados.
Gerencia a comunicação com os Captadores instalados nas lojas, controla as autorizações necessárias
para leitura e encaminha os dados coletados para processamento pela Engenharia de Dados. A infraestrutura
subjacente (AWS) é entregue pela Elven, parceiro de infraestrutura do projeto.

## Objetivo

Orquestrar a captura de dados em 1.000 lojas Alpha7, autenticar e gerenciar agentes/queries/lojas/GEs,
e gravar o resultado das coletas no S3 raw de forma idempotente, disparando o pipeline de ingestão
(ver [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md)).

## Escopo

### Dentro do escopo

- Modelagem de banco de dados do Integrador.
- CRUD de agentes, queries, lojas e GEs (grupos econômicos).
- Validador de blocklist SQL (segurança das queries executadas no ERP).
- Autenticação e criptografia do canal WebSocket com os Captadores.
- Engine de consulta por query (dispara coletas no horário configurado).
- Push de comando de execução via WebSocket para o agente conectado.
- Endpoint de health check e endpoint de atualização (suporte ao OTA do Captador).
- Autenticação da aplicação Integrador.
- Balanceamento de carga no envio de queries; rate limiting e quotas por franquia.
- Gravação S3 raw (idempotente, particionada — ver spec 003).
- Dead Letter Queue (DLQ) para mensagens com falha.
- Gerenciamento de pods vs. captura.
- Integração com lojas Radar (identificação/roteamento de lojas).

### Fora do escopo

- Publicação ativa de mensagem em fila (o PUT no S3 é o único ato de escrita — ver spec 003).
- Armazenamento de credenciais de acesso ao ERP nas lojas.
- Processamento, transformação pesada ou modelagem de dados (responsabilidade do
  [pipeline de dados](../004-pipeline-dados/spec.md)).

## Requisitos funcionais (tarefas dos épicos Integrador / Elven)

| Tarefa | Complexidade | Esforço | Épico |
|---|---|---|---|
| Modelagem de DB | 3 | 2 | Integrador |
| CRUD de agentes | 1 | 2 | Integrador |
| CRUD de queries | 1 | 2 | Integrador |
| CRUD de lojas | 1 | 2 | Integrador |
| CRUD de GEs | 1 | 2 | Integrador |
| Validador blocklist SQL | 2 | 2 | Integrador |
| Autenticação e criptografia do websocket | 2 | 3 | Integrador |
| Engine de consulta por query (dispara coletas no horário configurado) | 3 | 3 | Integrador |
| Push de comando de execução via WebSocket para o agente conectado | 2 | 2 | Integrador |
| Autenticação aplicação integrador | 3 | 3 | Integrador |
| Endpoint de envio de health check | 1 | 2 | Integrador |
| Endpoint de atualização | 3 | 3 | Integrador |
| Gravação S3 raw | 2 | 2 | Integrador |
| Balanceamento de carga envio de query | 3 | 3 | Integrador |
| Rate limiting e quotas por franquia | 3 | 2 | Integrador |
| Integração lojas Radar | 2 | 2 | Integrador |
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

## Critérios de aceite

- Integrador autentica e coordena os Captadores das 1.000 lojas Alpha7 via WebSocket.
- Queries disparadas no horário configurado, com push de comando e recebimento de resultado.
- Falhas de comunicação identificáveis via monitoramento operacional.
- Dados gravados no S3 raw de forma idempotente (chave por `instruction_id`).

## Dependências

- Infraestrutura AWS entregue pela Elven conforme cronograma.
- Contrato de dados (Receita/Despesa) definido pelo Projeto antes da gravação em produção.
