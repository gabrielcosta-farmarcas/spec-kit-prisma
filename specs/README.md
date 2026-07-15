# Specs — Projeto Prisma

Índice das especificações do projeto, derivadas do TAP (Termo de Abertura), da matriz de riscos, do
detalhamento de tarefas, do documento de arquitetura de referência da Ingestão Event-Driven e do acordo
de escopo/orçamento do Q3.

> **Atualização Q3 (06/07/2026):** o projeto deixou de ser um piloto de 20 lojas — o escopo atual é o
> rollout em **1.000 lojas Alpha7**, com dados de **finanças, pricing e estoque**, entrega antecipada
> para **11/09/2026**. Detalhes em [005-rollout-1000-lojas](005-rollout-1000-lojas/spec.md#atualizações-q3).

> **Atualização Elven (14/07/2026):** decisão de arquitetura — o **Captador** passa a gravar o dado
> diretamente no S3 (via URL pré-assinada), em vez do Orquestrador. Isso **contradiz** a descrição
> anterior de "Orquestrador como produtor único do evento" nos specs 002/003 — registrado como decisão
> explícita, não resolvido silenciosamente. Detalhes e decisões em aberto em
> [003-arquitetura-ingestao-event-driven](003-arquitetura-ingestao-event-driven/spec.md#atualização-elven-14072026).

| Spec | Componente | Épicos relacionados |
|---|---|---|
| [001-captador](001-captador/spec.md) | Agente instalado na loja, leitura do ERP Alpha7 | Captador |
| [002-orquestrador](002-orquestrador/spec.md) | Cérebro do projeto — orquestra e tem autonomia sobre o Captador | Orquestrador, Elven |
| [003-arquitetura-ingestao-event-driven](003-arquitetura-ingestao-event-driven/spec.md) | Pipeline S3 → EventBridge → SQS → ETL | Orquestrador, Dados (PRDs A16/A17/A18) |
| [004-pipeline-dados](004-pipeline-dados/spec.md) | Modelagem DBT e integração com Radar Finanças, pricing e estoque | Dados, Projeto |
| [005-rollout-1000-lojas](005-rollout-1000-lojas/spec.md) | Rollout em 1.000 lojas Alpha7, homologação | Anjos, Jurídico e Anjos, Projeto |
| [006-painel-de-controle](006-painel-de-controle/spec.md) | Painel de monitoramento e comando do Orquestrador | Orquestrador |

## Dados de origem

- **TAP:** Termo de Abertura do Projeto (TAP) — Prisma, emitido em 19/06/2026.
  Patrocinador: Marcelo Dantas. Líder: Gabriel Costa. *(escopo original — piloto de 20 lojas, superado
  pelo acordo Q3 abaixo).*
- **Riscos:** Gerenciamento de Riscos - Projeto Prisma.xlsx (matriz de 13 riscos).
- **Tarefas:** Detalhamento Tarefas - Captador.xlsx (épicos, datas, PERT, acompanhamento).
- **Arquitetura:** Arquitetura de Ingestão Event-Driven \| Farmarcas (referência técnica, jul/2026).
- **Acordo Q3:** Acordos e Riscos Q3 · Projeto Prisma (06/07/2026) — atualiza escopo (1.000
  lojas, domínios de finanças/pricing/estoque), prazo (11/09) e investimento (R$164 mil/2026).
- **Painel de controle:** protótipo local "PRISMA CaptaFarma" (vídeo de demonstração, 07/07/2026) —
  base do [006-painel-de-controle](006-painel-de-controle/spec.md).
- **Ata Elven (14/07/2026):** Bate-papo Farmarcas e Elven — decisões de arquitetura de ingestão (upload
  direto ao S3 pelo Captador, Parquet, credenciais/URLs pré-assinadas, health check, backoff). Ver
  [assets/atas/2026-07-14-farmarcas-elven.md](../assets/atas/2026-07-14-farmarcas-elven.md).

## Fora do escopo destes specs

- O épico **Pricing** de produto (clusterização, papel de categoria, exportação, gestão de
  concorrentes) segue como workstream separado, conduzido pela mesma squad — a squad de pricing apenas
  apoia o captador até 11/09 e depois retoma esse produto.
- **Linx** (segundo ERP) — desenvolvimento, instalação e treinamento previstos para o Q4, fora do
  escopo de entrega do Q3.

## Restrições e prazo

- **Entrega Q3 (motor + Captador):** 11/09/2026, para **1.000 lojas Alpha7**, cobrindo dados de
  **finanças, pricing e estoque**.
- **Q4:** painel de monitoramento completo, correções via banco de dados, desenvolvimento/instalação do
  Linx, hackathon (remanejado).
- **Investimento total 2026:** R$164 mil (Engenharia de Dados R$108 mil + Elven R$56 mil). Custo de
  Cloud (~R$60 mil/mês na janela Q4/2026) não incluído.
