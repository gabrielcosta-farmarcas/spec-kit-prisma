# Product Context — Projeto Prisma

> **Estado atual (Q3, 06/07/2026):** rollout em **1.000 lojas Alpha7**, domínios de **finanças, pricing
> e estoque**, entrega de motor + Captador até **11/09/2026**. Detalhes completos em
> [specs/005-rollout-1000-lojas](../specs/005-rollout-1000-lojas/spec.md#atualizações-q3).

## Visão

Hoje a captura e disponibilização de dados dos ERPs das farmácias associadas depende de parceiros
externos (PlugPharma, Business Connect), o que limita a autonomia da Farmarcas sobre um ativo
estratégico. O Prisma cria uma capacidade própria de acesso e captura de dados dos ERPs das farmácias,
reduzindo dependências externas e acelerando a evolução de soluções orientadas por dados.

A primeira etapa (TAP, jun/2026) tinha foco exclusivo em dados financeiros e piloto de 20 lojas. O acordo
de Q3 ampliou esse recorte para **1.000 lojas** e **três domínios de dados** (finanças, pricing e
estoque), com um segundo ERP (Linx) e um painel de monitoramento completo previstos para o Q4.

## Objetivos

- Implantar a solução captadora (Captador + Orquestrador + Pipeline de Dados) em 1.000 lojas do ERP Alpha7.
- Capturar dados de finanças, pricing e estoque de forma própria, autônoma e auditável.
- Disponibilizar os dados financeiros no Radar Finanças; dados de pricing/estoque para produtos
  dependentes (ex.: Radar E-commerce).
- Reduzir a dependência de parceiros externos para captura e disponibilização de dados.
- Validar a arquitetura tecnológica e o modelo operacional para expansão futura (Linx, novos domínios,
  novos grupos econômicos).

## Critérios de sucesso

- Solução implantada e operacional nas 1.000 lojas Alpha7 até 11/09/2026.
- Dados de finanças, pricing e estoque capturados com sucesso a partir do ERP Alpha7.
- Dados processados e disponibilizados corretamente para o Radar Finanças (e demais produtos
  dependentes de pricing/estoque).
- Carga histórica inicial executada e validada pelas áreas responsáveis.
- Mecanismo de reprocessamento implementado e validado.
- Validação técnica da solução pelas equipes de Tecnologia e Dados.
- Aprovação dos resultados pelos patrocinadores do projeto.

*(Painel de monitoramento completo, correções via banco de dados, Linx e hackathon ficam para o Q4 — não
são critério de aceite do Q3.)*

## Investimento (2026)

**R$ 164 mil** (Engenharia de Dados R$108 mil + Elven R$56 mil), sem contar custo de Cloud
(~R$60 mil/mês na janela Q4/2026). Detalhamento em
[specs/005-rollout-1000-lojas](../specs/005-rollout-1000-lojas/spec.md#investimento-2026).

## Time e stakeholders

| Papel | Responsabilidade |
|---|---|
| Líder do projeto | Gabriel Costa |
| Patrocinador | Marcelo Dantas |
| Diretoria de Inovação | Patrocínio, direcionamento estratégico, acompanhamento dos resultados |
| Squad Finanças | Radar Finanças; permanece no Q4 para finalizar o captador |
| Squad Pricing | Apoia o captador até 11/09; depois retoma o produto de pricing |
| Squad de Dados | Engenharia de dados, modelagem DBT, pipeline |
| Elven | Infraestrutura AWS, consultoria e observabilidade |
| Operações (Anjo) | Acionamento e instalação nas lojas |
| Jurídico | Termo de aceite e credenciais com as lojas |
| Alpha7 / Linx | ERPs de origem dos dados (Alpha7 em Q3; Linx no Q4) |

## Componentes (ver specs)

| Componente | Spec |
|---|---|
| Captador (agente na loja) | [specs/001-captador](../specs/001-captador/spec.md) |
| Orquestrador (cérebro do projeto, autonomia sobre o Captador) | [specs/002-orquestrador](../specs/002-orquestrador/spec.md) |
| Arquitetura de ingestão (S3 → EventBridge → SQS → ETL) | [specs/003-arquitetura-ingestao-event-driven](../specs/003-arquitetura-ingestao-event-driven/spec.md) |
| Pipeline de dados (DBT, Radar Finanças) | [specs/004-pipeline-dados](../specs/004-pipeline-dados/spec.md) |
| Rollout e implantação (1.000 lojas) | [specs/005-rollout-1000-lojas](../specs/005-rollout-1000-lojas/spec.md) |
| Painel de controle (monitoramento e comando) | [specs/006-painel-de-controle](../specs/006-painel-de-controle/spec.md) |

## Fora do escopo

- Substituição integral da PlugPharma/Business Connect para toda a base de associados.
- Produto de pricing (clusterização, exportação, gestão de concorrentes) — workstream separado da squad
  de Pricing, que só apoia o captador até 11/09.
- Interfaces visuais locais para o associado; processamento em tempo real; ERPs além de Alpha7 (Linx
  fica para o Q4).
