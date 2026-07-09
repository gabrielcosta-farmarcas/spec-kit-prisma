# Spec 004 — Pipeline de Dados

**Status:** Em desenvolvimento | **Épico:** Dados, Projeto | **Entrega Q3:** 11/09/2026

> **Atualização Q3:** o domínio de dados deixou de ser exclusivamente financeiro — o acordo de Q3 inclui
> explicitamente **finanças, pricing e estoque** (o TAP original excluía estoque do escopo). Ver
> [005-rollout-1000-lojas](../005-rollout-1000-lojas/spec.md#atualizações-q3).

## Contexto

O pipeline de dados é o processo automatizado responsável por receber, tratar, validar e estruturar os
dados coletados pelo Captador/Orquestrador, disponibilizando as informações consolidadas para consumo pelo
Radar Finanças e por outros produtos que dependem de pricing/estoque (ex.: Radar E-commerce). Consome os
eventos descritos em [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md).

## Objetivo

Transformar os dados brutos de **finanças (receitas e despesas), pricing e estoque**, capturados em
1.000 lojas, em camadas modeladas (Prata → Ouro) prontas para consumo pelo Radar Finanças e demais
produtos dependentes, com validações de negócio e monitoramento contínuo.

## Escopo

### Dentro do escopo

- Definição do contrato de dados (Receita/Despesa) — responsabilidade do Projeto, insumo para o pipeline.
- Ingestores S3 para Receita e Despesa.
- Modelagem DBT em camada Prata (regra de negócio) para Receita e Despesa.
- Modelagem DBT em camada Ouro para Receita e Despesa, incluindo validações.
- Modelagem DBT em camada Ouro para o Banco Radar (Receita e Despesa).
- **Ingestão e modelagem de pricing** (dado de captação, `contexto=preco`): ingestão de arquivos S3 para
  Pricing (23 arquivos) e modelagem DBT associada (Prata/Ouro/Validações). A partir do acordo Q3, a
  captação desse domínio via Captador/Orquestrador está dentro do escopo — o que segue fora é o *produto*
  de pricing (clusterização, papel de categoria/notabilidade, exportação, gestão de concorrentes),
  conduzido pela squad de Pricing como workstream separado (ver [README](../README.md)).
- **Ingestão e modelagem de estoque** (`contexto=estoque`): novo domínio incluído pelo acordo Q3 — a
  arquitetura de ingestão (spec 003) já usa `contexto=estoque` como exemplo de partição, então não exige
  mudança de infraestrutura, apenas ativação do domínio e modelagem DBT correspondente. Suporta o saving
  identificado com o Radar E-commerce (reaproveita o Captador para obter estoque e preço das farmácias).
- Adaptação da árvore mercadológica, papel de categoria, notabilidade e demais extrações (aderência,
  resultados, ajuste Caderno de Ofertas, CSV, cadastro) para consumir a camada Ouro.
- Orquestração via DAG no Airflow.
- Tela de acompanhamento no Grafana (painel completo previsto para o Q4).
- Documentação no Confluence.
- Ajuste do Radar Finanças para consumir a nova base.
- Homologação da solução completa (Q3: motor e Captador; Q4: painel de monitoramento completo — ver
  [006-painel-de-controle](../006-painel-de-controle/spec.md)).

### Fora do escopo

- Captura dos dados na loja (ver [001-captador](../001-captador/spec.md)).
- Roteamento do evento de ingestão (ver [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md)).
- Processamento em tempo real.
- O *produto* de pricing (clusterização, exportação, gestão de concorrentes etc.) — apenas a captação e
  modelagem do dado bruto de pricing estão no escopo deste pipeline.
- ERPs além do Alpha7 nesta fase (Linx previsto para o Q4).

## Requisitos funcionais (tarefas do épico Dados / Projeto)

| Tarefa | Complexidade | Esforço |
|---|---|---|
| Definição do contrato de dados (Receita / Despesa) | 3 | 2 |
| Criação do ingestor S3 - Receita | 1 | 1 |
| Criação do ingestor S3 - Despesa | 1 | 1 |
| DBT - Modelagem (Prata Regra Negócio) - Receita | 3 | 3 |
| DBT - Modelagem (Prata Regra Negócio) - Despesa | 3 | 3 |
| DBT - Modelagem (Ouro) - Receita | 1 | 1 |
| DBT - Modelagem (Ouro Validações) - Receita | 3 | 2 |
| DBT - Modelagem (Ouro) - Despesa | 1 | 1 |
| DBT - Modelagem (Ouro Validações) - Despesa | 3 | 2 |
| DBT - Modelagem (Banco Radar) - Receita | 1 | 1 |
| DBT - Modelagem (Banco Radar) - Despesa | 1 | 1 |
| Dag Airflow - Orquestrador | 1 | 1 |
| Grafana - Tela de acompanhamento | 1 | 2 |
| Confluence - Documentação | 1 | 2 |
| Ajuste radar finanças | 2 | 3 |
| Homologação | 3 | 3 |

> A tabela acima reflete o detalhamento de tarefas anterior ao acordo Q3 (escopo só finanças, 20 lojas).
> Faltam tarefas equivalentes de ingestão/modelagem DBT (Prata/Ouro) para o domínio de **estoque**, que
> precisam ser detalhadas e adicionadas ao backlog — as de **pricing** já existiam na planilha original
> (ingestão de 23 arquivos S3 + Prata/Ouro/Ouro Validações) e passam a integrar o escopo deste pipeline.

## Requisitos não funcionais

- **Envio de totalizadores transacionais:** permitir ao time de Dados validar a consistência entre o
  volume capturado nas lojas e o volume efetivamente processado.
- **Monitoramento contínuo:** operação dos captadores, processamento dos dados e validações de negócio,
  garantindo identificação rápida de falhas, interrupções, inconsistências e divergências entre dados de
  origem e destino.
- **Reprocessamento:** mecanismo que permite solicitar o reenvio de períodos específicos.
- **Carga inicial retroativa:** extração de carga histórica, com período definido durante o
  detalhamento e validado com stakeholders de negócio; exige planejamento cuidadoso para evitar
  divergências nos dados já consolidados no Radar Finanças.
- **Layout do Radar Finanças:** integração deve respeitar o layout atual de dados do produto.

## Riscos relevantes

| Risco | Prob. | Impacto | Nível | Estratégia | Responsável | Ação de contorno |
|---|---|---|---|---|---|---|
| Não ter o projeto completo | 4 | 3 | 12 | Aceitar | Inovação | Manter a squad no próximo trimestre |
| Horas adicionais pra squad | 3 | 5 | 15 | Aceitar | Inovação | Incluir verba ou aumentar o prazo |
| Preparar produtos para consumir os dados | 4 | 4 | 16 | Aceitar | Gabriel | Tentar paralelizar esforços |
| Parar a squad finanças | 5 | 4 | 20 | Aceitar | Inovação | Redirecionar recursos para o projeto |
| Dados - Contratação de Recurso (Cognitivo) | 4 | 4 | 16 | Aceitar | Dados | Realocar recurso de outra demanda |
| Dados - Remoção de colunas na estrutura de dados ERP | 3 | 5 | 15 | Aceitar | Dados | Ajustar Ingestões e Modelagens de Dados (DBT) |
| Dados - Adição de colunas na estrutura de dados ERP | 5 | 3 | 15 | Aceitar | Dados | Ajustar Ingestões e Modelagens de Dados (DBT) |
| Inconsistências nos dados financeiros *(TAP)* | — | — | — | — | — | Ajuste das regras de tratamento e validação (camada Prata/Ouro) |
| Problemas na carga histórica *(TAP)* | — | — | — | — | — | Reprocessamento e validação cuidadosa antes da carga em produção |

## Critérios de aceite

- Dados de finanças processados e disponibilizados corretamente para consumo pelo Radar Finanças.
- Dados de pricing e estoque capturados, modelados e disponíveis para os produtos dependentes
  (ex.: Radar E-commerce).
- Carga histórica inicial executada e validada pelas áreas responsáveis.
- Monitoramento contínuo da captura e qualidade dos dados — versão básica no Q3, painel completo
  (Grafana + CloudWatch) no Q4.
- Mecanismo de reprocessamento implementado e validado.
- Homologação técnica aprovada por Tecnologia e Dados.

## Dependências

- Contrato de dados (Receita/Despesa), definido antes da modelagem DBT.
- Eventos de ingestão do [003-arquitetura-ingestao-event-driven](../003-arquitetura-ingestao-event-driven/spec.md).
- Ajuste do Radar Finanças para consumir a nova base (épico Projeto).
