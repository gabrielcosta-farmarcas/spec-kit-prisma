# Spec 006 — Painel de Controle (Orquestrador)

**Status:** Protótipo local existente → a formalizar | **Épico:** Orquestrador | **Entrega:** Q4/2026

> Este spec formaliza o **painel de monitoramento completo** já citado como item de Q4 em
> [002-orquestrador](../002-orquestrador/spec.md) e [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md).
> Fonte: protótipo local "PRISMA CaptaFarma" (vídeo de demonstração, 07/07/2026) já construído pela squad.

## Contexto

O Orquestrador é o cérebro do projeto — tem autonomia sobre o Captador e realiza todo o gerenciamento da
captura de dados (ver [002-orquestrador](../002-orquestrador/spec.md#contexto)). O Painel de Controle é a
interface que dá **visibilidade e comando** sobre essa autonomia: permite acompanhar se os dados do
Captador estão realmente sendo recebidos, disparar comandos pontuais, verificar agendamentos e processar
grandes massas de dados — sem precisar mexer em banco de dados ou infraestrutura diretamente.

Uma primeira versão já foi construída localmente (dashboard "PRISMA CaptaFarma") e serve de base para este
spec. A versão de produção deve suportar 1.000 lojas (ver
[005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md)), não as 38 lojas do protótipo.

## Objetivo

Dar à squad (Gerente de Projeto, Dados, Orquestrador) uma interface única para:

1. Confirmar que os dados do Captador estão chegando (monitoramento em tempo real, por loja e por query).
2. Executar comandos pontuais (rodar uma query específica, pausar/retomar/parar captura).
3. Verificar agendamentos (janela de execução, frequência, próximo ciclo).
4. Processar grandes massas de dados (cargas históricas/reprocessamento em lote — ver
   [004-pipeline-dados](../004-pipeline-dados/spec.md#requisitos-não-funcionais)).

## Escopo

### Dentro do escopo

- **Tela Lojas** — grade de cards com status por loja e por query, contadores agregados, controle de
  execução (play/pause/stop) por query em lote, indicador "ao vivo".
- **Painel "Detalhes da loja"** — dados cadastrais (nome, CNPJ, ID da unidade ERP), status de cada query
  para aquela loja, histórico de execuções (sucesso/erro, linhas processadas, timestamp).
- **Painel "Detalhe da execução"** — drill-down de um item do histórico: query, agente (id + versão +
  ERP), status, timestamps de agendamento/envio/execução, mensagem de erro, SQL executado.
- **Tela Queries** — cadastro/edição de queries por ERP: nome, ERP alvo, janela de execução, frequência,
  editor SQL com parâmetros (`{{params.<nome>}}`, `{{erp_unit_id}}`), regra de pós-processamento da
  resposta (agregação, campo, nome da variável salva para reuso em queries futuras — suporte a cargas
  incrementais por watermark), controles play/pause/stop por query, criação de novas queries.
- **Comandos pontuais** — rodar uma query específica agora (fora do agendamento), para uma loja ou lote.

### Fora do escopo (nesta fase)

- Autenticação/autorização de usuários do painel (assumir uso interno da squad por ora — revisar antes de
  expor a outras áreas).
- Edição de cadastro de lojas/GEs pelo painel (é CRUD do [Orquestrador](../002-orquestrador/spec.md), não
  desta interface).
- Alertas push (e-mail/Slack) — o painel mostra o estado; alarmes automáticos ficam com CloudWatch/SNS
  (ver [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md#8-monitoramento)).

## Estrutura de telas

### Lojas (visão principal)

- Cabeçalho: "Monitoramento de Lojas", total de unidades monitoradas.
- Contadores: Total, Online, Captando, Offline.
- Uma barra de controle **por query ativa** (ex.: "vendas", "teste"): play/pause/stop, progresso
  `X/N lojas` do ciclo atual, cronômetro decorrido.
- Indicador "Ao vivo" (atualização em tempo real).
- Alternância **Visão Detalhada / Visão Compacta** (necessária para caber 1.000 lojas em tela — ver
  Requisitos não funcionais).
- Grade de cards, um por loja: nome/CNPJ, status geral (online = verde / offline = vermelho), e um
  indicador por query (cor da query + ícone de estado: ocioso, em execução, sucesso, erro).
- Clicar num card abre o painel **Detalhes da loja** à direita.

### Detalhes da loja (painel lateral)

- Status (Online/Offline), Nome, CNPJ, Unidade ERP (id interno).
- Lista de Queries com estado atual (ex.: "em ~1.7s · PAUSADA · NO CICLO", "PARADA") — quando há erro
  bloqueante, a mensagem aparece já nesse resumo (ex.: "credenciais do banco ainda não recebidas do
  backend").
- Histórico, agrupado por data, de execuções daquela loja: query, timestamp, resultado
  (SUCESSO · N linhas / ERRO).
- Clicar num item do histórico abre o painel **Detalhe da execução**.

### Detalhe da execução (painel lateral, drill-down)

- Query, Agente (id do captador + versão + ERP), Status (ex.: Failed / Resposta: Error).
- Timestamps: Agendada, Enviada, Executada.
- Erro (mensagem, se houver).
- SQL executado (texto completo, para depuração).

### Queries (tela de configuração)

- Lista de queries lado a lado (cards), cada uma com: status (Parada/Pausada/Em execução), progresso do
  ciclo atual, cronômetro, controles play/pause/stop, botão Excluir/Salvar.
- Campos: Nome da query, ERP (dropdown), Janela de execução (hora início/fim), Frequência (min), editor
  SQL (com syntax highlighting e suporte a parâmetros de template).
- Bloco "O que fazer com a resposta": regra de agregação (ex.: Máximo), campo da resposta, nome da
  variável salva, disponibilizada como `{{params.<nome>}}` para uso em execuções futuras (watermark de
  carga incremental).
- Botão "+ Nova query".

## Modelo de dados (conceitual)

| Entidade | Campos principais |
|---|---|
| Loja | CNPJ, nome, unidade ERP (id), status (online/offline/captando) |
| Query | nome, ERP alvo, janela de execução, frequência, SQL, regra de resposta (agregação/campo/variável) |
| Agente (Captador) | id (uuid), versão, ERP, loja associada |
| Execução/Instrução | query, agente, loja, status (agendada/enviada/executada/sucesso/erro), timestamps, linhas processadas, erro, SQL executado |

Isso mapeia diretamente para o contrato de evento e as partições já definidas em
[003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md#5-contrato-do-evento)
(`instruction_id`, `loja=`, `agente=`, `contexto=`).

## Requisitos não funcionais

- **Tempo real:** o painel deve refletir o estado do Orquestrador com baixa latência ("ao vivo").
- **Escala para 1.000 lojas:** o protótipo local roda com 38 lojas em uma grade simples; a produção
  precisa de paginação/virtualização de lista, busca/filtro por loja ou status, e a Visão Compacta como
  modo padrão acima de um certo volume — 1.000 cards renderizados sem otimização degradam a UI.
- **Comandos pontuais não devem competir com o agendamento:** rodar uma query manualmente não pode
  quebrar a idempotência (`instruction_id`) nem duplicar execuções em andamento.
- **Processamento de grandes massas de dados:** a interface deve expor o disparo de reprocessamento em
  lote (ex.: carga histórica) sem travar a visão de monitoramento em tempo real.

## Riscos relevantes

| Risco | Observação |
|---|---|
| Escala de UI (1.000 lojas) | Grade de cards do protótipo não foi testada além de 38 lojas; requer virtualização antes do rollout. |
| Comandos pontuais sem controle de concorrência | Rodar uma query "fora de hora" pode colidir com o ciclo agendado se não houver lock por `instruction_id`. |
| Falta de autenticação | Painel hoje é uso interno; expandir acesso exige revisão de segurança antes do Q4. |

## Dependências

- [002-orquestrador](../002-orquestrador/spec.md) — motor que o painel controla e observa.
- [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md) — contrato de
  evento e monitoramento (CloudWatch) que alimentam os dados exibidos aqui.
- [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md) — painel completo é item de Q4, após a
  entrega do motor + Captador em 11/09.
