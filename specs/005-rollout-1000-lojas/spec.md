# Spec 005 — Rollout 1.000 Lojas e Implantação

**Status:** Em desenvolvimento | **Épicos:** Anjos, Jurídico e Anjos, Projeto | **Entrega Q3:** 11/09/2026

> **Atualização Q3 (06/07/2026):** o escopo original do TAP (piloto de 20 lojas, prazo 30/09) foi
> substituído pelo acordo "Acordos e Riscos Q3 · Projeto Prisma": rollout de **1.000 lojas
> Alpha7**, com entrega antecipada para **11/09/2026** e domínios de dados expandidos para
> **finanças, pricing e estoque**. Ver [Atualizações](#atualizações-q3) abaixo.

## Contexto

Como primeira etapa da estratégia de autonomia de dados da Farmarcas, o projeto entrega o fluxo
necessário para que dados sejam capturados, processados e disponibilizados a partir do ERP Alpha7. O
recorte inicial do TAP (piloto de 20 lojas, apenas dados financeiros) foi ampliado pelo acordo de Q3
para **1.000 lojas**, com **dados de finanças, pricing e estoque**.

## Objetivo

Implantar a solução completa (Captador + Orquestrador + Pipeline de Dados) em **1.000 lojas Alpha7** até
**11/09/2026**, com apoio jurídico, de operações, TI e do próprio Alpha7, validando a arquitetura
tecnológica e o modelo operacional para expansão futura a novos ERPs (Linx, previsto para o Q4) e
domínios de dados.

## Escopo

### Dentro do escopo

- Setup do ambiente de desenvolvimento.
- Termo de aceite e credenciais com as lojas (jurídico).
- Acionamento e instalação do Captador nas 1.000 lojas Alpha7, via squad de Anjo (operações).
- Captura de dados de **finanças, pricing e estoque**.
- Entrega do motor (Orquestrador) e do Captador até 11/09 (Q3).
- Horas adicionais da squad, caso necessário, para cumprir o prazo.
- Ajuste do Radar Finanças para consumir a base.

### Fora do escopo (nesta fase — Q3)

- Substituição integral do uso da PlugPharma/Business Connect para a base completa de associados fora
  do recorte Alpha7.
- **Linx** — desenvolvimento, instalação e treinamento previstos para o **Q4**, não para o Q3.
- Painel de monitoramento completo (ver [006-painel-de-controle](../006-painel-de-controle/spec.md)) —
  entregue no **Q4** (Q3 entrega o motor e o captador; correções via
  banco de dados seguem no Q4).
- Hackathon — remanejado para o Q4.

## Requisitos funcionais (tarefas dos épicos Anjos / Jurídico e Anjos / Projeto)

| Tarefa | Complexidade/Esforço estimado (PERT, dias) | Épico |
|---|---|---|
| Setup ambiente de desenvolvimento | 2 | Projeto |
| Termo de aceite e credenciais | 11 | Jurídico e Anjos |
| Instalação (via Anjo/operações) | 5 | Anjos |
| Ajuste radar finanças | 5 | Projeto |
| Homologação | 11 | Projeto |

> Os esforços acima foram estimados para o piloto de 20 lojas (detalhamento de tarefas original) e
> devem ser revisados à luz do novo volume de 1.000 lojas — especialmente instalação e acionamento via
> Anjo, que escalam com o número de lojas.

## Objetivos e critérios de sucesso

- Implantar a solução captadora em **1.000 lojas Alpha7**.
- Capturar dados de **finanças, pricing e estoque** com sucesso.
- Disponibilizar os dados financeiros no Radar Finanças por meio de uma solução própria da Farmarcas.
- Reduzir a dependência de parceiros externos para captura e disponibilização de dados.
- Entregar o motor (Orquestrador) e o Captador até **11/09/2026**.
- Validar a arquitetura tecnológica e o modelo operacional necessários para a expansão futura (Linx, Q4).

O projeto será considerado concluído (Q3) e apto para aprovação quando:

- Solução implantada e operacional nas 1.000 lojas Alpha7.
- Dados de finanças, pricing e estoque capturados com sucesso a partir do ERP Alpha7.
- Dados processados e disponibilizados corretamente para consumo pelo Radar Finanças.
- Motor (Orquestrador) e Captador entregues até 11/09.
- Validação técnica da solução pelas equipes de Tecnologia e Dados.

Segue para o Q4 (fora do critério de aceite do Q3): painel de monitoramento completo, correções via
banco de dados, hackathon, e desenvolvimento/instalação/treinamento do Linx.

## Premissas

- Solução projetada para permitir expansão futura para novos ERPs (Linx), grupos econômicos e domínios
  de dados.
- Computadores/servidores das lojas utilizam majoritariamente Windows.
- Lojas concederão a autorização necessária para instalação do Captador (termo de aceite/credenciais).
- ERP Alpha7 disponibiliza acesso aos dados de finanças, pricing e estoque necessários.
- Infraestrutura entregue pela Elven conforme cronograma do projeto.
- Radar Finanças apto a consumir os dados da nova solução.
- Apoio disponível de jurídico, operações, TI e do próprio Alpha7 durante o acionamento em 1.000 lojas.

## Squads e entregas (acordo Q3)

- **Após 11/09:** squad de **pricing** retoma o produto (deixa de dedicar-se ao captador).
- **Squad de finanças** permanece no Q4 para finalizar o captador.
- **Q3:** entrega do motor (Orquestrador) e do Captador.
- **Q4:** painel de monitoramento completo; correções via banco de dados.
- **Hackathon:** remanejado para o Q4.
- **Linx:** desenvolvimento, instalação e treinamento previstos para o Q4 (segundo ERP suportado).

## Saving identificado

O **Radar E-commerce** usa o Captador para obter estoque e preço das farmácias — recurso remanejável,
já que a captura desses domínios passa a ser coberta pela solução própria.

## Investimento 2026

| Frente | Detalhe | Valor |
|---|---|---|
| Engenharia de dados | Time próprio · 6 meses · R$18 mil/mês × 6 | R$ 108 mil |
| Elven — Engenheiro dedicado | 1 mês | R$ 34 mil |
| Elven — Consultoria GO | — | R$ 12 mil |
| Elven — Observabilidade | 4 meses × R$2,5 mil | R$ 10 mil |
| **Subtotal Elven** | Consultoria + Observabilidade · ano 2026 | **R$ 56 mil** |
| **Investimento total 2026** | | **R$ 164 mil** |

> **Observação:** custo de Cloud (**R$ 60 mil/mês** na janela Q4/2026) **não está incluído** no total
> acima — deve ser orçado separadamente.

## Riscos relevantes (reconfirmados no acordo Q3)

Score = Probabilidade × Impacto (escala 1–5). **3 riscos críticos, score 25.**

| Risco | Prob. | Imp. | Score | Tratamento | Responsável | Ação |
|---|---|---|---|---|---|---|
| Investimento de infraestrutura | 5 | 5 | 25 | Aceitar | Gabriel | Inclusão de verba |
| Investimento de recurso | 5 | 5 | 25 | Aceitar | Gabriel | Alteração de 40h para fulltime (inclusão de verba) |
| Assinatura do termo / credenciais | 5 | 5 | 25 | Transferir | Sucesso | Comunicação |
| Falta de processo na loja | 4 | 5 | 20 | Mitigar | Farmarcas | Capacitar o associado em relação às ferramentas |
| Parar a squad de finanças | 5 | 4 | 20 | Aceitar | Inovação | Redirecionar recursos para o projeto |
| Preparar produtos para consumir os dados | 4 | 4 | 16 | Aceitar | Gabriel | Tentar paralelizar esforços |
| Horas adicionais para a squad | 3 | 5 | 15 | Aceitar | Inovação | Incluir verba ou aumentar o prazo |
| Não ter o projeto completo | 4 | 3 | 12 | Aceitar | Inovação | Manter a squad no próximo trimestre |
| Limitação técnica para instalação (associado) | 2 | 1 | 2 | Aceitar | Sucesso | Realizar segunda tentativa |

Riscos herdados do TAP, ainda relevantes na escala de 1.000 lojas:

| Risco | Ação de contorno |
|---|---|
| Baixa representatividade do piloto *(TAP — já não se aplica: deixou de ser piloto)* | Superado pela escala de 1.000 lojas |
| Desempenho da solução em ambientes reais | Ajustes durante a homologação para garantir estabilidade |
| Dependência de integrações e equipes envolvidas | Acompanhamento de cronograma entre squads |

## Stakeholders principais

| Stakeholder | Responsabilidade |
|---|---|
| Diretoria de Inovação | Patrocínio do projeto, direcionamento estratégico e acompanhamento dos resultados |
| Squad Finanças | Responsável pelo Radar Finanças; permanece no Q4 para finalizar o captador |
| Squad Pricing | Retoma o produto de pricing após 11/09 |
| Elven | Infraestrutura, consultoria e observabilidade |
| Operações (Anjo) | Acionamento e instalação nas lojas |
| Jurídico | Termo de aceite e credenciais |
| TI e Alpha7 | Apoio técnico e esclarecimentos sobre acesso aos dados |
| Lojas Alpha7 (1.000) | Participantes do rollout |
| Linx | ERP adicional — desenvolvimento/instalação/treinamento no Q4 |

## Cronograma-chave (referência)

| Marco | Data prevista |
|---|---|
| Setup ambiente de desenvolvimento | 01/07/2026 |
| Definição do contrato de dados (Receita/Despesa) | 07/07 – 15/07/2026 |
| Arquitetura Elven | 14/07 – 20/07/2026 |
| Ajuste radar finanças | 03/09 – 10/09/2026 |
| **Entrega do motor e do Captador (1.000 lojas, Q3)** | **11/09/2026** |
| Painel de monitoramento completo, correções, Linx, hackathon (Q4) | Q4/2026 |

## Atualizações Q3

Fonte: *Acordos e Riscos Q3 · Projeto Prisma* (06/07/2026). Principais deltas vs. TAP original:

| Item | TAP (original) | Acordo Q3 |
|---|---|---|
| Escopo de lojas | Piloto · 20 lojas | **1.000 lojas Alpha7** |
| Domínios de dados | Somente finanças (estoque explicitamente fora do escopo) | **Finanças, pricing e estoque** |
| Prazo de entrega | 30/09/2026 | **11/09/2026** (motor + captador); painel completo no Q4 |
| ERPs suportados | Somente Alpha7 | Alpha7 (Q3) + **Linx** (Q4) |
| Squad de pricing | Não mencionada | Dedicada ao captador até 11/09, depois retoma o produto |

## Dependências

- [001-captador](../001-captador/spec.md), [002-orquestrador](../002-orquestrador/spec.md),
  [004-pipeline-dados](../004-pipeline-dados/spec.md) — componentes a serem homologados em conjunto,
  agora dimensionados para 1.000 lojas e três domínios de dados.
- Infraestrutura AWS entregue pela Elven.
- Apoio jurídico, de operações (Anjo) e do Alpha7 para o acionamento em escala.
