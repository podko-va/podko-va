# Hi, I'm Kate Podkorytova 👋

**Software Engineer · AI Agents & RAG on Azure · Python / TypeScript**

I build LLM applications that have to be right: agentic retrieval, RAG pipelines, and the observability that keeps them reliable in production.

---

### 🚀 What I do

- Software Engineer at **Code the Dream**, building **PBAChat**, an AI chatbot that helps North Carolina residents find out which public benefits they can access.
- Built the retrieval agent with **LangGraph** and MongoDB vector search, then migrated it to agentic retrieval on **Azure AI Search**, raising retrieval accuracy by 30% on an evaluation set of about 100 questions.
- Trace every step of each agent run with **Langfuse** and score answers with online and offline **LLM-as-a-judge** evaluators.
- Work daily with agentic coding tools: **Cursor** and **Claude Code**.
- Taught **Python and SQL** to adult learners as a volunteer instructor and mentor.

---

### 🛠️ Tech stack

- **Languages:** Python (FastAPI, Pandas), TypeScript (Node.js, Next.js, React), SQL
- **LLM & Agents:** Agentic retrieval, RAG, LangGraph, OpenAI, Anthropic, and Gemini APIs
- **Vector/Hybrid Search:** Azure AI Search, MongoDB vector search/hybrid search, BM25
- **Observability & evals:** OpenTelemetry, Langfuse (LLM-as-a-judge, datasets, experiments), LangSmith,
  Foundry evaluators, Application Insights
- **Infrastructure as code & deploy:** Terraform, Bicep / ARM, Azure CLI, GitHub Actions, Kubernetes, Docker
- **Cloud & Infrastructure:** Azure, AWS
- **Databases:** PostgreSQL, MongoDB, Redis

---
### ☁️ Azure & Microsoft Foundry

- **Agentic retrieval on Azure AI Search:** knowledge sources and knowledge bases, hybrid search
  (BM25 + vectors + semantic ranker), vectorizers, synonym maps, chunking and index design.
- **Evaluation:** built and run LLM-as-a-judge evaluators for a production RAG agent: relevance,
  faithfulness, citation precision and completeness, with sampling on live traffic. Calibrated them by
  experiment (deliberately broken answers must score lower) after the standard judges hit a ceiling near 1.0.
  Offline experiments over an expert-written question set, with a reference-based judge.
- **Tracing with OpenTelemetry:** OpenTelemetry-based tracing through the Langfuse SDK. Custom span trees for
  every step of Azure agentic retrieval: query planning, each sub-query, reranker scores, tokens and latency,
  so a bad answer can be traced back to the step that caused it.
- **Deployment to Azure:** brought up a production environment from dev with Terraform (remote state in Azure
  Storage): Foundry model deployments, AI Search, App Service, Cosmos DB for MongoDB (vCore), Redis, Key Vault.
  Moved search indexes and knowledge bases between environments (vectors re-embedded, then checked),
  plus backup and shutdown runbooks.
- **Security:** managed identities and RBAC instead of keys, Key Vault references, read-only query keys for apps,
  resource locks on critical resources.
- Preparing for **AI-500: Multi-Agent AI Solutions Expert**, and sharing my notes in public:
  [azure-ai500-agents-prep](https://github.com/podko-va/azure-ai500-agents-prep).

---

### 📌 Featured projects

- **PBAChat** (private repository): AI benefits chatbot for NCDHHS. Python/FastAPI backend, React frontend, agentic retrieval on Azure AI Search, fully containerized with Docker.
- **[azure-ai500-agents-prep](https://github.com/podko-va/azure-ai500-agents-prep)**: everything I use
  to build an agent lab on Azure from zero. Entra ID roles, Foundry, model deployments, an AI Search index
  with vectors and a vectorizer, a knowledge base, an agent that uses it as an MCP tool, and load tests
  with Locust. Terraform and Bicep templates, so the whole lab can be deleted and redeployed the same.
  Plus my AI-500 study plan and notes.
- **[azure-doc-scraper-dotnet](https://github.com/podko-va/azure-doc-scraper-dotnet)**: a scheduled document
  scraper on **Azure Functions (.NET 10)**: timer, HTTP and queue triggers. It finds new files on web pages,
  stores them in Blob Storage, records them in MongoDB / Cosmos DB, and posts a Slack digest and a Jira task
  after each run. Includes an ASP.NET Core REST API for configs and run history, xUnit tests and CI.
- **[job-wiki](https://github.com/podko-va/job-wiki)**: a local tool that tailors my resume, cover letter, and interview prep to each job, using only facts from my own files. Gemini, Claude, and OpenAI search the web at the same time, and Claude merges the results with a source link for every fact. Python checks the model's resume against my master resume and flags any bullet that isn't there. Every request is logged with its tokens. Python, FastAPI, SQLite, web search tools from all 3 APIs, pytest with fake models.
- **[Jul & Julie: AI Meal Planner](https://github.com/ctd-hackaton/front-end)** ([live demo](https://ctd-hackaton.web.app/)): 🏆 2nd place at the Halloween Hackathon 2025, built by a team in 3 days. Two AI assistants create and edit weekly meal plans through streaming chat, and the app generates shopping lists and nutrition charts. React, Firebase, GPT API, D3.js.
- **[SQL Advanced](https://github.com/podko-va/SQL_learning_ADV)**: course materials for the advanced SQL class I taught at Red Rover School.
- **[Data Analytics in Python](https://github.com/podko-va/data_analytics)**: exploratory data analysis with Pandas and Matplotlib.
- **[Team web app](https://github.com/podko-va/demo-team7)**: full-stack project with React and a Node.js backend.

---

### 🎓 Certifications

- Microsoft Certified: Azure AI Engineer Associate (AI-103)
- Microsoft Certified: Azure AI Fundamentals (AI-900)
- Microsoft Certified: Azure Fundamentals (AZ-900)
- In progress: **AI-500, Multi-Agent AI Solutions Expert**

---

### 📬 Contact

- **Email:** epodkorytova@gmail.com
- **Portfolio:** [onrender.podko-va.com](https://onrender.podko-va.com)
- **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/kate-podkorytova/)
