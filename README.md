<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Junior Cantor — Software Engineer, Data Engineering and Applied AI" src="./assets/banner-dark.svg" width="100%" />
  </picture>

  <br /><br />

  <a href="https://jcantor.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-0969DA?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/junior-cantor-arevalo/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=jcantor.dev@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail: jcantor.dev@gmail.com" />
  </a>
</div>

---

### Focus & Experience

Systems Engineering student at **Universidad del Valle** (Cali, Colombia) focused on **Software Engineering**, **Data Engineering**, and **Applied AI**.

- **Research & Development Intern @ Uplanner** *(7 months)* — Migrated institutional course ETL pipelines from **Pentaho to Apache Airflow** (`KubernetesExecutor`) with **Polars & PyArrow/Parquet**, cutting execution time by **70% on average**. Built automated data-parity/idempotency tests, a JSON DSL business-rule engine, and **Streamlit** views for a constraint-based scheduling algorithm. Developed AI agents (**LangGraph, MCP, Amazon Bedrock, n8n**) with **Langfuse/OpenTelemetry** observability on **AWS & Kubernetes/ArgoCD**.
- **Software Developer @ Global System Solutions** *(6 months)* — Built a production mobile app that shortened the delivery cycle for internal staff, integrated through REST APIs with secure authentication.
- **Freelance Web Developer** *(Dec 2025 – Jul 2026)* — Delivered client web and mobile products: led [Nailsoft](https://nailsoft.vercel.app) (React, TypeScript, Capacitor, Firebase PWA/Android), live landing pages for [MF Travel](https://mf-travel-landing-page.vercel.app) and [Viajes Viajaja](https://viajes-viajaja.vercel.app/) on Vercel, an end-to-end Tiendanube store (storefront, shipping, payments), and a WordPress/WooCommerce storefront design.
- **AI & Cloud Credentials** — Samsung Innovation Campus AI Capstone Lead (TRL 6), AWS Academy Cloud Foundations & Data Engineering, MinTIC Data Analytics Bootcamp.

---

### Featured Engineering Work

| Project | Domain | Architecture & Impact | Stack |
| :--- | :--- | :--- | :--- |
| [**AI-Triage**](https://github.com/kevinJ1910/ai-triage) | Voice AI / RAG | Near real-time clinical voice triage for hospital emergency rooms: Faster-Whisper ASR (2.39% WER), biomedical NER (RoBERTa, SNOMED/ICD-10), hybrid RAG (pgvector + BM25) and human-in-the-loop priority levels. Team project (151 of 267 commits are mine); my work: the AI agent, RAG over pgvector, and fine-tuning of the ASR engine, the NER model and a local Qwen LLM. | `Python` `Faster-Whisper` `RAG` `pgvector` `Celery` `Docker` |
| [**PredictivePlayer**](https://github.com/cantor11/colombiaGames-SIC-project) | Applied AI / MLOps | Real-time player engagement MLP (91.9% acc), churn XGBoost (94.8% ROC-AUC), and K-Means segmentation served at 15.6 ms latency. | `Python` `TensorFlow` `XGBoost` `FastAPI` `Streamlit` |
| [**Interactive 3D Portfolio**](https://github.com/cantor11/dev) | Frontend / Creative Tech | 3D portfolio with an equivalent no-WebGL HTML version. Strict TypeScript, React Three Fiber, GSAP and Rapier physics; CI on every push runs ESLint (jsx-a11y), 95 unit tests with a coverage threshold, Playwright E2E with axe (WCAG 2.2 AA) and a bundle budget. ([Live](https://jcantor.vercel.app/)) | `React` `TypeScript` `Three.js` `R3F` `GSAP` `Playwright` |
| [**AdventureWorks ETL Data Mart**](https://github.com/cantor11/adventure_works_etl_datamart) | Data Engineering | Incremental ETL pipeline extracting from SQL Server into staging and dimensional Sales Data Mart schemas in PostgreSQL. | `Python` `SQL Server` `PostgreSQL` `ETL` |
| [**Nailsoft**](https://github.com/cantor11/nailsoft) | Full-Stack Product | Lead developer. PWA and Android app (Capacitor) for nail salons: scheduling, client history, service catalog, inventory, and revenue reports. Teammates later added voice-booking and Vision AI features for a university course. ([Live](https://nailsoft.vercel.app)) | `React` `TypeScript` `Vite` `Capacitor` `Firebase` `Vercel` |
| [**Kathi Nails**](https://github.com/cantor11/kathi-nails) | Freelance Web / 3D | Built a nail studio website with a service catalog, gallery, interactive 3D nail design preview and a form that prepares appointment requests for WhatsApp. ([Live site](https://kathi-nails.vercel.app/)) | `React` `TypeScript` `Vite` `Tailwind CSS` `Three.js` `Vercel` |
| [**Alexa Google TV Remote**](https://github.com/cantor11/alexa-googletv-remote) | Systems / IoT | Serverless voice remote for Google TV / Android TV via Alexa Skills and MQTT TLS (EMQX Cloud + native Android client). | `Kotlin` `Python` `MQTT` `Alexa` |

---

### Core Stack

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stack-light.svg" />
    <img src="./assets/stack-dark.svg" alt="Core Tech Stack" width="100%" />
  </picture>
</div>

| Domain | Technologies |
| :--- | :--- |
| **Data Engineering & BI** | Python, Apache Airflow, Polars, PyArrow / Parquet, Pandas, dbt, Databricks, Apache Spark, Pentaho, PostgreSQL, SQL Server, MySQL, Redis, Power BI, Tableau, Looker |
| **Backend & Applied AI** | FastAPI, Pydantic, SQLAlchemy, GraphQL (Apollo), Express.js, Django, LangGraph, LangChain, MCP, Amazon Bedrock, TensorFlow, PyTorch, XGBoost, Streamlit |
| **Frontend & Mobile** | TypeScript, JavaScript, React, Vue 3, Nuxt.js, Angular, Tailwind CSS, Kotlin, Three.js / Web3D |
| **Cloud & DevOps** | AWS (EKS, S3, Bedrock, SSM), Google Cloud (GCP), Docker, Kubernetes, ArgoCD, Kustomize, GitHub Actions, Woodpecker CI, Playwright, Vitest, Git |

---

### Activity & Telemetry

<p align="center">
  <a href="https://github.com/cantor11?tab=stars"><strong>56 stars given</strong></a>
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=cantor11&amp;theme=github_dark" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=cantor11&amp;theme=github" alt="Top programming languages by number of repositories" width="340" />
  </picture>

  <br /><br />

  <img src="https://raw.githubusercontent.com/cantor11/cantor11/output/github-metrics.svg" alt="GitHub Metrics" width="88%" />

  <br /><br />

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cantor11/cantor11/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cantor11/cantor11/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution graph animation" src="https://raw.githubusercontent.com/cantor11/cantor11/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>
