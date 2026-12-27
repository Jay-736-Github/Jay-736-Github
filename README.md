<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Applied AI and GenAI Systems Banner" />
</div>

<br />

<div align="center">
  <a href="https://jayportfolio-lac.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/PORTFOLIO-0b0f17?style=flat-square&logo=vercel&logoColor=2dd4bf" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/jay-prakash-arya-23a24017b" target="_blank">
    <img src="https://img.shields.io/badge/LINKEDIN-0b0f17?style=flat-square&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Jay-736-Github" target="_blank">
    <img src="https://img.shields.io/badge/GITHUB-0b0f17?style=flat-square&logo=github&logoColor=f8fafc" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/badge/LOCATION-HYDERABAD%2C%20IN-0b0f17?style=flat-square&logo=googlemaps&logoColor=f59e0b" alt="Hyderabad" />
  <img src="https://img.shields.io/badge/BIT%20MESRA-CS%20'25%20%E2%80%A2%208.10%20CGPA-0b0f17?style=flat-square&logo=academia&logoColor=818cf8" alt="BIT Mesra" />
</div>

<br />

<!-- KPI Dashboard Row -->
<div align="center">
  <img src="./assets/metrics.svg" width="100%" alt="Engineering Impact KPI Dashboard" />
</div>

<br />

---

## System Overview

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Engineering Profile</h3>
      <p>
        Software Engineer building <b>production GenAI systems</b> and <b>distributed data platforms</b> at <b>Greenbridge.AI</b> for renewable energy.
      </p>
      <ul>
        <li><b>Core focus:</b> LangGraph agents, multimodal RAG (ColPali, pgvector, AWS Neptune), FastAPI SSE streaming, and PySpark/Airflow pipelines on AWS.</li>
        <li><b>Operating principles:</b> Trace before optimizing, fail closed on bad input data, and gate every model change on fixed evaluation sets.</li>
        <li><b>Education:</b> B.Tech in Computer Science &amp; Engineering, Birla Institute of Technology, Mesra (2021–2025).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 Open-Source Activity</h3>
      <p>
        Active contributor to <a href="https://github.com/neul-labs/fastagentic"><code>neul-labs/fastagentic</code></a> (FastAPI + MCP + A2A runtime for production agents):
      </p>
      <ul>
        <li><a href="https://github.com/neul-labs/fastagentic/pull/141"><b>PR #141</b></a> — Added <code>retry</code>, <code>timeout</code> &amp; <code>circuit_breaker</code> to <code>@agent_endpoint</code> with <code>on_retry</code> hooks &amp; 502/503/504 mapping.</li>
        <li><a href="https://github.com/neul-labs/fastagentic/pull/110"><b>PR #110</b></a> — Added LangGraph <code>stream_mode="messages"</code> &amp; multi-mode token + checkpoint streaming.</li>
        <li><a href="https://github.com/neul-labs/fastagentic/pull/106"><b>PR #106</b></a> — Evicted idle rate-limit buckets &amp; switched windows to <code>time.monotonic()</code>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Architecture Blueprint

```mermaid
flowchart LR
    A["Documents & Telemetry\n(Drawings • PDFs • Time-Series)"] --> B["Ingestion & Validation\n(PySpark • EMR • Airflow)"]
    B --> C["Hybrid Knowledge Index\n(ColPali • pgvector • Neptune)"]
    C --> D["Agent Runtime\n(LangGraph • Reranking • Retries)"]
    D --> E["API & Streaming Layer\n(FastAPI • SSE • RBAC)"]
    D -.-> F["Observability & Evals\n(Langfuse • MLflow • Fixed Eval Sets)"]
    E -.-> F
```

---

## Experience

| Period | Role | Organization | Key Outcomes |
|---|---|---|---|
| **Jan 2026 – Present** | Software Engineer Associate | **Greenbridge.AI** *(Hyderabad)* | • Owned retrieval for a **LangGraph** agent over 100–200p electrical drawings (**ColPali, pgvector, AWS Neptune**).<br/>• Cut query latency **5×** (`691s → 139s`) via **Langfuse** tracing &amp; turn/image caps.<br/>• Reduced model cost **2.5×** (`$42.55 → $16.78`) &amp; latency **2.7×** moving Bedrock → Cerebras (eval-gated).<br/>• Built **Setpoint Abnormality** live at **2 solar plants** (est. **$46–48K** savings) using PySpark, EMR, Airflow, FastAPI, React (Remix), RBAC &amp; **150+ tests**.<br/>• Fixed silent retrieval drop bug, closed multi-tenant data exposure, shipped **SSE draft→verified streaming**, and cut dashboard loads **20–30%**. |
| **Nov 2025 – Jan 2026** | Software Engineer Intern | **Greenbridge.AI** *(Hyderabad)* | • Built curtailment-risk forecasting MVP on **2M+ records** (**ROC-AUC 0.56 → 0.78**, LightGBM + Hyperopt) + energy-loss model.<br/>• Designed forecasting layer for a platform projected to recover **$500K–$640K/yr** (200 MW plant). |
| **Apr 2025 – Jul 2025** | SDE Intern | **Security Lit** *(Remote)* | • Shipped **OpenAI API** vulnerability triage agent with **80%** agreement with human reviewers.<br/>• Improved **MySQL** query efficiency **30%** and fixed **Node.js** latency regressions. |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **GenAI & Agents** | ![LangGraph](https://img.shields.io/badge/LangGraph-0b0f17?style=flat-square&logo=langchain&logoColor=2dd4bf) ![LangChain](https://img.shields.io/badge/LangChain-0b0f17?style=flat-square&logo=langchain&logoColor=38bdf8) ![OpenAI](https://img.shields.io/badge/OpenAI_API-0b0f17?style=flat-square&logo=openai&logoColor=f8fafc) ![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-0b0f17?style=flat-square&logo=amazonwebservices&logoColor=fbbf24) ![Multimodal RAG](https://img.shields.io/badge/Multimodal_RAG-0b0f17?style=flat-square&logoColor=2dd4bf) ![Langfuse](https://img.shields.io/badge/Langfuse-0b0f17?style=flat-square&logoColor=818cf8) |
| **ML & Evaluation** | ![LightGBM](https://img.shields.io/badge/LightGBM-0b0f17?style=flat-square&logoColor=38bdf8) ![scikit-learn](https://img.shields.io/badge/scikit--learn-0b0f17?style=flat-square&logo=scikitlearn&logoColor=f59e0b) ![MLflow](https://img.shields.io/badge/MLflow-0b0f17?style=flat-square&logo=mlflow&logoColor=38bdf8) ![Hyperopt](https://img.shields.io/badge/Hyperopt-0b0f17?style=flat-square&logoColor=818cf8) ![Time-Series](https://img.shields.io/badge/Time--Series_Forecasting-0b0f17?style=flat-square&logoColor=2dd4bf) |
| **Data & Cloud** | ![AWS](https://img.shields.io/badge/AWS_EMR_&_Neptune-0b0f17?style=flat-square&logo=amazonwebservices&logoColor=fbbf24) ![PySpark](https://img.shields.io/badge/PySpark-0b0f17?style=flat-square&logo=apachespark&logoColor=f97316) ![Airflow](https://img.shields.io/badge/Airflow-0b0f17?style=flat-square&logo=apacheairflow&logoColor=38bdf8) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-0b0f17?style=flat-square&logo=postgresql&logoColor=60a5fa) ![Redis](https://img.shields.io/badge/Redis-0b0f17?style=flat-square&logo=redis&logoColor=f87171) ![Docker](https://img.shields.io/badge/Docker-0b0f17?style=flat-square&logo=docker&logoColor=38bdf8) |
| **Languages & Web** | ![Python](https://img.shields.io/badge/Python-0b0f17?style=flat-square&logo=python&logoColor=38bdf8) ![TypeScript](https://img.shields.io/badge/TypeScript-0b0f17?style=flat-square&logo=typescript&logoColor=60a5fa) ![SQL](https://img.shields.io/badge/SQL-0b0f17?style=flat-square&logo=mysql&logoColor=2dd4bf) ![C++](https://img.shields.io/badge/C++-0b0f17?style=flat-square&logo=cplusplus&logoColor=818cf8) ![FastAPI](https://img.shields.io/badge/FastAPI-0b0f17?style=flat-square&logo=fastapi&logoColor=2dd4bf) ![React](https://img.shields.io/badge/React_(Remix)-0b0f17?style=flat-square&logo=react&logoColor=38bdf8) ![Node.js](https://img.shields.io/badge/Node.js-0b0f17?style=flat-square&logo=nodedotjs&logoColor=4ade80) |

---

## Selected Projects

| Project | Stack | Summary |
|---|---|---|
| **[Identity Reconciliation Service](https://github.com/Jay-736-Github/Identity-Reconciliation)** | Node.js • TypeScript • Express • MySQL • Prisma | Identifies, links, and merges customer profiles via `/identify` &amp; `/order` APIs with primary–secondary contact logic. |
| **[Web Vulnerability Scanner](https://github.com/Jay-736-Github/Python-Based-Web-Vulnerability-Scanner)** | Python • Requests • Urllib | Modular scanner detecting missing security headers, reflected XSS, directory listings, and insecure HTTP configs. |
| **[Voice-Driven Property Listing](https://github.com/Jay-736-Github/Leapot_Problem_Statement1)** | React • Node.js • Express • MongoDB • Web Speech API | Converts spoken descriptions into validated, structured real-estate listing payloads. |
| **[Real-Time Chat Application](https://github.com/Jay-736-Github/ChatApp)** | React • Express • Socket.io • MongoDB | Live messaging with persistent history and optimized socket + DB read paths. |
| **[Globetrotter Challenge](https://github.com/Jay-736-Github/Globetrotter)** | Next.js • Supabase • Tailwind CSS • TypeScript | Interactive travel guessing game with auth, real-time feedback, and score tracking. |
| **[Recipe Management System](https://github.com/Jay-736-Github/recipe_management_system)** | React • Node.js • Express • MySQL • JWT | Full CRUD platform with JWT authentication and RESTful APIs. |

---

## Activity Metrics

<div align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=Jay-736-Github&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b0f17&title_color=2dd4bf&icon_color=38bdf8&text_color=cbd5e1" alt="GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jay-736-Github&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b0f17&title_color=2dd4bf&text_color=cbd5e1" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Jay-736-Github&theme=tokyonight&hide_border=true&background=0b0f17&ring=2dd4bf&fire=38bdf8&currStreakLabel=2dd4bf&sideLabels=94a3b8&dates=64748b" alt="GitHub Streak" />
</div>

<br />

<div align="center">
  <sub><a href="https://jayportfolio-lac.vercel.app/">Portfolio</a> &#183; <a href="https://linkedin.com/in/jay-prakash-arya-23a24017b">LinkedIn</a> &#183; <a href="https://github.com/Jay-736-Github">GitHub</a></sub>
</div>
