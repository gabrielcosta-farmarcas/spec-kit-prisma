# Spec 001 — Captador

**Status:** Em desenvolvimento | **Épico:** Captador | **Entrega Q3:** 11/09/2026

> **Atualização Q3:** escopo ampliado de 20 lojas piloto para **1.000 lojas Alpha7**; domínio de dados
> ampliado de finanças para **finanças, pricing e estoque**. Ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#atualizações-q3).

> **Atualização Elven (14/07/2026):** decisão de arquitetura da reunião Farmarcas/Elven — o Captador
> passa a **converter os dados para Parquet** e **enviar o resultado diretamente ao S3** via URL
> pré-assinada (em vez de devolver o payload completo ao Orquestrador pelo WebSocket), com **credenciais
> AWS embutidas no binário** (rotacionadas a cada 90 dias) e **health check (`select 1`)** no ERP antes de
> cada query. Ver
> [detalhamento e tabela de deltas](../003-arquitetura-ingestao-event-driven/spec.md#atualização-elven-14072026)
> e a [ata completa](../../assets/atas/2026-07-14-farmarcas-elven.md).

## Contexto

O Captador é o serviço instalado localmente na infraestrutura da farmácia associada, responsável por
ler os dados do ERP Alpha7. Atua **exclusivamente em modo leitura**, sem alterar qualquer informação da
loja. É o componente que substitui a dependência de parceiros externos (PlugPharma, Business Connect)
para a captura de dados.

## Objetivo

Capturar dados de finanças, pricing e estoque do ERP Alpha7 em **1.000 lojas**, de forma autônoma,
segura e resiliente, entregando os resultados ao Orquestrador para processamento até 11/09/2026.

## Escopo

### Dentro do escopo

- Acionamento e instalação nas 1.000 lojas Alpha7 (Windows, majoritariamente), via squad de Anjo (operações).
- Estrutura base do conector ERP (Go).
- Execução de queries no ERP Alpha7 mediante instrução recebida via WebSocket.
- ~~Envio de sucesso/erro do resultado da coleta para o Orquestrador~~ **Envio do resultado direto ao S3**
  via URL pré-assinada, convertido para **Parquet**, com **checksum** nos metadados do objeto; apenas a
  confirmação de sucesso/erro (metadados, `instruction_id`) trafega pelo WebSocket ao Orquestrador
  *(Atualização Elven 14/07/2026 — antes o payload completo ia para o Orquestrador)*.
- Health check periódico.
- **Health check do banco (`select 1`) antes da execução de cada query principal**, reaproveitando a
  conexão existente *(Atualização Elven 14/07/2026)*.
- **Comentário fixo de identificação de origem** (loja/versão) inserido automaticamente no início de cada
  query executada, para diagnóstico por DBAs *(Atualização Elven 14/07/2026)*.
- Log local para troubleshooting.
- Self-healing e resiliência operacional (recuperação automática de falhas).
- **Reconexão automática do WebSocket com exponential backoff** (teto de 1 hora de espera) em caso de
  queda de conexão *(Atualização Elven 14/07/2026 — WebSocket confirmado como mantido, em vez de migrar
  para long polling)*.
- Atualização remota (OTA) do próprio Captador — via processo mestre que aciona um subagente temporário
  para baixar/substituir o binário, preferencialmente fora do horário comercial das farmácias (gatilho
  via WebSocket + rotina agendada de verificação) *(Atualização Elven 14/07/2026, detalha o mecanismo)*.
- Captura automática em intervalos configuráveis (inicialmente 15 min).

### Fora do escopo

- Envio de dados da Farmarcas para o ERP da loja (cadernos de oferta, tabelas de preço etc.).
- Transformações de dados (regra de negócio) ou cálculos pesados — a conversão para **Parquet** antes do
  envio é serialização/formato, não transformação de negócio *(Atualização Elven 14/07/2026 — nuance
  adicionada para não conflitar com este item)*.
- Armazenamento de **credenciais do ERP** no servidor da loja — continua vedado. *(Atualização Elven
  14/07/2026: as credenciais AWS de upload ao S3 passam a ficar embutidas no binário compilado do
  Captador, um mecanismo diferente de "armazenar credencial no servidor da loja" — ver Requisitos não
  funcionais. Avaliação de service account vs. alternativa segue em aberto, ver
  [003](../003-arquitetura-ingestao-event-driven/spec.md#decisões-a-confirmar).)*
- Processamento ou monitoramento em tempo real.
- Captura em ERPs além do Alpha7 nesta fase (**Linx** é ERP adicional previsto para o Q4).
- Painel de monitoramento completo (Q4 — Q3 entrega apenas motor e Captador; ver
  [006-painel-de-controle](../006-painel-de-controle/spec.md)).
- Interface visual local para o associado.

## Requisitos funcionais (tarefas do épico Captador)

| Tarefa | Complexidade | Esforço | Dependência |
|---|---|---|---|
| Estrutura base do Conector ERP em Go | 2 | 2 | Início do projeto (II) |
| Cliente de WebSocket de instruções na API Farmarcas | 1 | 1 | Fim-para-Início |
| Recebimento de query no captador | 1 | 2 | Fim-para-Início |
| Executor de query no ERP Alpha7 | 3 | 3 | Fim-para-Início |
| ~~Envio de sucesso dos dados para o orquestrador~~ Upload direto do resultado ao S3 (URL pré-assinada, Parquet, checksum) *(Atualização Elven 14/07/2026)* | 1 | 2 | Fim-para-Início |
| ~~Envio de erro dos dados para o orquestrador~~ Envio de erro/status ao Orquestrador via WebSocket (metadados) *(Atualização Elven 14/07/2026)* | 1 | 2 | Fim-para-Início |
| Envio de health check | 1 | 2 | Fim-para-Início |
| Health check do banco (`select 1`) antes de query principal *(Atualização Elven 14/07/2026)* | — | — | Fim-para-Início |
| Conversão de dados para Parquet antes do envio *(Atualização Elven 14/07/2026)* | — | — | Fim-para-Início |
| Rotação de credenciais AWS embutidas no binário (a cada 90 dias) *(Atualização Elven 14/07/2026)* | — | — | Fim-para-Início |
| Log local | 1 | 2 | Fim-para-Início |
| Self-healing e resiliência operacional | 3 | 2 | Fim-para-Início |
| Reconexão WebSocket com exponential backoff (teto 1h) *(Atualização Elven 14/07/2026)* | — | — | Fim-para-Início |
| Atualização remota OTA do Conector — via subagente temporário fora do horário comercial *(Atualização Elven 14/07/2026, detalha o mecanismo)* | 3 | 3 | Fim-para-Início |
| Instalador e provisionamento para lojas piloto | 1 | 2 | Fim-para-Início |
| Documentação de instalação | — | — | — |

*Complexidade e esforço em escala 1 (baixo) a 3 (alto), conforme critérios do PERT do detalhamento de
tarefas — estimados para o piloto de 20 lojas; instalação/provisionamento e acionamento via Anjo devem
ser redimensionados para o volume de 1.000 lojas. Tarefas marcadas "Atualização Elven 14/07/2026" sem
complexidade/esforço (—) ainda não têm estimativa PERT — surgiram da reunião e precisam ser dimensionadas.*

## Requisitos não funcionais

- **Apenas leitura:** nunca altera, grava ou exclui registros do banco de dados do ERP.
- **Desempenho local:** deve operar de forma leve e autônoma, sem degradação perceptível no
  desempenho dos servidores/computadores da farmácia.
- **Segurança (credenciais do ERP):** credenciais de acesso ao banco do ERP não são armazenadas
  localmente na loja; instalação mediante autorização controlada pela Farmarcas.
- **Segurança (credenciais AWS)** *(Atualização Elven 14/07/2026)*: diferente das credenciais do ERP, as
  credenciais de upload ao S3 ficam **embutidas no binário compilado** do Captador (não em arquivo de
  configuração local em texto claro), com permissão restrita ao(s) bucket(s)/path(s) do próprio agente e
  rotação a cada 90 dias via atualização de versão (patch). Uso de *service account* vs. alternativa
  ainda em avaliação — ver [003](../003-arquitetura-ingestao-event-driven/spec.md#decisões-a-confirmar).
- **Integridade do upload** *(Atualização Elven 14/07/2026)*: checksum do arquivo incluído nos metadados
  do objeto S3; a URL pré-assinada trafega criptografada dentro do payload da query.
- **Frequência configurável:** captura automática, sem intervenção manual, em intervalos ajustáveis.
- **Dependência de conectividade:** eventuais interrupções de internet podem gerar atrasos temporários
  na sincronização — devem ser toleradas via retry/self-healing, não tratadas como falha crítica.
  Reconexão do WebSocket usa exponential backoff com teto de 1 hora *(Atualização Elven 14/07/2026)*.

## Riscos relevantes

| Risco | Prob. | Impacto | Nível | Estratégia | Responsável | Ação de contorno |
|---|---|---|---|---|---|---|
| Limitação técnica para instalação (associado) | 2 | 1 | 2 | Aceitar | Sucesso | Realizar segunda tentativa |
| Falta de processo na loja | 4 | 5 | 20 | Mitigar | Farmarcas | Capacitar o associado em relação às ferramentas |
| Assinatura do termo / credenciais | 5 | 5 | 25 | Transferir | Sucesso | Comunicação |
| Dificuldades de instalação em ambientes das lojas *(TAP, risco de alto nível)* | — | — | — | — | — | Planejamento de janelas de instalação e suporte local |
| Instabilidade de conectividade nas lojas *(TAP, risco de alto nível)* | — | — | — | — | — | Retry e self-healing no Captador |
| Captura de URL pré-assinada em servidor de loja comprometido (Zero Trust) *(Atualização Elven 14/07/2026, levantado por Janderson Silva — sem decisão final)* | — | — | — | — | — | Payload da URL trafega criptografado; mitigação discutida, não fechada |

> Reconfirmados no acordo Q3 (06/07/2026) como riscos críticos (score 25) na escala de 1.000 lojas: ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#riscos-relevantes-reconfirmados-no-acordo-q3).

## Critérios de aceite

- Captador instalado e operacional nas 1.000 lojas Alpha7 até 11/09/2026.
- Dados de finanças, pricing e estoque capturados com sucesso a partir do ERP Alpha7 nas lojas
  participantes.
- Health check e log local funcionando e visíveis para o monitoramento operacional (painel completo
  entregue no Q4 — ver [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md)).
- Falhas transitórias recuperadas automaticamente sem intervenção manual.

## Dependências

- API Farmarcas (WebSocket) — canal de instrução, controle e metadados, provido pelo
  [Orquestrador](../002-orquestrador/spec.md) *(Atualização Elven 14/07/2026 — o dado pesado da coleta
  não trafega mais por aqui, só instrução e confirmação/status)*.
- Amazon S3 — upload direto do resultado da coleta via URL pré-assinada emitida pelo
  [Orquestrador](../002-orquestrador/spec.md) *(Atualização Elven 14/07/2026)*.
- Infraestrutura AWS provida pela Elven, conforme cronograma do projeto.
