# spec-kit-prisma

Especificações do **Projeto Prisma** — iniciativa da Farmarcas para capturar dados
dos ERPs das farmácias associadas por meios próprios, reduzindo a dependência de parceiros externos
(PlugPharma, Business Connect).

Este repositório não contém código do projeto: é o **kit de especificações** (specs, contexto, riscos,
cronograma) que orienta o desenvolvimento do Captador, do Orquestrador e do pipeline de dados.

## Estado atual

> **Q3 (06/07/2026):** rollout em **1.000 lojas Alpha7**, domínios de **finanças, pricing e estoque**,
> entrega de motor + Captador até **11/09/2026**. Um segundo ERP (Linx) e o painel de monitoramento
> completo ficam para o Q4. Detalhes em
> [specs/005-rollout-1000-lojas](specs/005-rollout-1000-lojas/spec.md#atualizações-q3).

> **Elven (14/07/2026):** decisão de arquitetura — o Captador passa a gravar o dado diretamente no S3
> (URL pré-assinada), não mais o Orquestrador. Detalhes em
> [specs/003-arquitetura-ingestao-event-driven](specs/003-arquitetura-ingestao-event-driven/spec.md#atualização-elven-14072026).

## Por onde começar

1. [`CLAUDE.md`](CLAUDE.md) — instruções para o Claude Code trabalhar neste repositório.
2. [`context/product.md`](context/product.md) — visão do projeto, objetivos, critérios de sucesso, time
   e stakeholders.
3. [`specs/README.md`](specs/README.md) — índice de todos os specs de componente, fontes de dados de
   origem e restrições vigentes (prazo, orçamento).

## Estrutura do repositório

```
.
├── CLAUDE.md          # instruções para agentes trabalharem neste repo
├── context/           # visão de produto, glossário, arquitetura (contexto persistente)
├── specs/             # especificações por componente (Captador, Orquestrador, pipeline, rollout)
├── prompts/           # prompts reutilizáveis para tarefas recorrentes
└── assets/            # material de apoio (cronogramas, apresentações, diagramas)
```

## Componentes

| Spec | Componente |
|---|---|
| [001-captador](specs/001-captador/spec.md) | Agente instalado na loja, leitura do ERP Alpha7 |
| [002-orquestrador](specs/002-orquestrador/spec.md) | Cérebro do projeto — orquestra e tem autonomia sobre o Captador |
| [003-arquitetura-ingestao-event-driven](specs/003-arquitetura-ingestao-event-driven/spec.md) | Pipeline S3 → EventBridge → SQS → ETL |
| [004-pipeline-dados](specs/004-pipeline-dados/spec.md) | Modelagem DBT e integração com Radar Finanças, pricing e estoque |
| [005-rollout-1000-lojas](specs/005-rollout-1000-lojas/spec.md) | Rollout em 1.000 lojas Alpha7, homologação |
| [006-painel-de-controle](specs/006-painel-de-controle/spec.md) | Painel de monitoramento e comando do Orquestrador |

## Fontes de dados de origem

- **TAP** — Termo de Abertura do Projeto Prisma (19/06/2026).
- **Riscos** — Gerenciamento de Riscos - Projeto Prisma.xlsx.
- **Tarefas** — Detalhamento Tarefas - Captador.xlsx (épicos, datas, PERT).
- **Arquitetura** — Arquitetura de Ingestão Event-Driven \| Farmarcas (jul/2026).
- **Acordo Q3** — Acordos e Riscos Q3 · Projeto Prisma (06/07/2026), que atualizou escopo,
  prazo e orçamento em relação ao TAP original.
- **Ata Elven (14/07/2026)** — Bate-papo Farmarcas e Elven, decisões de arquitetura de ingestão (upload
  direto ao S3 pelo Captador). Ver [assets/atas/2026-07-14-farmarcas-elven.md](assets/atas/2026-07-14-farmarcas-elven.md).

## Mantendo os specs atualizados

Este projeto tem **escopo fechado**, mas o escopo muda quando um novo documento formal (TAP, acordo, ata)
chega — como aconteceu do TAP para o acordo de Q3. Ao incorporar uma mudança:

1. Atualize o(s) spec(s) afetados com um bloco `> **Atualização <fonte>:**` no topo, linkando o
   detalhamento.
2. Atualize [`specs/README.md`](specs/README.md) (índice e restrições/prazo).
3. Sinalize contradições com specs existentes em vez de resolvê-las silenciosamente.

Ver [`CLAUDE.md`](CLAUDE.md) para as regras completas de comportamento do agente neste repositório.
