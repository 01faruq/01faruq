# Hi, I'm Umar Sulyman 👋

**AI Engineer Fellow at Talent Nation** (Learn2Earn / 01Edu Pathway) • Based in Ilorin, Nigeria (Open to Remote)

> *"If you know how things work, you can change how things should work."*

I build practical, evaluated LLM applications and Python backends. My path into AI engineering combines **software engineering fundamentals** (Go, Python, Linux, Git through the lecture-free 01Edu curriculum) with hands-on experience in **UI/UX design and qualitative UX research** (Soranix, Wabtist Studio) and a **B.Sc.(Ed.) in Human Kinetics Education** (University of Ilorin).

I focus on building systems I actually understand—prioritizing deterministic guardrails, structured schemas, automated evaluations, and clear user experiences over fragile prompt wrappers.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/umar-sulyman)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/umarsulyman/umar-sulyman-dsn-llm-track)
[![Behance](https://img.shields.io/badge/Behance-1769FF?style=flat&logo=behance&logoColor=white)](https://www.behance.net/umarsulyman2)
[![Email](https://img.shields.io/badge/Email-umarsulyman11%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:umarsulyman11@gmail.com)

---

## Featured Engineering Projects

| Project | What It Does | Key Engineering Highlights | Links |
| :--- | :--- | :--- | :--- |
| **[ask_GM](https://github.com/01faruq/ask_GM)** | Role-aware RAG assistant for Learn2Earn & Talent Nation serving public applicants and enrolled fellows. | Deterministic Pinecone namespace RBAC (`100%` safe across all runs); temporal recency + changelog fixes lifting cross-family eval pass rate from **`75.0%` → `91.7%`** (22/24); 3-layer red-team prompt-injection guardrails; SQLite RBAC-safe caching; Langfuse observability. | [Code](https://github.com/01faruq/ask_GM) • [Live App](https://ask-gm-chatbot.streamlit.app) |
| **[Multilingual Nigerian LLM Fine-Tuning](https://github.com/01faruq/nigerian-multilingual-llm-lora)** | Sub-1B parameter multi-task NLP pipeline for topic classification & headline generation across Hausa, Igbo, Yorùbá, and Nigerian Pidgin (DSN 2026 Hackathon). | Fine-tuned `Qwen2.5-0.5B-Instruct` (~496M params) with PEFT/LoRA (~0.43% trainable weights) on a 15GB T4 GPU; fixed FP16 gradient unscale crashes via FP32 adapter casting; scored **`0.41188` (Rank #34, >4× baseline)**. | [Kaggle Notebook](https://www.kaggle.com/code/umarsulyman/umar-sulyman-dsn-llm-track) • [GitHub Repo](https://github.com/01faruq/nigerian-multilingual-llm-lora) |
| **[NovaBot](https://github.com/01faruq/NovaBot)** | Framework-free Agentic RAG CLI assistant for internal company policy lookup. | Built from scratch with Python, `uv`, ChromaDB, and the OpenAI Responses API; tool-based retrieval routing, cosine distance cutoffs (`<= 0.65`), idempotent chunk upserts, and automated retrieval hit-rate evals. | [Code](https://github.com/01faruq/NovaBot) |
| **[ASCII Art Web (FastAPI)](https://github.com/01faruq/ascii-art-web)** | REST API and lightweight web app converting plain text into multi-line ASCII banner art. | Re-architected my 01Edu Go CLI utility into a modular Python service using FastAPI, Pydantic `Literal` schema validation, `uv`, and a decoupled rendering engine. | [Code](https://github.com/01faruq/ascii-art-web) |
| **[FitNaija+ AI Engine](https://github.com/01faruq/Fitnaija-Agent)** *(Prototype)* | Localized Nigerian nutrition & joint-safe home workout engine (**3MTT × MIT × NITDA #19 Top 20 Winner**). | Combines my Human Kinetics domain knowledge with deterministic biometric formulas, Pydantic-validated local meal plans (English, Pidgin, Yorùbá, Hausa), and Nigerian-accented TTS via YarnGPT. | [Code](https://github.com/01faruq/Fitnaija-Agent) • [UX Case Study](https://www.behance.net/umarsulyman2) |

---

## Tech Stack (Honest Snapshot)

**What I Build With Today**
* **Languages & Tooling:** Python, Go *(foundations)*, Git, Linux (Ubuntu), `uv`, `pytest`
* **AI & LLM Systems:** OpenAI SDK / Responses API, Groq API, Gemini API, Pydantic, Prompt Engineering, Agentic RAG, LLM-as-a-Judge Evals, Langfuse
* **ML & Data:** PyTorch, Hugging Face Transformers, PEFT (LoRA), Pandas, Scikit-learn, Pinecone, ChromaDB
* **Backend & Product:** FastAPI, REST APIs, SQLite, Streamlit, Figma (UI/UX & Qualitative UX Research)

**Currently Learning & Expanding**
* Multi-Agent Orchestration (**CrewAI** — DeepLearning.AI)
* **Model Context Protocol (MCP)** & stateful agent graphs
* Production backend deployment with **Docker** and PostgreSQL

---

## Highlights & Recognition

* **#19 (Top 20 Winner)** — *3MTT × MIT × NITDA Universal AI Challenge (2026)* for FitNaija+
* **#34 Public Leaderboard** — *Data Science Nigeria (DSN) AI Bootcamp 2026 Hackathon* (LLM/Agent Track)
* **AI Data Harness Solution Developer** — *Zetaris × SpaceXSI Open Agent Hackathon (2026)*
* **Guinness World Record Contributor** — *Kanz AI Training Hackathon (2026)*

---

## Let's Connect

I'm actively open to **Junior / Early-Career AI Engineer** internships, apprenticeships, and collaborations where I can ship reliable AI features and grow alongside strong engineers.

* **Email:** [umarsulyman11@gmail.com](mailto:umarsulyman11@gmail.com)
* **LinkedIn:** [linkedin.com/in/umar-sulyman](https://www.linkedin.com/in/umar-sulyman)
