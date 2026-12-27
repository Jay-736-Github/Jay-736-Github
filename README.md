<!-- Hero Banner -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:00d4aa&height=200&section=header&text=Jay%20Prakash%20Arya&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Applied%20AI%20%26%20GenAI%20Engineer%20%E2%80%A2%20Backend%20%26%20Data%20Platforms&descSize=18&descAlignY=62&animation=fadeIn" width="100%" alt="Jay Prakash Arya Header" />

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=00D4AA&center=true&vCenter=true&width=720&lines=Building+Production+LangGraph+%26+Multimodal+RAG+Systems;Cutting+LLM+Latency+5%C3%97+and+Cost+2.5%C3%97+with+Observability;Shipping+FastAPI%2C+PySpark+%26+AWS+Data+Platforms;Active+Open-Source+Contributor+in+Agentic+AI" alt="Typing SVG" />
  </a>

  <br />

  <a href="https://jayportfolio-lac.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=vercel&logoColor=0d1117" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/jay-prakash-arya-23a24017b" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Jay-736-Github" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</div>

---

## ⚡ Engineering Impact at a Glance

<div align="center">

| 🚀 Agent Latency | 💰 LLM Cost Reduction | 📈 ML Forecasting | 🏭 Production Scale |
|:---:|:---:|:---:|:---:|
| **691s → 139s** | **$42.55 → $16.78** | **0.56 → 0.78 ROC-AUC** | **2 Live Solar Plants** |
| 5× faster LangGraph agent via Langfuse tracing & search caps | 2.5× cheaper & 2.7× faster via eval-gated Bedrock → Cerebras migration | LightGBM + Hyperopt on 2M+ time-series records across 3 facilities | $46–48K peak-season savings • 150+ automated tests |

</div>

---

## 🧠 About Me

I'm a **Software Engineer (Applied AI / GenAI)** at **Greenbridge.AI** in Hyderabad, building production LLM agents, multimodal RAG pipelines, and distributed data systems for renewable energy.

- **What I build:** Agentic workflows with **LangGraph** & **LangChain**, multimodal retrieval (**ColPali**, **pgvector**, **AWS Neptune**), low-latency **FastAPI** SSE streaming APIs, and **PySpark + Airflow** pipelines on **AWS**.
- **How I engineer:** Trace before optimizing, validate inputs before persisting data, and gate every model or prompt change on a fixed evaluation set before shipping.
- **Education:** B.Tech in Computer Science & Engineering, **BIT Mesra** (Nov 2021 – May 2025 • CGPA **8.10**).

---

## 🏗️ Typical Production AI Architecture I Build

```mermaid
flowchart LR
    A["Documents & Telemetry\n(PDFs, Drawings, Time-Series)"] --> B["Ingestion & Validation\n(PySpark • EMR • Airflow)"]
    B --> C["Multimodal Index\n(ColPali • pgvector • Neptune)"]
    C --> D["Agent Orchestration\n(LangGraph • Reranking)"]
    D --> E["Serving & Streaming\n(FastAPI • SSE • RBAC)"]
    D -.-> F["Observability & Evals\n(Langfuse • MLflow • Fixed Eval Sets)"]
    E -.-> F
```

---

## 💼 Experience

### ⚡ Greenbridge.AI — *Software Engineer Associate*
**Jan 2026 – Present** • *Hyderabad, Telangana*
- Own retrieval for a **LangGraph** agent answering questions over 100–200-page electrical drawing sets using **multimodal RAG** (**ColPali**, **pgvector**, **AWS Neptune**).
- Reduced a representative agent query from **691s to 139s (5× faster)** via **Langfuse** tracing and targeted caps on images, agent turns, and search effort.
- Cut model cost **2.5×** (`$42.55 → $16.78`) and latency **2.7×** migrating reranking, vision, and extraction models from **AWS Bedrock** to **Cerebras**—validated on a fixed evaluation set and paused rollout whenever accuracy regressed.
- Fixed a silent retrieval bug causing false *"not documented"* answers and shipped **SSE streaming** delivering a fast draft answer replaced in place by the verified response.
- Architected **Setpoint Abnormality** (live at 2 solar plants, est. **$46–48K** peak-season savings): classifies 5-minute generation intervals, attributes events to 5 root causes, and quantifies MWh loss.
- Built the full stack end to end: **PySpark** on **AWS EMR** + **Airflow**, **FastAPI** APIs, and a **React (Remix)** dashboard with RBAC, strict input validation, and **150+ automated tests**.
- Closed a multi-tenant data exposure and reduced dashboard load times by **20–30%** through indexing and pagination.

### 🌱 Greenbridge.AI — *Software Engineer Intern*
**Nov 2025 – Jan 2026**
- Built a curtailment-risk forecasting MVP on **2M+ time-series records** across 3 facilities (**ROC-AUC 0.56 → 0.78**, **LightGBM + Hyperopt**) plus an expected energy-loss model.
- Designed the forecasting layer for a platform projected to recover **$500K–$640K/year** for a 200 MW renewable plant.

### 🔐 Security Lit — *Software Development Engineer Intern*
**Apr 2025 – Jul 2025** • *Remote*
- Integrated an **OpenAI API** LLM agent to triage vulnerability submissions, matching human triage decisions **80%** of the time.
- Improved **MySQL** query efficiency by **30%** through schema redesign and query tuning, and resolved latency regressions in **Node.js** services.

---

## 🌐 Open-Source Contributions

Contributing to **[`neul-labs/fastagentic`](https://github.com/neul-labs/fastagentic)** — a production runtime for shipping agents with FastAPI, MCP, and A2A:

| PR | Area | What It Solves |
|:---:|---|---|
| [#141](https://github.com/neul-labs/fastagentic/pull/141) | Reliability / FastAPI | Added `retry`, `timeout`, and `circuit_breaker` options to `@agent_endpoint` with `on_retry` hook dispatch, non-buffered streaming protection, and `502`/`503`/`504` error mapping |
| [#110](https://github.com/neul-labs/fastagentic/pull/110) | LangGraph / Streaming | Added `stream_mode="messages"` and multi-mode list streaming (`["messages", "updates"]`) with content-block extraction and `tool_call_chunks` support |
| [#106](https://github.com/neul-labs/fastagentic/pull/106) | Rate Limiting | Fixed idle bucket memory growth with periodic sweeping and switched rate-limit windows from `time.time()` to `time.monotonic()` |

---

## 🛠️ Technical Stack

<p>
  <b>GenAI & Agents</b><br />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/AWS_Bedrock-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS Bedrock" />
  <img src="https://img.shields.io/badge/Multimodal_RAG-00D4AA?style=for-the-badge&logoColor=0d1117" alt="Multimodal RAG" />
  <img src="https://img.shields.io/badge/Langfuse-000000?style=for-the-badge&logoColor=white" alt="Langfuse" />
</p>

<p>
  <b>Machine Learning & Evaluation</b><br />
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge&logoColor=white" alt="LightGBM" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow" />
  <img src="https://img.shields.io/badge/Hyperopt-1F6FEB?style=for-the-badge&logoColor=white" alt="Hyperopt" />
  <img src="https://img.shields.io/badge/Time--Series_Forecasting-238636?style=for-the-badge&logoColor=white" alt="Time-Series" />
</p>

<p>
  <b>Data & Cloud</b><br />
  <img src="https://img.shields.io/badge/AWS_EMR_&_Neptune-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark" />
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow" />
  <img src="https://img.shields.io/badge/PostgreSQL_+_pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<p>
  <b>Languages, Backend & Full Stack</b><br />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React_(Remix)-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p>

---

## 📦 Selected Projects

| Project | Stack | Highlights |
|---|---|---|
| **[Identity Reconciliation Service](https://github.com/Jay-736-Github/Identity-Reconciliation)** | Node.js • TypeScript • Express • MySQL • Prisma | Identifies, links, and merges customer profiles via `/identify` and `/order` APIs with primary-secondary contact logic. |
| **[Web Vulnerability Scanner](https://github.com/Jay-736-Github/Python-Based-Web-Vulnerability-Scanner)** | Python • Requests • Urllib | Modular scanner detecting missing security headers, reflected XSS, directory listings, and insecure HTTP configs. |
| **[Voice-Driven Property Listing Tool](https://github.com/Jay-736-Github/Leapot_Problem_Statement1)** | React • Node.js • Express • MongoDB • Web Speech API | Converts spoken descriptions into validated, structured real-estate listing payloads. |
| **[Real-Time Chat Application](https://github.com/Jay-736-Github/ChatApp)** | React • Express • Socket.io • MongoDB | Live messaging with persistent history and optimized socket + DB read paths. |
| **[Globetrotter Challenge](https://github.com/Jay-736-Github/Globetrotter)** | Next.js • Supabase • Tailwind CSS • TypeScript | Interactive travel guessing game with auth, real-time feedback, and score tracking. |
| **[Recipe Management System](https://github.com/Jay-736-Github/recipe_management_system)** | React • Node.js • Express • MySQL • JWT | Full CRUD platform with JWT authentication and RESTful APIs. |

---

## 📊 GitHub Activity

<div align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=Jay-736-Github&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00d4aa&icon_color=1f6feb" alt="Jay's GitHub Stats" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jay-736-Github&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00d4aa" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Jay-736-Github&theme=tokyonight&hide_border=true&background=0d1117&ring=00d4aa&fire=1f6feb&currStreakLabel=00d4aa" alt="GitHub Streak" />
</div>

---

<!-- Footer -->
<div align="center">
  <a href="https://jayportfolio-lac.vercel.app/">Portfolio</a> •
  <a href="https://linkedin.com/in/jay-prakash-arya-23a24017b">LinkedIn</a> •
  <a href="https://github.com/Jay-736-Github">GitHub</a>
  <br /><br />
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:00d4aa&height=100&section=footer" width="100%" alt="Footer Wave" />
</div>
