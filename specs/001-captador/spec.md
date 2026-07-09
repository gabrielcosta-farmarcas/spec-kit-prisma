# Spec 001 — Captador

**Status:** Em desenvolvimento | **Épico:** Captador | **Entrega Q3:** 11/09/2026

> **Atualização Q3:** escopo ampliado de 20 lojas piloto para **1.000 lojas Alpha7**; domínio de dados
> ampliado de finanças para **finanças, pricing e estoque**. Ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#atualizações-q3).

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
- Envio de sucesso/erro do resultado da coleta para o Orquestrador.
- Health check periódico.
- Log local para troubleshooting.
- Self-healing e resiliência operacional (recuperação automática de falhas).
- Atualização remota (OTA) do próprio Captador.
- Captura automática em intervalos configuráveis (inicialmente 15 min).

### Fora do escopo

- Envio de dados da Farmarcas para o ERP da loja (cadernos de oferta, tabelas de preço etc.).
- Transformações de dados, cálculos pesados ou armazenamento de credenciais no servidor da loja.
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
| Envio de sucesso dos dados para o orquestrador | 1 | 2 | Fim-para-Início |
| Envio de erro dos dados para o orquestrador | 1 | 2 | Fim-para-Início |
| Envio de health check | 1 | 2 | Fim-para-Início |
| Log local | 1 | 2 | Fim-para-Início |
| Self-healing e resiliência operacional | 3 | 2 | Fim-para-Início |
| Atualização remota OTA do Conector | 3 | 3 | Fim-para-Início |
| Instalador e provisionamento para lojas piloto | 1 | 2 | Fim-para-Início |
| Documentação de instalação | — | — | — |

*Complexidade e esforço em escala 1 (baixo) a 3 (alto), conforme critérios do PERT do detalhamento de
tarefas — estimados para o piloto de 20 lojas; instalação/provisionamento e acionamento via Anjo devem
ser redimensionados para o volume de 1.000 lojas.*

## Requisitos não funcionais

- **Apenas leitura:** nunca altera, grava ou exclui registros do banco de dados do ERP.
- **Desempenho local:** deve operar de forma leve e autônoma, sem degradação perceptível no
  desempenho dos servidores/computadores da farmácia.
- **Segurança:** credenciais de acesso não são armazenadas localmente na loja; instalação mediante
  autorização controlada pela Farmarcas.
- **Frequência configurável:** captura automática, sem intervenção manual, em intervalos ajustáveis.
- **Dependência de conectividade:** eventuais interrupções de internet podem gerar atrasos temporários
  na sincronização — devem ser toleradas via retry/self-healing, não tratadas como falha crítica.

## Riscos relevantes

| Risco | Prob. | Impacto | Nível | Estratégia | Responsável | Ação de contorno |
|---|---|---|---|---|---|---|
| Limitação técnica para instalação (associado) | 2 | 1 | 2 | Aceitar | Sucesso | Realizar segunda tentativa |
| Falta de processo na loja | 4 | 5 | 20 | Mitigar | Farmarcas | Capacitar o associado em relação às ferramentas |
| Assinatura do termo / credenciais | 5 | 5 | 25 | Transferir | Sucesso | Comunicação |
| Dificuldades de instalação em ambientes das lojas *(TAP, risco de alto nível)* | — | — | — | — | — | Planejamento de janelas de instalação e suporte local |
| Instabilidade de conectividade nas lojas *(TAP, risco de alto nível)* | — | — | — | — | — | Retry e self-healing no Captador |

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

- API Farmarcas (WebSocket) — canal de instrução e coordenação, provido pelo [Orquestrador](../002-orquestrador/spec.md).
- Infraestrutura AWS provida pela Elven, conforme cronograma do projeto.
