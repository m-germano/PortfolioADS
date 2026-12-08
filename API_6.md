# API 6 - Synapse

<p align="center">
  <strong>6º Semestre • 2026-2</strong><br>
  Plataforma inteligente para definição e simulação de regras de comissionamento por texto e voz<br>
  Papel exercido no Scrum: <strong>Desenvolvedor</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Projeto%20Acad%C3%AAmico-Fatec%20SJC-blue?style=for-the-badge" alt="Projeto Acadêmico Fatec SJC">
  <img src="https://img.shields.io/badge/Tipo-Plataforma%20Web-informational?style=for-the-badge" alt="Plataforma Web">
  <img src="https://img.shields.io/badge/Papel-Desenvolvedor-orange?style=for-the-badge" alt="Desenvolvedor">
  <img src="https://img.shields.io/badge/Foco-IA%20e%20Simula%C3%A7%C3%A3o-success?style=for-the-badge" alt="Inteligência artificial e simulação">
</p>

---

<a id="atalhos"></a>

<br>

## 📌 Atalhos

- [Identificação do projeto](#identificacao-do-projeto)
- [🏢 Parceiro do projeto](#parceiro-do-projeto)
- [❗ Problema](#problema)
- [✅ Solução](#solucao)
- [📅 Cronograma e entregas](#cronograma-e-entregas)
- [🔗 Link do repositório Git](#link-do-repositorio-git)
- [🖥️ Preview da aplicação](#preview-da-aplicacao)
- [🛠️ Tecnologias utilizadas](#tecnologias-utilizadas)
- [👨‍💻 Contribuições pessoais](#contribuicoes-pessoais)
- [🧠 Hard skills](#hard-skills)
- [🤝 Soft skills](#soft-skills)
- [📚 Aprendizados](#aprendizados)

---

<a id="identificacao-do-projeto"></a>

<br>

## Identificação do projeto

| Item | Descrição |
|---|---|
| Semestre do curso | 6º semestre |
| Ano e semestre | 2026-2 |
| Nome do projeto | Synapse |
| Tipo de sistema | Plataforma web com inteligência artificial (IA) e processamento assíncrono |
| Papel no Scrum | Desenvolvedor |
| Atuação técnica | Fullstack: frontend, backend, dados e integração entre serviços |
| Equipe | Titus System |
| Público-alvo | Profissionais de recursos humanos, gestores e auditores |
| Situação do projeto | Concluído em 22/11/2026, com o encerramento da terceira sprint; apresentação na Feira de Soluções prevista para 03/12/2026 |

---

<a id="parceiro-do-projeto"></a>

<br>

## 🏢 Parceiro do projeto

| Item | Descrição |
|---|---|
| Parceiro | [Dom Rock](https://www.domrock.net/) |
| Pontos focais | Luiz Otavio e Andre Almeida |
| Contexto do desafio | Estruturação de regras de negócio, simulação financeira e rastreabilidade das decisões |
| Parceiro acadêmico | Fatec São José dos Campos - Prof. Jessen Vidal |

---

<a id="problema"></a>

<br>

## ❗ Problema

As regras de negócio de uma empresa mudam com o lançamento de produtos, a revisão de preços, os acordos comerciais e as campanhas de comissionamento. Quando essas regras permanecem dispersas ou dependem do conhecimento de pessoas específicas, aumentam as dificuldades para preservar o histórico, evitar conflitos e compreender o efeito de uma alteração.

O desafio da Dom Rock foi estruturar esse conhecimento e permitir que novas regras fossem definidas de maneira acessível, inclusive por voz. Além de interpretar a solicitação, a solução precisava avaliar seu impacto financeiro antes da aplicação, comparar os resultados com o cenário atual da empresa e oferecer recursos de rastreabilidade e revisão.

No Synapse, trabalhamos com regras de **comissionamento associadas a metas de vendas**. Esse recorte exige atenção aos parâmetros da regra, ao período analisado, aos dados históricos e à diferença entre uma sugestão produzida por inteligência artificial e um resultado financeiro calculado sobre os dados.

---

<a id="solucao"></a>

<br>

## ✅ Solução

Desenvolvemos o **Synapse**, uma plataforma web que recebe propostas de regras de comissionamento por texto ou voz, estrutura seus parâmetros e simula seus efeitos financeiros. O usuário acompanha o processamento, revisa as informações da regra e consulta o resultado em comparação com o **baseline**, que representa o cenário de referência da empresa.

A solução utiliza inteligência artificial para interpretar a solicitação e gerar o código da regra. Esse código é executado em um ambiente isolado, sobre as bases utilizadas na simulação. Os cálculos financeiros são realizados de forma determinística pelo processamento da aplicação, enquanto o modelo de linguagem apoia a interpretação e a geração da lógica.

O escopo contempla identificação de conflitos, correção da proposta, avaliação de viabilidade e sugestão de adaptações. A preservação de versões, artefatos e resultados integra o acompanhamento do processamento. Os recursos de auditoria e transparência integram a terceira sprint, concluída em 22/11/2026.

### Funcionalidades e escopo do projeto

A relação a seguir reúne os recursos do projeto concluído. O cronograma registra o encerramento das três sprints e a apresentação na Feira de Soluções, ainda programada.

- Autenticação e controle de acesso com Keycloak.
- Entrada de regras de negócio por texto ou gravação de voz.
- Transcrição do áudio em português e extração estruturada dos parâmetros.
- Validação da regra e apresentação de conflitos para correção pelo usuário.
- Geração assistida de código Python para a simulação.
- Execução do código em containers isolados, com controle de recursos e tempo.
- Comparação do comissionamento simulado com o baseline e o orçamento.
- Sugestão de adaptação da regra e de meta de vendas conforme o resultado.
- Acompanhamento do progresso do processamento na interface.
- Histórico de regras, versões e resultados das simulações.
- Relatório de resultados com filtros e detalhamento dos valores.
- Registro de transições, decisões e artefatos para rastreabilidade.

### Arquitetura e integração

API (Application Programming Interface, interface de programação de aplicações) designa o componente que disponibiliza as operações do sistema. REST (Representational State Transfer, transferência de estado representacional) é o estilo arquitetural utilizado para organizar o acesso a seus recursos.

Organizamos o projeto em um monorepositório com quatro componentes principais:

| Componente | Tecnologias principais | Responsabilidade |
|---|---|---|
| Frontend | Vue 3, TypeScript, Vite e Pinia | Entrada da regra, correção, acompanhamento do processamento, histórico e resultados |
| API | Java 21 e Spring Boot | Endpoints REST, autenticação, submissões, estado das simulações, eventos SSE e persistência |
| Codegen | Python, LangGraph e Gemini | Extração da regra, validação, geração de código e condução do fluxo de adaptação |
| Worker | Python, RabbitMQ e Docker | Execução isolada do código, cálculo dos resultados e verificação de viabilidade |

A API, o Codegen e o Worker trocam eventos por **RabbitMQ**. Os eventos transportam referências aos artefatos, e o **PostgreSQL** mantém os dados e o histórico necessários ao processamento. O frontend utiliza **REST** para operações e consultas e **Server-Sent Events (SSE, eventos enviados pelo servidor)** para receber atualizações do andamento da simulação.

Essa separação permite acompanhar tarefas que demandam mais tempo sem bloquear a requisição de submissão durante todo o cálculo. O canal SSE mantém uma conexão HTTP (Hypertext Transfer Protocol, protocolo de transferência de hipertexto) aberta para transmitir as atualizações. Também delimita as responsabilidades: a API controla o ciclo da simulação, o Codegen produz a lógica assistida por IA e o Worker executa e avalia o resultado.

---

<a id="cronograma-e-entregas"></a>

<br>

## 📅 Cronograma e entregas

Situação atualizada até **22/11/2026**, data de conclusão do projeto e da terceira sprint. A apresentação na Feira de Soluções permanece programada para **03/12/2026**.

| Etapa | Data | Foco da entrega | Situação |
|---|---|---|---|
| Kick-off | 26/08/2026 | Entendimento do desafio e alinhamento com a Dom Rock | Concluído |
| Sprint 1 | 27/09/2026 | Entrada por texto, simulação de viabilidade e histórico dos resultados | Concluída |
| Sprint 2 | 25/10/2026 | Entrada por voz e assistência para adaptação das regras | Concluída |
| Sprint 3 | 22/11/2026 | Auditoria, transparência e validação dos parâmetros | Concluída |
| Feira de Soluções | 03/12/2026 | Apresentação pública do projeto concluído | Programada |

### Documentação das sprints

- [Sprint 1](https://github.com/Titus-System/synapse/blob/main/sprints/sprint-1.md)
- [Sprint 2](https://github.com/Titus-System/synapse/blob/main/sprints/sprint-2.md)
- [Sprint 3](https://github.com/Titus-System/synapse/blob/main/sprints/sprint-3.md)

---

<a id="link-do-repositorio-git"></a>

<br>

## 🔗 Link do repositório Git

- [Repositório principal do Synapse](https://github.com/Titus-System/synapse)
- [Frontend](https://github.com/Titus-System/synapse/tree/main/frontend)
- [API](https://github.com/Titus-System/synapse/tree/main/api)
- [Codegen](https://github.com/Titus-System/synapse/tree/main/codegen)
- [Worker](https://github.com/Titus-System/synapse/tree/main/worker)
- [Contratos entre componentes](https://github.com/Titus-System/synapse/tree/main/contracts)

---

<a id="preview-da-aplicacao"></a>

<br>

## 🖥️ Preview da aplicação

### Sprint 1 — entrada por texto e simulação

https://github.com/user-attachments/assets/4031c0ad-1c23-4672-8da4-0ac0ffbc73ed

### Sprint 2 — entrada por voz e adaptação de regras

https://github.com/user-attachments/assets/5c50876b-64d8-44c6-9050-4d9dfb758745

---

<a id="tecnologias-utilizadas"></a>

<br>

## 🛠️ Tecnologias utilizadas

JDBC (Java Database Connectivity, conectividade Java com bancos de dados) permite o acesso da aplicação Java ao banco. AMQP (Advanced Message Queuing Protocol, protocolo avançado de enfileiramento de mensagens) é utilizado na troca de mensagens entre serviços. JWT (JSON Web Token) é um formato de token utilizado na autenticação. JSON (JavaScript Object Notation, notação de objetos JavaScript) é um formato de representação e troca de dados; JSON Schema define regras para validar sua estrutura. OAuth 2.0 é um framework de autorização, e OpenID Connect acrescenta uma camada de autenticação.

HTML (HyperText Markup Language, linguagem de marcação de hipertexto) estrutura o conteúdo das páginas; CSS (Cascading Style Sheets, folhas de estilo em cascata) define sua apresentação visual. SQL (Structured Query Language, linguagem de consulta estruturada) é utilizada para consultar e manipular dados em bancos relacionais.

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vuejs/vuejs-original.svg" width="48" height="48" alt="Vue.js" title="Vue.js">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="48" height="48" alt="TypeScript" title="TypeScript">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" width="48" height="48" alt="Java" title="Java">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/spring/spring-original.svg" width="48" height="48" alt="Spring Boot" title="Spring Boot">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="48" height="48" alt="Python" title="Python">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="48" height="48" alt="PostgreSQL" title="PostgreSQL">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rabbitmq/rabbitmq-original.svg" width="48" height="48" alt="RabbitMQ" title="RabbitMQ">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="48" height="48" alt="Docker" title="Docker">
</p>

| Área | Tecnologias | Aplicação no projeto |
|---|---|---|
| Frontend | Vue 3, TypeScript, Vite e Vue Router | Componentes, telas, navegação e integração com os serviços |
| Estado e apresentação | Pinia e Tailwind CSS | Estado compartilhado, acompanhamento da simulação e estilização |
| API principal | Java 21, Spring Boot, Spring Security e JDBC | Endpoints, autenticação, regras de negócio e acesso aos dados |
| Banco de dados | PostgreSQL e Liquibase | Persistência, histórico, artefatos e evolução do esquema |
| Serviços Python | Python 3.12, SQLAlchemy, asyncpg e Pydantic | Processamento assíncrono, acesso aos dados e validação de estruturas |
| Inteligência artificial | LangGraph, LangChain e Google Gemini | Orquestração do processamento, extração de parâmetros e geração de código |
| Entrada por voz | MediaRecorder e Deepgram | Captura do áudio no navegador e transcrição em português |
| Mensageria | RabbitMQ, Spring AMQP e aio-pika | Troca de eventos e coordenação do processamento entre serviços |
| Atualizações da interface | REST e SSE | Operações do usuário e acompanhamento do andamento da simulação |
| Autenticação | Keycloak, OAuth 2.0, OpenID Connect e JWT | Login, sessão e acesso autenticado à API |
| Execução isolada | Docker e containers efêmeros | Execução controlada do código Python gerado pela IA |
| Contratos | OpenAPI e JSON Schema | Definição e validação das interfaces HTTP, eventos e dados compartilhados |
| Observabilidade | FastAPI, Prometheus, OpenTelemetry e Grafana Alloy | Endpoints operacionais, métricas, logs e coleta de telemetria |
| Testes | Vitest, Vue Test Utils, Pytest, Spring Boot Test e Testcontainers | Verificação de componentes, serviços, integrações e contratos |
| Qualidade e colaboração | ESLint, Oxlint, Ruff, mypy, Bandit, Git e GitHub | Análise de código, tipagem, versionamento e integração do trabalho da equipe |

---

<a id="contribuicoes-pessoais"></a>

<br>

## 👨‍💻 Contribuições pessoais

Atuei como **desenvolvedor fullstack**, participando da implementação e integração das funcionalidades do Synapse. Minha atuação conectou a experiência do usuário no frontend às regras de negócio, à persistência dos dados e ao processamento realizado pelos serviços do backend.

No frontend, trabalhei com **Vue 3 e TypeScript** na construção e integração das telas de entrada de regras, acompanhamento da simulação e consulta aos resultados. Também contribuí com o tratamento de estados de carregamento, erros e atualizações do processamento, buscando apresentar ao usuário informações coerentes com a etapa em que sua solicitação se encontra.

No backend, participei do desenvolvimento e dos ajustes dos fluxos em **Java e Spring Boot**, incluindo endpoints, validações, consultas e integração com o **PostgreSQL**. Essa atuação envolveu manter consistência entre os dados enviados pela interface, as regras armazenadas e as respostas disponibilizadas para acompanhamento e histórico.

Na integração com os serviços em **Python**, contribuí para conectar a entrada da regra ao processamento assistido por inteligência artificial e à execução da simulação. O trabalho com **RabbitMQ** e os contratos compartilhados exigiu atenção aos formatos das mensagens, aos identificadores e às mudanças de estado, para que as etapas sejam acompanhadas corretamente pela aplicação.

Também participei da integração dos recursos de voz e da apresentação dos parâmetros extraídos, considerando a necessidade de revisão e correção pelo usuário. Nos resultados, trabalhei com a disponibilização das informações calculadas pelos serviços, preservando a distinção entre a interpretação realizada pela IA e os valores produzidos pela simulação.

Ao longo das sprints, colaborei na validação dos fluxos completos, na investigação de problemas de integração e nos ajustes necessários às entregas. Os principais artefatos da minha atuação incluem componentes de interface, endpoints, regras de validação, consultas, integração de eventos e correções no fluxo entre submissão, processamento, histórico e resultado.

---

<a id="hard-skills"></a>

<br>

## 🧠 Hard skills

<details>
  <summary><strong>Clique para visualizar as hard skills desenvolvidas no projeto</strong></summary>

<br>

| Hard skill | Nível de proficiência | Evidência no projeto |
|---|---|---|
| Vue 3 e TypeScript | Sei fazer com autonomia | Desenvolvimento e integração de telas e componentes da aplicação |
| HTML, CSS e Tailwind CSS | Sei fazer com autonomia | Organização visual dos formulários, estados e resultados |
| Pinia e gerenciamento de estado | Sei fazer com autonomia | Acompanhamento das informações da sessão e das simulações |
| Java e Spring Boot | Sei fazer com autonomia | Endpoints, validações e integração das regras de negócio |
| Python | Sei fazer com autonomia | Integração com os serviços de processamento e simulação |
| SQL e PostgreSQL | Sei fazer com autonomia | Consultas, persistência e recuperação do histórico |
| Integração REST e SSE | Sei fazer com autonomia | Envio das operações e atualização do progresso na interface |
| RabbitMQ e processamento assíncrono | Sei fazer com autonomia | Integração do fluxo de eventos e acompanhamento das etapas |
| JSON Schema e contratos de dados | Sei fazer com autonomia | Alinhamento de estruturas entre frontend, API e serviços Python |
| Autenticação e controle de acesso | Sei fazer com autonomia | Integração da sessão com os fluxos protegidos da aplicação |
| Integração com inteligência artificial | Sei fazer com autonomia | Conexão entre entrada da regra, processamento e apresentação dos resultados |
| LangGraph | Faço com ajuda | Acompanhamento e integração das etapas do fluxo assistido por IA |
| Docker | Sei fazer com autonomia | Uso do ambiente em containers e apoio à validação das integrações |
| Testes e depuração | Sei fazer com autonomia | Verificação de fluxos e investigação de falhas entre componentes |
| Observabilidade | Faço com ajuda | Uso de logs e informações de execução para acompanhar o processamento |
| Git e GitHub | Sei fazer com autonomia | Versionamento e colaboração durante as sprints |

</details>

---

<a id="soft-skills"></a>

<br>

## 🤝 Soft skills

<details>
  <summary><strong>Clique para visualizar as soft skills desenvolvidas no projeto</strong></summary>

<br>

| Soft skill | Situação específica e atuação pessoal |
|---|---|
| Pensamento analítico | Ao integrar a entrada da regra e a consulta ao resultado, precisei distinguir a interpretação feita pela IA do cálculo executado na simulação. Relacionei os parâmetros apresentados na interface às etapas de processamento, mantendo essa separação ao disponibilizar os valores calculados e a comparação com o baseline. |
| Comunicação técnica | O acompanhamento da simulação dependia de eventos trocados entre API, Codegen e Worker. Alinhei com os integrantes responsáveis por esses componentes os formatos das mensagens, os identificadores e as mudanças de estado, para relacionar as atualizações recebidas à solicitação exibida na interface. |
| Colaboração | Na entrada de regras por voz, o trabalho envolvia captura e transcrição do áudio, extração dos parâmetros e apresentação para revisão. Participei da integração dessas etapas com a equipe, conectando o retorno dos serviços à interface em que o usuário podia conferir e corrigir as informações. |
| Resolução de problemas | Na investigação de falhas entre a submissão da regra e o retorno da simulação, acompanhei o caminho da solicitação pela API e pelos eventos de processamento. Conferi identificadores, formatos das mensagens e estados retornados para localizar a etapa que precisava de ajuste e relacioná-la ao comportamento da tela. |
| Pensamento crítico | Na apresentação dos parâmetros extraídos de texto ou voz, considerei que a interpretação da IA precisava de conferência. Contribuí com a revisão e a correção pelo usuário e preservei a distinção entre os parâmetros interpretados e os resultados calculados, sem tratar a sugestão do modelo como uma regra já validada. |
| Adaptabilidade | A integração da simulação atravessava telas em Vue e TypeScript, endpoints em Java e serviços Python. Transitei entre essas partes ao conectar a submissão, o acompanhamento e o resultado, adaptando-me às tecnologias de cada componente para compreender como uma alteração afetava as demais etapas. |
| Organização | A tela de acompanhamento dependia tanto dos retornos da API quanto das atualizações do processamento assíncrono. Acompanhei essas dependências durante as sprints e organizei minhas tarefas entre submissão, progresso, histórico e resultado, para integrar as partes ao fluxo completo da simulação. |
| Responsabilidade | Ao disponibilizar o histórico e os resultados, precisei manter a relação entre a regra submetida e as informações devolvidas pelos serviços. Dei atenção aos identificadores e aos estados do processamento, pois o usuário precisava acompanhar qual solicitação havia produzido cada resultado e retomar sua consulta. |

</details>

---

<a id="aprendizados"></a>

<br>

## 📚 Aprendizados

O Synapse aprofundou minha compreensão sobre a integração de inteligência artificial em uma aplicação de negócio. Aprendi que interpretar a solicitação do usuário é apenas uma parte do problema: também é necessário validar os parâmetros, controlar o processamento, executar a lógica com segurança e apresentar resultados que possam ser compreendidos e conferidos.

A arquitetura com serviços separados ampliou minha visão sobre processamento assíncrono. O uso de eventos exige atenção ao estado da solicitação, à consistência dos contratos e à recuperação de falhas. Para o usuário, isso precisa se traduzir em uma interface que explique o progresso e permita acompanhar o resultado sem expor a complexidade interna do sistema.

Outro aprendizado importante foi distinguir geração de código e cálculo financeiro. A IA apoia a interpretação e a construção da lógica, enquanto os valores da simulação dependem da execução controlada sobre os dados. Essa separação reforçou meu cuidado com validação, rastreabilidade e revisão humana.

Minha atuação fullstack também fortaleceu a capacidade de transitar entre diferentes tecnologias e entender como uma decisão em uma camada afeta as demais. O projeto conecta conhecimentos desenvolvidos ao longo do curso em interfaces, backend, dados, integração e inteligência artificial, ampliando minha visão sobre a construção de soluções completas para problemas reais.

---

<div align="center">

## 🧭 Navegação do portfólio

| 🏠 Página inicial | ⬅️ Projeto anterior | ➡️ Próximo projeto |
|---|---|---|
| [README](./README.md) | [⬅️ API 5 • SyncDesk](./API_5.md) | — |

</div>
