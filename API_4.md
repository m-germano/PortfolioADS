# API 4 - AdaTech

<p align="center">
  <strong>4º Semestre • 2025-2</strong><br>
  Agente de Inteligência Artificial para automação da instrução de registro aduaneiro<br>
  Papel exercido no Scrum: <strong>Desenvolvedor</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Projeto%20Acad%C3%AAmico-Fatec%20SJC-blue?style=for-the-badge" alt="Projeto Acadêmico Fatec SJC">
  <img src="https://img.shields.io/badge/Tipo-Plataforma%20Web-informational?style=for-the-badge" alt="Plataforma Web">
  <img src="https://img.shields.io/badge/Papel-Desenvolvedor-orange?style=for-the-badge" alt="Desenvolvedor">
  <img src="https://img.shields.io/badge/Foco-IA%20e%20Processos%20Aduaneiros-success?style=for-the-badge" alt="IA e Processos Aduaneiros">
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
| Semestre do curso | 4º semestre |
| Ano e semestre | 2025-2 |
| Nome do projeto | AdaTech |
| Tipo de sistema | Plataforma web |
| Papel no Scrum | Desenvolvedor |
| Equipe | AdaLove |

---

<a id="parceiro-do-projeto"></a>

<br>

## 🏢 Parceiro do projeto

| Item | Descrição |
|---|---|
| Parceiro | TecSys Brasil |
| Representante | Creonice Honório |
| Área de atuação | Soluções tecnológicas aplicadas a processos aduaneiros e comércio exterior |
| Parceiro acadêmico | Fatec São José dos Campos - Prof. Jessen Vidal |

---

<a id="problema"></a>

<br>

## ❗ Problema

A elaboração da instrução de registro aduaneiro é um processo manual que exige atenção a dados como Part-Number, classificação fiscal, fabricante, origem e endereço do fabricante. Quando essas informações são tratadas manualmente, podem ocorrer erros de interpretação, descrições ambíguas, retrabalho e riscos de questionamentos, penalidades ou multas.

O desafio era apoiar a geração de descrições claras, precisas e compatíveis com exigências legais. A empresa precisava reduzir esforço manual e aumentar a segurança das informações geradas para submissão à Receita Federal, sem eliminar a necessidade de revisão humana em um processo de alta responsabilidade.

---

<a id="solucao"></a>

<br>

## ✅ Solução

A equipe desenvolveu o **AdaTech**, uma **plataforma web** que utiliza inteligência artificial (IA) para apoiar a criação da instrução de registro aduaneiro. O sistema permite upload de pedidos de compra em PDF (Portable Document Format, formato de documento portátil), extração de Part-Numbers, sugestão de códigos da Nomenclatura Comum do Mercosul (NCM) e descrição dos itens, revisão manual das informações extraídas, geração de arquivo Excel com dados finais e consulta ao histórico de documentos processados. A NCM classifica mercadorias por códigos de oito dígitos; no projeto, a sugestão desses códigos apoia a identificação fiscal dos itens e permanece sujeita à revisão humana.

### Principais funcionalidades

- Upload de PDF de pedido de compra.
- Extração de Part-Numbers presentes no documento.
- Sugestão de NCM e descrição de cada item.
- Uso de geração aumentada por recuperação (Retrieval-Augmented Generation — RAG), técnica que recupera informações para fornecer contexto à geração de respostas pelo modelo.
- Integração com Ollama para execução local de modelo de linguagem.
- Formulário para revisão e correção das informações extraídas.
- Geração de arquivo Excel com os dados finais.
- Tela de login para controle de acesso.
- Histórico de PDFs processados.
- Documentação de instalação e uso.
- Integração entre backend, banco de dados, frontend e agente de IA.

---

<a id="link-do-repositorio-git"></a>

<br>

## 🔗 Link do repositório Git

- [Repositório do projeto](https://github.com/equipeAdalove/API-SEMESTRE4)

---

<a id="preview-da-aplicacao"></a>

<br>

## 🖥️ Preview da aplicação

https://github.com/user-attachments/assets/b4f9e0cd-0a5e-4060-8946-ffe45f44a007

---

<a id="tecnologias-utilizadas"></a>

<br>

## 🛠️ Tecnologias utilizadas

A interface de programação de aplicações (Application Programming Interface — API) permite a comunicação entre os componentes do sistema. HTML (HyperText Markup Language, linguagem de marcação de hipertexto) estrutura o conteúdo das páginas; CSS (Cascading Style Sheets, folhas de estilo em cascata) define sua apresentação visual.

<br>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="48" height="48" alt="Python" title="Python"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" width="48" height="48" alt="FastAPI" title="FastAPI"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="48" height="48" alt="PostgreSQL" title="PostgreSQL"/>
  &nbsp;
  <img src="https://cdn.simpleicons.org/ollama/000000" width="48" height="48" alt="Ollama" title="Ollama"/>
  &nbsp;
  <img src="https://cdn.simpleicons.org/duckduckgo/DE5833" width="48" height="48" alt="DuckDuckGo" title="DuckDuckGo"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="48" height="48" alt="TypeScript" title="TypeScript"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="48" height="48" alt="React" title="React"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg" width="48" height="48" alt="Vite" title="Vite"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" width="48" height="48" alt="HTML5" title="HTML5"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" width="48" height="48" alt="CSS3" title="CSS3"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" width="48" height="48" alt="Node.js" title="Node.js"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/figma/figma-original.svg" width="48" height="48" alt="Figma" title="Figma"/>
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/slack/slack-original.svg" width="48" height="48" alt="Slack" title="Slack"/>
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
| Backend | Python e FastAPI | Desenvolvimento da API, criação de endpoints, implementação de regras de negócio e integração com os demais módulos do sistema |
| Banco de dados | PostgreSQL | Armazenamento dos dados processados, histórico de documentos e informações revisadas pelo usuário |
| Inteligência artificial | RAG e Ollama | Recuperação de contexto e execução local de modelo de linguagem para apoiar a sugestão de NCM, descrições e informações aduaneiras |
| Enriquecimento de informações | DuckDuckGo | Apoio a buscas e complementação de informações utilizadas no fluxo de análise |
| Documentos e exportação | PDFs e Excel | Entrada dos pedidos de compra em PDF e geração de planilhas com os dados finais revisados |
| Frontend | TypeScript, React, Vite, HTML e CSS | Desenvolvimento da interface web, consumo da API e exibição do fluxo de upload, revisão, histórico e exportação |
| Ambiente frontend | Node.js | Apoio à execução e organização do ambiente de desenvolvimento da interface |
| Design e prototipação | Figma | Apoio à prototipação, organização visual e entendimento dos fluxos da interface |
| Comunicação e gestão | Slack e Jira | Comunicação da equipe, acompanhamento de tarefas, organização das sprints e alinhamento das entregas |
| Versionamento | Git e GitHub | Controle de versões, colaboração entre integrantes e organização do repositório |

</div>

---

<a id="contribuicoes-pessoais"></a>

<br>

## 👨‍💻 Contribuições pessoais

Atuei como **desenvolvedor** no time, com foco em backend, estrutura da aplicação, regras de negócio e recursos de inteligência artificial. Contribuí para a organização do fluxo de processamento entre upload, extração, sugestão, revisão e geração do arquivo final, além de apoiar a divisão entre responsabilidades do backend, frontend, banco de dados e agente de IA.

No backend, trabalhei com **Python**, **FastAPI** e **PostgreSQL** para desenvolver regras de negócio relacionadas ao processamento dos documentos, lidar com dados como Part-Number, NCM, fabricante, origem e descrição dos produtos, integrar backend e banco de dados, apoiar a criação de endpoints consumidos pelo frontend e organizar os dados finais exportáveis.

Na camada de inteligência artificial, implementei recursos envolvendo **RAG** para melhorar o uso de contexto na geração das respostas e trabalhei na integração com **Ollama**, permitindo o uso local de modelo de linguagem dentro do fluxo da aplicação. Também apoiei a estruturação de prompts e respostas para que a IA retornasse informações mais úteis ao processo aduaneiro, considerando limitações da tecnologia e a necessidade de revisão humana antes da geração final das instruções.

Os principais artefatos gerados foram endpoints da API, regras de processamento, integrações com banco de dados, fluxo de RAG, integração com Ollama, estruturação de prompts, organização dos dados exportáveis em Excel e ajustes de comunicação entre backend, IA e frontend.

---

<a id="hard-skills"></a>

<br>

## 🧠 Hard skills

<details>
  <summary><strong>Clique para visualizar as hard skills desenvolvidas no projeto</strong></summary>

<br>

| Hard skill | Nível de proficiência | Evidência no projeto |
|---|---|---|
| Python | Sei fazer com autonomia | Implementação de regras de negócio, backend e integração com IA |
| FastAPI | Sei fazer com autonomia | Criação de endpoints e estrutura da API |
| PostgreSQL | Sei fazer com autonomia | Persistência de dados processados e histórico |
| RAG | Sei fazer com autonomia | Implementação de recuperação de contexto para apoiar respostas da IA |
| Ollama | Sei fazer com autonomia | Integração com modelo de linguagem local |
| Integração com IA | Sei fazer com autonomia | Conexão entre IA, backend, dados e revisão do usuário |
| Manipulação de PDFs | Sei fazer com autonomia | Apoio ao fluxo de extração de dados dos documentos |
| Geração de Excel | Sei fazer com autonomia | Organização dos dados finais para exportação |
| React e TypeScript | Sei fazer com autonomia | Integração com frontend e apoio ao consumo da API |
| Git e GitHub | Sei fazer com autonomia | Versionamento e colaboração no repositório |
| Figma | Sei fazer com autonomia | Apoio visual e entendimento de fluxos de interface |
| Jira | Faço com ajuda | Uso para acompanhamento de tarefas, sem domínio avançado da ferramenta |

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
| Responsabilidade | Como o sistema apoiava um processo aduaneiro sensível, tratei regras de processamento e dados exportáveis com cuidado para permitir revisão humana antes da geração final |
| Pensamento crítico | Ao trabalhar com IA, considerei que as respostas do modelo poderiam conter inconsistências e ajudei a estruturar o fluxo para que o usuário pudesse revisar e corrigir as informações |
| Organização técnica | Durante a definição do fluxo entre upload, extração, sugestão, revisão e exportação, organizei responsabilidades entre backend, banco de dados e agente de IA para reduzir inconsistências |
| Colaboração | Alinhei contratos de dados com integrantes do frontend para que as informações extraídas e sugeridas pela IA fossem exibidas corretamente na interface |
| Resolução de problemas | Ao lidar com documentos, sugestões de IA e geração de Excel, ajustei partes do fluxo para transformar respostas textuais em dados mais estruturados e aproveitáveis pelo sistema |
| Comunicação | Durante a integração entre backend e frontend, expliquei regras e formatos de retorno para evitar divergências entre o processamento dos dados e a visualização na tela |
| Adaptabilidade | O uso de RAG e Ollama exigiu ajustes conforme testes, inconsistências e necessidades do cliente, o que exigiu adaptação contínua durante as sprints |

</details>

---

<a id="aprendizados"></a>

<br>

## 📚 Aprendizados

O quarto API me ensinou que projetos com inteligência artificial exigem mais do que apenas conectar um modelo ao sistema. É necessário pensar em fluxo, validação, revisão, armazenamento, confiabilidade e clareza das informações geradas.

Também aprendi que, em processos sensíveis, a automação deve apoiar o trabalho humano, não substituir completamente a responsabilidade de revisão. No caso do AdaTech, a IA foi empregada com o objetivo de reduzir esforço manual e retrabalho, mas o sistema precisava permitir correções e validações antes da geração final.

Do ponto de vista técnico, aprofundei minha experiência em backend com Python e FastAPI, integração com banco de dados, criação de regras de negócio e comunicação entre diferentes partes da aplicação. A implementação de recursos envolvendo RAG e Ollama reforçou meu interesse por soluções que combinam backend, inteligência artificial e automação de processos reais.

---

<div align="center">

## 🧭 Navegação do portfólio

| 🏠 Página inicial | ⬅️ Projeto anterior | ➡️ Próximo projeto |
|---|---|---|
| [README](./README.md) | [⬅️ API 3 • AdaTrade](./API_3.md) | [➡️ API 5 • SyncDesk](./API_5.md) |

</div>
