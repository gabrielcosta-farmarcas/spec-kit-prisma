# Ata — Bate-papo | Farmarcas e Elven

**Data:** 14/07/2026
**Fonte:** Anotações do Gemini (transcrição automática da reunião), convertida de
`Bate-papo _ Farmarcas e Elven - 2026_07_14 14_58 GMT-03_00 - Anotações do Gemini.docx`.

**Convidados:** Wallison Lins da Silva Ferreira, janderson.silva@elven.works, Gabriel Costa,
thiago.cunha@elven.works, Edy Enumo, Kevin Vinícius de Freitas Fávaro, Anderson Sapucaia dos Santos.

> Gerado automaticamente por IA (Gemini) a partir da transcrição da reunião — sujeito aos avisos de
> revisão do próprio Gemini ("Revise as anotações do Gemini para checar se estão corretas").

## Resumo

A equipe definiu a arquitetura de comunicação direta com Amazon S3 e manteve o uso de WebSocket.

- **Arquitetura e comunicação WebSocket** — a infraestrutura centralizada em .NET e agentes em Go
  garante escalabilidade para milhares de lojas. O grupo manteve o WebSocket para permitir consultas
  imediatas sob demanda.
- **Upload direto Amazon S3** — foi decidido que agentes enviarão dados diretamente ao Amazon S3 via
  URLs pré-assinadas, reduzindo custos de tráfego e carga no backend.
- **Resiliência do sistema operacional** — verificações de saúde antes das consultas e lógica de espera
  evitam bloqueios. Atualizações automáticas de binários garantem a manutenção contínua das instâncias
  sem intervenção manual.

## Próximas etapas

- **[Edy Enumo, Wallison Lins da Silva Ferreira] Avaliar nova arquitetura** — Avaliar o impacto da
  alteração da arquitetura de envio dos dados, especificamente permitindo que o agente envie arquivos
  diretamente ao S3 e notifique o backend apenas com os metadados.
- **[Edy Enumo] Implementar conversão Parquet** — Implementar a estratégia de conversão dos dados para
  formato Parquet pelo agente antes do envio, visando otimizar a transferência e reduzir o volume de
  dados trafegados.
- **[Wallison Lins da Silva Ferreira, Edy Enumo] Rotacionar credenciais** — Definir e implementar um
  cronograma de atualização das credenciais da AWS, encapsulando-as dentro do binário do agente a cada
  90 dias para aumentar a segurança.
- **[O grupo] Resiliência WebSocket** — Implementar lógica de reconexão automática com tentativas
  programadas após falhas de conexão. Incluir exponential backoff para evitar sobrecarga na rede durante
  instabilidades.
- **[O grupo] Definir limite reconexão** — Estabelecer um teto máximo para o tempo de espera nas
  tentativas de reconexão automatizada. Limitar o tempo de espera a uma hora para garantir a
  regularização do serviço.
- **[O grupo] Health check banco** — Executar uma consulta simples de verificação antes de processar as
  queries principais. Garantir que o banco de dados esteja acessível antes de iniciar qualquer operação.
- **[O grupo] Identificar queries** — Inserir um comentário fixo em cada consulta executada para
  identificar a origem na Farmarcas. Automatizar essa concatenação no código para facilitar diagnósticos
  pelos administradores de banco de dados.
- **[Janderson Silva] Avaliar credenciais** — Avaliar se o uso de service account é adequado para a
  rotação de credenciais ou implementar uma alternativa para garantir a segurança no acesso ao S3.
- **[Edy Enumo] Adicionar checksum** — Incluir o checksum do arquivo enviado ao S3 nos metadados. O
  procedimento deve garantir a integridade do dado enviado.
- **[Wallison Lins da Silva Ferreira] Enviar URL assinada** — Incluir a URL assinada no payload da query
  criptografada. O envio garante a segurança na comunicação de dados.
- **[Wallison Lins da Silva Ferreira] Ajustar captador** — Configurar o captador para realizar o envio
  dos dados diretamente para o S3. A medida visa reduzir gargalos e falhas de comunicação.
- **[Kevin Vinícius de Freitas Fávaro] Melhorar health check** — Pesquisar e implementar melhorias no
  health check do banco de dados. Utilizar o comando `select 1` para verificar disponibilidade.
- **[Wallison Lins da Silva Ferreira] Rotacionar URL** — Configurar a rotação da URL assinada para cada 1
  hora. Definir o prazo de expiração das URLs para 3 horas.

## Detalhes

- **Início da reunião e status do Captador** — Wallison Lins da Silva Ferreira, Gabriel Costa e Edy Enumo
  iniciam a reunião para revisar a arquitetura do projeto. Edy Enumo relata dificuldades momentâneas de
  conexão (handshake) no agente "captador" devido a atualizações de criptografia e autenticação, sendo
  decidido seguir com a apresentação da arquitetura existente enquanto os problemas técnicos são
  analisados.
- **Arquitetura do backend e agente** — Edy Enumo descreve o sistema, centralizado em uma API .NET que
  gerencia a comunicação via WebSocket com um agente escrito em Go, responsável por executar consultas
  (queries) parametrizadas. O sistema utiliza um cron job para disparar as tarefas com distribuição de
  carga entre os agentes (lojas) para evitar sobrecarga simultânea.
- **Escalabilidade e distribuição de carga** — Janderson Silva questiona como o backend lida com a
  escala horizontal (ex.: 500 lojas por máquina). Edy Enumo explica que uma máquina consegue suportar até
  2.000 lojas com 50 queries simultâneas e propõe a estratégia de dividir os CNPJs entre as instâncias do
  backend conforme necessário, mantendo o controle centralizado.
- **Orquestração de agendamentos** — Wallison Lins da Silva Ferreira menciona a utilização da biblioteca
  Quartz para gerenciar o agendamento (scheduler) no banco de dados, garantindo que execuções não sejam
  duplicadas. Gabriel Costa discute a lógica de escalonamento horizontal, esclarecendo que o cron fica no
  banco de dados e não na memória da aplicação, garantindo que instâncias diferentes (A, B, C) executem
  suas tarefas de forma coordenada.
- **Execução de consultas e agrupamento** — Edy Enumo esclarece que o cron job dispara um loop que
  distribui a carga de execução entre as lojas. Wallison Lins da Silva Ferreira aborda uma mudança na
  estratégia para atender a equipe de dados: serão 23 consultas específicas sem joins, onde o backend
  controlará a execução por loja para evitar o processamento excessivo de 800 consultas simultâneas.
- **Gestão de volume de dados** — Janderson Silva questiona como monitorar gargalos de rede em lojas com
  conexões instáveis. Edy Enumo e Wallison Lins da Silva Ferreira explicam que a estratégia envolve
  quebrar as consultas (ex.: extração dia a dia) para manter o volume de dados trafegado em níveis
  baixos, evitando estouro de banda.
- **Otimização de transmissão de dados** — Janderson Silva sugere a conversão dos dados para formatos
  binários (Parquet ou gRPC) no agente, permitindo streaming e menor consumo de banda. Wallison Lins da
  Silva Ferreira concorda com a eficácia do Parquet, que pode reduzir o tamanho do arquivo em até 10
  vezes comparado ao JSON, auxiliando tanto no armazenamento quanto na transferência.
- **Riscos de performance e bloqueios** — Wallison Lins da Silva Ferreira e Gabriel Costa discutem a
  necessidade de fatiar as consultas para evitar o travamento dos bancos de dados das farmácias. O grupo
  reforça que, ao extrair grandes volumes (ex.: um ano de dados), a consulta deve ser segmentada para não
  impactar a operação local das lojas.
- **Proposta de arquitetura direta para S3** — Kevin Vinícius de Freitas Fávaro propõe que o agente
  ("captador") envie os dados diretamente para o Amazon S3, em vez de retornar tudo para o backend. Essa
  mudança eliminaria o tráfego de rede desnecessário e o gargalo de processamento no backend, mantendo a
  autonomia do agente.
- **Viabilidade da comunicação com S3** — Edy Enumo e Kevin Vinícius de Freitas Fávaro discutem a
  logística dessa mudança, incluindo a necessidade de liberar portas de comunicação nas lojas. Concluem
  que a arquitetura direta seria mais veloz, reduzindo custos na AWS e eliminando pontos de falha na
  transmissão.
- **Segurança e credenciais AWS** — Janderson Silva valida a ideia da comunicação direta, sugerindo que
  o agente em Go tenha as credenciais da AWS encapsuladas dentro do binário compilado. Isso garante
  segurança, evitando exposição de chaves, com a rotação de credenciais ocorrendo através da atualização
  da versão do agente (patch version) a cada 90 dias, conforme proposto por Wallison Lins da Silva
  Ferreira.
- **Integridade e auditoria de dados** — Gabriel Costa levanta preocupações sobre como garantir que o
  dado enviado ao S3 está correto e não corrompido, e como saber se o envio foi bem-sucedido. Wallison
  Lins da Silva Ferreira explica que o uso do Amazon S3 permite gatilhos (triggers) com EventBridge/SNS
  para confirmar o upload e iniciar processos subsequentes, como filas SQS.
- **Controle de estado e metadados** — Wallison Lins da Silva Ferreira ressalta que o backend precisa
  manter o controle do último registro processado para futuras consultas incrementais. Edy Enumo sugere
  que o agente ordene os dados antes do envio e que o cabeçalho com metadados seja retornado ao backend
  apenas após a confirmação do sucesso do upload no S3.
- **Manutenção do fluxo de controle** — Kevin Vinícius de Freitas Fávaro reforça que a comunicação via
  WebSocket pode ser mantida para controle (status, comandos), enquanto a transferência pesada de
  arquivos ocorre diretamente via S3. O grupo concorda que essa abordagem permite tratar erros de upload
  e de consulta de forma granular.
- **Necessidade de visibilidade** — Gabriel Costa reitera que o objetivo principal da aplicação é ser a
  fonte da verdade, permitindo saber com certeza se o dado chegou ou não na farmácia e no S3,
  independentemente de processos de ETL posteriores.
- **Debate sobre WebSocket vs. Long Polling** — Janderson Silva sugere a possibilidade de usar "Long
  Polling" em vez de WebSockets, citando a resiliência do Kafka. Argumenta que WebSockets exigem
  conexões constantes e servidores mais robustos, enquanto o polling (coração do agente) poderia ser
  mais eficiente em casos de queda de internet.
- **Análise de custos e escalabilidade** — Wallison Lins da Silva Ferreira e Janderson Silva discutem que
  a remoção do WebSocket tornaria a aplicação "stateless" (sem estado), permitindo balanceadores de carga
  padrão (Round Robin) e máquinas menores. No entanto, o agente teria que ser modificado para verificar
  tarefas disponíveis periodicamente em vez de ser acionado pelo servidor.
- **Decisão sobre manutenção do WebSocket** — Kevin Vinícius de Freitas Fávaro defende a manutenção do
  WebSocket devido à necessidade de execução instantânea de consultas sob demanda. Gabriel Costa e o
  restante do grupo concordam, reconhecendo que, embora o polling seja eficiente, a capacidade do
  WebSocket de disparar consultas imediatas é um requisito valioso para o projeto.
- **Resiliência e reinicialização** — Gabriel Costa questiona o comportamento após quedas de energia.
  Edy Enumo e Wallison Lins da Silva Ferreira garantem que o agente é instalado como um serviço do
  Windows com configuração de reinicialização automática (auto-start), garantindo a reconexão sem
  intervenção manual nas lojas.
- **Desafios de instalação e firewall** — Edy Enumo relata experiências anteriores com instalações em
  centenas de máquinas, apontando que bloqueios de firewall são raros e solucionáveis via script de
  instalação (o instalador configura as exceções de porta). Kevin Vinícius de Freitas Fávaro sugere
  automatizar essa configuração via script (bat) durante o setup.
- **Resiliência do código e backoff** — Kevin Vinícius de Freitas Fávaro alerta sobre a necessidade de
  lógica de reconexão no código do agente para lidar com túneis de WebSocket rompidos. O grupo verifica
  que já existe uma implementação de "exponential backoff" (multiplicando o tempo de espera por dois) no
  código, conforme identificado por Janderson Silva.
- **Monitoramento e limites de retentativa** — O grupo concorda em implementar um limite máximo para o
  tempo de espera no backoff (sugerido em uma hora) para evitar períodos excessivamente longos sem
  tentativa de conexão. Janderson Silva sugere a implementação de diagnósticos via HTTP para reportar
  falhas quando a taxa de erro for alta.
- **Conclusão sobre performance** — Wallison Lins da Silva Ferreira encerra a discussão sobre
  resiliência, destacando que a latência para consultas do dia é de milissegundos. Edy Enumo confirma
  que a execução está rápida e que bugs de processamento (como o status sendo alterado antes da
  gravação) já foram corrigidos.
- **Gestão de bloqueios e timeouts em banco de dados** — Janderson Silva recomenda a execução de queries
  de análise para identificar sessões ou queries travadas no banco de dados, prevenindo gargalos
  operacionais. Kevin Vinícius de Freitas Fávaro aponta que o timeout na conexão pode ajudar, mas
  ressalta o risco de a query continuar consumindo recursos se o banco mantiver a conexão bloqueada,
  destacando a necessidade de manutenção preventiva do banco (00:59:08).
- **Execução de health check do banco de dados** — Wallison Lins da Silva Ferreira e Kevin Vinícius de
  Freitas Fávaro discutem a viabilidade de realizar um `select 1` para verificar a saúde do banco de
  dados antes da execução de queries. O objetivo é garantir a conectividade e diagnosticar tabelas
  fragmentadas ou bloqueadas sem a necessidade de permissões avançadas de escrita, otimizando a
  resiliência do sistema no captador (01:01:10).
- **Otimização de diagnóstico e prevenção de bloqueios** — Gabriel Costa, Wallison Lins da Silva Ferreira
  e Kevin Vinícius de Freitas Fávaro concordam que implementar um health check antes da execução de
  queries evita sobrecarga e conflitos, especialmente se um sistema terceirizado já estiver travando o
  banco. O grupo decide que o captador reutilizará a conexão existente para realizar a validação,
  minimizando custos de processamento e latência (01:03:08).
- **Validação de queries com consultas de diagnóstico** — Kevin Vinícius de Freitas Fávaro propõe
  utilizar queries de "top zero" ou "limit zero" para validar a integridade da query antes da execução
  completa, fornecendo feedback rápido ao usuário. Wallison Lins da Silva Ferreira reforça a necessidade
  de configurar timeouts específicos por tipo de consulta, como vendas, para garantir maior eficiência
  operacional (01:05:27).
- **Identificação de queries com comentários** — Edy Enumo e Kevin Vinícius de Freitas Fávaro sugerem
  adicionar comentários no início das queries para identificar a origem (farmácias) e a versão do
  sistema. Essa prática facilita o diagnóstico por parte dos DBAs e a comunicação rápida caso ocorram
  falhas, sem a necessidade de criar templates complexos para cada envio (01:07:21).
- **Integração com AWS S3 e upload direto** — Wallison Lins da Silva Ferreira, Janderson Silva e Edy
  Enumo discutem a mudança da carga do integrador para que o captador envie dados diretamente para o
  S3. Janderson Silva orienta sobre o uso da biblioteca oficial da AWS para o upload e sugere o uso de
  service accounts para garantir segurança e possibilitar a rotação de credenciais (01:08:54).
- **Gerenciamento de credenciais e segurança** — Janderson Silva explica as opções de autenticação via
  service accounts ou usuários, com as credenciais sendo injetadas durante o build da aplicação.
  Wallison Lins da Silva Ferreira menciona a utilização de Secrets da AWS, enquanto Janderson Silva
  reforça que o uso de código compilado em Golang oferece um nível de proteção, dado que as credenciais
  possuem permissões restritas apenas para upload em buckets específicos (01:11:18).
- **Organização de bucket S3 e roteamento de dados** — O grupo define que será utilizado um único bucket
  no S3 para todas as farmácias, com organização via diretórios. Wallison Lins da Silva Ferreira,
  Janderson Silva e Uelinton de Araújo Martins discutem a concatenação da URL no captador para assegurar
  que os dados sejam enviados para o caminho correto sem a necessidade de atualizações constantes no
  código (01:13:46).
- **Uso de URLs pré-assinadas para upload** — Uelinton de Araújo Martins sugere o uso de URLs
  pré-assinadas da AWS para eliminar a necessidade de credenciais estáticas no agente. Embora Edy Enumo e
  Janderson Silva levantem preocupações iniciais sobre o custo de processamento para gerar essas URLs, o
  grupo concorda que esta é uma alternativa mais segura e viável para garantir a integridade dos
  uploads (01:15:40).
- **Segurança e continuidade na atualização de agentes** — Gabriel Costa enfatiza a necessidade de
  evitar a atualização manual em 1.000 lojas caso ocorra uma falha. Wallison Lins da Silva Ferreira e
  Gabriel Costa concluem que o uso de URLs assinadas reduz pontos de falha e permite que a aplicação seja
  atualizada de forma autônoma apenas quando estritamente necessário (01:16:58).
- **Estratégia de rotação de URLs pré-assinadas** — O grupo debate a expiração das URLs assinadas. Kevin
  Vinícius de Freitas Fávaro e Gabriel Costa propõem que, para maior segurança, seja gerada uma nova URL
  com tempo de expiração curto (renovação a cada hora, expiração em três horas), minimizando o risco de
  uso indevido (01:18:54).
- **Considerações de segurança (Zero Trust)** — Janderson Silva expressa cautela em relação a ambientes
  não confiáveis (Zero Trust), alertando sobre o risco de captura de URLs em servidores infectados.
  Janderson Silva e Wallison Lins da Silva Ferreira discutem a criptografia dos dados de conexão dentro
  do payload como uma camada adicional de proteção (01:20:42).
- **Criptografia de payloads e credenciais** — O grupo decide manter o envio de credenciais de conexão
  dentro do payload, desde que criptografadas. Edy Enumo confirma que a chave de descriptografia já
  existe no binário, garantindo segurança mesmo em tráfego de rede, e Gabriel Costa reforça que essa
  abordagem traz autonomia ao captador (01:23:01).
- **Gestão de risco e renovação de URLs** — Gabriel Costa, Wallison Lins da Silva Ferreira e Edy Enumo
  refinam a estratégia de URL assinada, decidindo pela renovação a cada hora para evitar complexidade
  operacional e garantir que todas as lojas operem com uma assinatura válida, reduzindo a carga no
  backend (01:25:10) (01:27:06).
- **Estratégias de atualização do agente** — Janderson Silva explica a estratégia de autoatualização dos
  agentes, que envolve um processo mestre que spawna um subagente temporário para realizar o download e
  a substituição do binário principal fora do horário comercial, garantindo que a aplicação se mantenha
  atualizada (01:28:08) (01:30:41).
- **Execução de subagentes e atualização** — Edy Enumo e Janderson Silva detalham o processo de
  atualização utilizando subagentes criados em tempo real a partir do agente principal. Kevin Vinícius
  de Freitas Fávaro compara essa abordagem com sistemas que utilizam processos separados para gerenciar
  ações independentes, incluindo a interrupção e reinício do executável principal (01:32:02).
- **Rotinas de verificação de atualização** — Kevin Vinícius de Freitas Fávaro sugere uma abordagem
  híbrida para atualizações: um gatilho instantâneo via WebSocket e uma rotina agendada (por exemplo, à
  meia-noite) para garantir a consistência caso a comunicação falhe. Janderson Silva pontua a necessidade
  de adaptar esse processo ao horário de funcionamento das farmácias (01:33:46).
- **Janelas de manutenção e atualização** — Edy Enumo, Wallison Lins da Silva Ferreira e Kevin Vinícius
  de Freitas Fávaro discutem a viabilidade de realizar atualizações durante o horário de funcionamento
  das farmácias, dado que o arquivo possui aproximadamente 20MB. Eles concordam que a melhor prática é
  agendar ou realizar o procedimento no início da operação para evitar impactos na venda (01:35:42).
- **Status do projeto e eficiência** — O grupo celebra a estrutura do projeto e as decisões tomadas para
  eliminar dependências como o Kafka, focando em escalabilidade e redução de custos. Wallison Lins da
  Silva Ferreira agradece a contribuição de todos e enfatiza que a solução alcançada mantém a resiliência
  com eficiência (01:37:24).
- **Otimização de custos de tráfego de dados** — Uelinton de Araújo Martins, Kevin Vinícius de Freitas
  Fávaro e Wallison Lins da Silva Ferreira discutem como a mudança para o upload direto ao S3 pelo
  captador reduz a carga do integrador e os custos de rede associados ao tráfego de dados na AWS,
  evitando gargalos de processamento (01:39:17) (01:41:01).
- **Integridade dos dados e upload** — Uelinton de Araújo Martins sugere a inclusão de checksums nos
  metadados do arquivo enviado ao S3 para garantir a integridade dos dados. Wallison Lins da Silva
  Ferreira confirma que essa implementação será incluída na tarefa de envio de dados, mantendo a robustez
  do sistema (01:41:54).
- **Escalabilidade e rate limits** — Wallison Lins da Silva Ferreira, Edy Enumo e Kevin Vinícius de
  Freitas Fávaro analisam os limites de requisições da AWS (3.500 PUTs/segundo), concluindo que a
  arquitetura atual suporta o volume esperado de queries simultâneas, mantendo a operação real-time
  viável (01:44:04) (01:45:42).
- **Flexibilidade de cron jobs** — Edy Enumo, Wallison Lins da Silva Ferreira e Kevin Vinícius de Freitas
  Fávaro debatem as limitações do Cron em termos de flexibilidade para intervalos complexos. Eles
  concordam que, embora o Cron tenha restrições, ele é suficiente para a necessidade atual do
  projeto (01:46:31) (01:47:55).
- **Recapitulação das decisões técnicas** — Wallison Lins da Silva Ferreira resume as decisões finais:
  envio de URL assinada no payload da query, ajuste do captador para upload direto no S3, implementação
  de health check (`select 1`) antes da execução, e rotação da URL assinada (renovação a cada 1h,
  expiração em 3h) (01:48:18).
- **Finalização de parâmetros de execução e logs** — O grupo discute a estrutura final do payload,
  optando por criptografar as credenciais, mas mantendo logs em modo debug. Wallison Lins da Silva
  Ferreira reitera os pontos de ajuste no captador e a importância de manter a simplicidade para garantir
  a estabilidade do sistema em produção (01:50:31) (01:52:09).
- **Avaliação de performance e uso de ferramentas** — Os participantes expressam confiança no projeto,
  destacando a economia de orçamento alcançada em relação ao plano original. Edy Enumo comenta sobre o
  uso de IAs para gerar planos de execução, facilitando a prototipagem rápida e o desenvolvimento
  técnico (01:52:59) (01:54:34).
- **Encerramento da reunião** — O grupo finaliza a discussão, mencionando o uso de ferramentas de suporte
  ao desenvolvimento e reforçando que o progresso alcançado justifica o investimento de tempo e recursos
  da equipe (01:55:19) (01:56:29).
