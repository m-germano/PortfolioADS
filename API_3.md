# API 3 - AdaTrade

<p align="center">
  <strong>3º Semestre • 2025-1</strong><br>
  Plataforma web de acompanhamento dos resultados de importação e exportação dos estados brasileiros<br>
  Papel exercido no Scrum: <strong>Product Owner</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Projeto%20Acad%C3%AAmico-Fatec%20SJC-blue?style=for-the-badge" alt="Projeto Acadêmico Fatec SJC">
  <img src="https://img.shields.io/badge/Tipo-Plataforma%20Web-informational?style=for-the-badge" alt="Plataforma Web">
  <img src="https://img.shields.io/badge/Papel-Product%20Owner-orange?style=for-the-badge" alt="Product Owner">
  <img src="https://img.shields.io/badge/Foco-Dados%20e%20Com%C3%A9rcio%20Exterior-success?style=for-the-badge" alt="Dados e Comércio Exterior">
</p>

---

<a id="atalhos"></a>

<br>

## 📌 Atalhos

- [Identificação do projeto](#identificacao-do-projeto)
- [🏢 Parceiro do projeto](#parceiro-do-projeto)
- [❗ Problema](#problema)
- [✅ Solução](#solucao)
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
| Semestre do curso | 3º semestre |
| Ano e semestre | 2025-1 |
| Nome do projeto | AdaTrade |
| Tipo de sistema | Plataforma web |
| Papel no Scrum | Product Owner |
| Equipe | AdaLove |

---

<a id="parceiro-do-projeto"></a>

<br>

## 🏢 Parceiro do projeto

| Item | Descrição |
|---|---|
| Parceiro | Fatec São José dos Campos - Prof. Jessen Vidal |
| Representante | **Prof. Marcus Nascimento, coordenador do curso de Logística** |
| Área de atuação | Tecnologia, dados e inteligência artificial aplicada a negócios |

---

<a id="problema"></a>

<br>

## ❗ Problema

O comércio exterior brasileiro gera grande volume de dados públicos, mas a análise desses dados pode ser complexa para usuários que não têm domínio técnico em manipulação de bases, consultas e tratamento de informações. Mesmo com dados oficiais disponíveis, a leitura desses arquivos exige conhecimento técnico e tempo para limpeza, padronização e interpretação.

O professor Marcus Nascimento, coordenador do curso de Logística e representante do parceiro acadêmico neste projeto do 3º semestre, propôs o desafio de facilitar a análise de importações e exportações dos estados brasileiros. O problema central era permitir que usuários identificassem estados e municípios em ascensão, estagnação ou declínio no mercado internacional, sem depender de processos manuais de tratamento de dados ou consultas complexas em bases extensas.

---

<a id="solucao"></a>

<br>

## ✅ Solução

A equipe desenvolveu o **AdaTrade**, uma **plataforma web** voltada à análise do desempenho dos estados brasileiros no comércio exterior. O sistema organizou dados de importação e exportação por estado, município, ano, tipo de operação, produto e outros recortes relevantes. Para isso, foi criado um processo de extração, transformação e carga de dados (**ETL**, do inglês Extract, Transform, Load) para preparar e organizar grandes volumes de dados históricos, disponibilizando as informações por meio de uma interface de programação de aplicações (**API**, do inglês Application Programming Interface) consumida pelo frontend. Essa interface adota REST (Representational State Transfer, transferência de estado representacional), estilo arquitetural usado para organizar o acesso aos recursos de serviços web.

### Principais funcionalidades

- Consulta de dados de importação e exportação por estado brasileiro.
- Análise de desempenho de municípios no comércio exterior.
- Visualização de indicadores por período.
- Filtros por produto, operação, localidade e recortes temporais.
- Comparação de resultados entre estados.
- Consulta de dados por Nomenclatura Comum do Mercosul (NCM), sistema de classificação de mercadorias por códigos de oito dígitos, utilizado para identificar e agrupar os produtos nas análises de comércio exterior.
- API REST para disponibilização dos dados tratados.
- Processo de ETL para limpeza, padronização e otimização dos dados.
- Estruturas otimizadas para melhorar desempenho das consultas.
- Integração entre backend e frontend para consumo dos indicadores.

---

<a id="link-do-repositorio-git"></a>

<br>

## 🔗 Link do repositório Git

- [Repositório do projeto](https://github.com/equipeAdalove/API-SEMESTRE3)

---

<a id="preview-da-aplicacao"></a>

<br>

## 🖥️ Preview da aplicação

https://github.com/user-attachments/assets/8f2286ae-6f95-4c98-94e9-a24ad9a0588f

---

<a id="tecnologias-utilizadas"></a>

<br>

## 🛠️ Tecnologias utilizadas

HTML (HyperText Markup Language, linguagem de marcação de hipertexto) estrutura o conteúdo das páginas; CSS (Cascading Style Sheets, folhas de estilo em cascata) define sua apresentação visual. SQL (Structured Query Language, linguagem de consulta estruturada) é utilizada para consultar e manipular dados em bancos relacionais.

<br>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="48" height="48" alt="Python" title="Python"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pandas/pandas-original.svg" width="48" height="48" alt="Pandas" title="Pandas"/>
  &nbsp;
  <img src="https://cdn.simpleicons.org/databricks/FF3621" width="48" height="48" alt="ETL" title="ETL"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="48" height="48" alt="TypeScript" title="TypeScript"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nestjs/nestjs-original.svg" width="48" height="48" alt="NestJS" title="NestJS"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="48" height="48" alt="PostgreSQL" title="PostgreSQL"/>
  &nbsp;
  <img src="https://cdn.simpleicons.org/redis/DC382D" width="48" height="48" alt="Cache" title="Cache em memória"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="48" height="48" alt="React" title="React"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg" width="48" height="48" alt="Vite" title="Vite"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" width="48" height="48" alt="HTML5" title="HTML5"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" width="48" height="48" alt="CSS3" title="CSS3"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/figma/figma-original.svg" width="48" height="48" alt="Figma" title="Figma"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original.svg" width="48" height="48" alt="Jira" title="Jira"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="48" height="48" alt="Git" title="Git"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg" width="48" height="48" alt="GitHub" title="GitHub"/>
</p>

<br>

<div align="center">

| Área | Tecnologias | Aplicação no projeto |
|---|---|---|
| Dados e ETL | Python e Pandas | Extração, limpeza, tratamento, padronização e otimização de grandes bases históricas de comércio exterior |
| Backend | TypeScript e NestJS | Construção da API REST responsável por disponibilizar os dados tratados para o frontend |
| Banco de dados | SQL e PostgreSQL | Organização, armazenamento, consulta e análise dos dados de importação e exportação |
| Performance | Cache em memória e tabelas pré-calculadas | Estratégias para reduzir o tempo de resposta em consultas recorrentes e consultas com grande volume de dados |
| Frontend | React, Vite, HTML e CSS | Desenvolvimento da interface web, consumo da API e apresentação dos indicadores ao usuário |
| Design e prototipação | Figma | Apoio à prototipação, alinhamento visual e organização da experiência da interface |
| Gestão do projeto | Jira e Scrum | Acompanhamento das atividades, priorização do backlog, organização das sprints e validação das entregas |
| Versionamento | Git e GitHub | Controle de versões, colaboração entre integrantes e organização do repositório |

</div>

---

<a id="contribuicoes-pessoais"></a>

<br>

## 👨‍💻 Contribuições pessoais

Atuei como **Product Owner** e também contribuí tecnicamente com **ETL**, backend e integração entre frontend e backend. Como Product Owner, fui ponte entre equipe e cliente para entendimento do problema, definição de escopo, construção e priorização do backlog, validação das funcionalidades e preparação das apresentações do projeto. Também traduzi necessidades de negócio em funcionalidades técnicas para o time de desenvolvimento.

Na parte de dados, fui responsável pelo processo de **ETL** dos dados de comércio exterior, utilizando **Python** e **Pandas** para limpeza, padronização e organização de grandes volumes de dados históricos. Estruturei dados para permitir consultas por estado, município, NCM, período e tipo de operação, além de implementar estratégias de otimização, como **tabelas pré-calculadas** e **cache em memória**.

No backend, atuei com **TypeScript**, **NestJS**, **SQL** e **PostgreSQL** para desenvolver a **API REST** responsável por disponibilizar os dados tratados ao frontend. Criei regras de negócio para consultas, filtros e recortes de dados, estruturei endpoints para visualização e comparação dos indicadores e realizei ajustes de desempenho para reduzir lentidão em consultas com grande volume de informação. Também alinhei contratos de dados com o frontend em **React**, garantindo que os componentes consumissem corretamente a API.

Os principais artefatos gerados foram scripts de ETL, bases tratadas, estrutura de banco de dados, endpoints da API REST, regras de consulta, filtros, tabelas pré-calculadas, ajustes de cache, documentação de apoio ao time e backlog priorizado para as sprints.

---

<a id="hard-skills"></a>

<br>

## 🧠 Hard skills

<details>
  <summary><strong>Clique para visualizar as hard skills desenvolvidas no projeto</strong></summary>

<br>

| Hard skill | Nível de proficiência | Evidência no projeto |
|---|---|---|
| Python | Sei fazer com autonomia | Processo de ETL, limpeza e tratamento de grandes volumes de dados |
| Pandas | Sei fazer com autonomia | Manipulação e padronização das bases históricas |
| TypeScript | Sei fazer com autonomia | Desenvolvimento backend e estruturação da API |
| NestJS | Sei fazer com autonomia | Construção da API REST do projeto |
| SQL | Sei fazer com autonomia | Consultas, análise e organização de dados |
| PostgreSQL | Sei fazer com autonomia | Armazenamento e consulta dos dados tratados |
| Modelagem de dados | Sei fazer com autonomia | Estruturação das bases para uso pela aplicação |
| Cache em memória | Sei fazer com autonomia | Otimização de desempenho das consultas |
| Tabelas pré-calculadas | Sei fazer com autonomia | Redução de processamento em consultas pesadas |
| React | Sei fazer com autonomia | Integração com frontend e consumo da API |
| Git e GitHub | Sei fazer com autonomia | Versionamento e colaboração no repositório |
| Scrum e Product Owner | Sei fazer com autonomia | Gestão do backlog, comunicação com cliente e validação das entregas |
| Figma | Sei fazer com autonomia | Apoio à prototipação e alinhamento visual |
| Jira | Faço com ajuda | Uso para acompanhamento das atividades, sem domínio avançado da ferramenta |

</details>

---

<a id="soft-skills"></a>

<br>

## 🤝 Soft skills

<details>
  <summary><strong>Clique para visualizar as soft skills desenvolvidas no projeto</strong></summary>

<br>

| Soft skill | Exemplo pontual no projeto |
|---|---|
| Comunicação com cliente | Nas conversas com o representante da empresa parceira, alinhei expectativas sobre os recortes de análise de comércio exterior e transformei essas necessidades em itens de backlog para o time |
| Visão de negócio | Ao estruturar consultas por estado, município, NCM e período, conectei os dados públicos disponíveis a funcionalidades úteis para apoiar análise de desempenho no comércio exterior |
| Organização | Durante o desenvolvimento do ETL e da API, organizei bases, endpoints, filtros e prioridades de sprint para manter o produto mínimo viável (Minimum Viable Product — MVP) dentro do prazo do semestre |
| Pensamento analítico | Ao lidar com grandes volumes de dados oficiais, precisei identificar inconsistências, definir padrões de limpeza e preparar estruturas mais eficientes para consulta |
| Resolução de problemas | Quando consultas com grande volume de informação apresentaram risco de lentidão, implementei tabelas pré-calculadas e cache em memória para melhorar o desempenho da plataforma |
| Colaboração | Durante a integração frontend-backend, alinhei contratos de dados com a equipe de frontend para corrigir divergências entre os dados retornados pela API e os dados exibidos na interface |

</details>

---

<a id="aprendizados"></a>

<br>

## 📚 Aprendizados

O AdaTrade foi o projeto que mais consolidou minha identidade profissional dentro do curso. Nele, percebi com clareza como dados, backend, produto e comunicação com cliente se conectam em uma solução real.

Aprendi que trabalhar com dados públicos exige muito cuidado. Antes de criar dashboards ou consultas, é necessário garantir que a base esteja limpa, padronizada, compreensível e preparada para uso. Também aprendi que desempenho precisa ser pensado desde o início, principalmente quando o sistema lida com grandes volumes de dados históricos.

Como Product Owner, desenvolvi minha capacidade de ouvir o cliente, traduzir necessidades em requisitos e equilibrar expectativas com viabilidade técnica. Como desenvolvedor backend e responsável pelo ETL, aprofundei meu conhecimento técnico e minha autonomia em decisões de arquitetura, dados e integração.

Esse projeto também foi importante fora da sala de aula, pois apresentei o projeto AdaTrade no **PyDay São José dos Campos**, reforçando sua relevância técnica e meu envolvimento com a comunidade de tecnologia.

---

<div align="center">

## 🧭 Navegação do portfólio

| 🏠 Página inicial | ⬅️ Projeto anterior | ➡️ Próximo projeto |
|---|---|---|
| [README](./README.md) | [⬅️ API 2 • MindDoc Analyzer](./API_2.md) | [➡️ API 4 • AdaTech](./API_4.md) |

</div>
