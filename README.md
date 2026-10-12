<h1 align="center">Jay Prakash Arya</h1>
<h3 align="center">AI Engineer | Backend & LLM Systems</h3>

<p align="center">
  <i>Building production AI systems: RAG pipelines, data pipelines, and fast, reliable APIs.</i>
</p>

<p align="center">
  <a href="https://jayportfolio-lac.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-Visit-green?style=for-the-badge&logo=vercel" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/jay-prakash-arya-23a24017b" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
  </a>
  <a href="mailto:jayarya.work@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-red?style=for-the-badge&logo=gmail" alt="Email" />
  </a>
</p>

---

## 👨‍💻 About Me
I'm a Software Engineer at **Greenbridge.AI** (Hyderabad), working on AI products for renewable energy. My day-to-day is LLM agents and multimodal retrieval over large engineering documents, plus the backend and data pipelines that put analytics in front of plant operators.

I care about systems that are measurable and trustworthy: tracing before optimizing, validating inputs before saving data, and evaluating every model change on a fixed test set before shipping it.

**B.Tech in Computer Science & Engineering**, BIT Mesra (CGPA 8.10).

---

## 🧑‍💻 Experience

### ⚡ Greenbridge.AI: *Software Engineer Associate*
**Jan 2026 – Present** • *Hyderabad*

- **Setpoint Abnormality (live at two solar plants):** architected and deployed a system that classifies 5-minute generation intervals against allowed limits, attributes each under/over-generation event to one of five root causes, and quantifies the energy loss in MWh. Plant-estimated savings are about **$46–48K in peak season**.
- Built its pipeline on **PySpark, AWS EMR and Airflow**, with input validation that fails a run instead of saving bad data and **150+ automated tests**. Results are served through **FastAPI** to a **React (Remix)** dashboard with role-based access.
- Own the retrieval system of a **LangGraph** agent over 100–200-page electrical drawing sets (**AWS Neptune, pgvector, ColPali**). Cut a representative query from **691s to 139s (5×)** using Langfuse tracing and caps on images, agent turns and search effort.
- Cut model cost **2.5×** ($42.55 → $16.78) and latency **2.7×** by moving reranking, vision and extraction models from AWS Bedrock to Cerebras, validated on a fixed evaluation set. Paused the rollout when accuracy dropped.
- Fixed a silent retrieval bug that made the agent wrongly answer "not documented", closed a cross-customer data exposure, and cut dashboard load times 20–30% with better indexing and pagination.
- Shipped **SSE streaming**: a fast draft answer first, replaced in place by the verified one.

**Software Engineer Intern** • Nov 2025 – Jan 2026
- Built an MVP curtailment-risk forecasting system on 2M+ time-series records from 3 facilities (ROC-AUC **0.56 → 0.78**, LightGBM + Hyperopt), plus a second model estimating expected energy loss.
- Designed the forecasting layer for a platform projected to recover $500K–$640K/year for a 200 MW renewable plant.

---

### 🔐 Security Lit: *Software Development Engineer Intern*
**Apr 2025 – Jul 2025** • *Remote*

- Added an LLM agent (OpenAI APIs) to the researcher submission workflow for triage and vulnerability assessment, reaching **80% agreement** with human decisions.
- Improved MySQL query efficiency by **30%** and fixed latency regressions in Node.js services.
- Integrated JIRA and Slack APIs, and contributed to R&D on a custom vulnerability scanner inspired by Nuclei.
---

## 🧠 Technical Skills

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, SQL, C++, JavaScript |
| **Backend & Data** | FastAPI, PostgreSQL, pgvector, AWS Neptune, Airflow, PySpark, Redis, Docker, Node.js, Express |
| **LLM & AI** | LangGraph, LangChain, multimodal RAG, LLM reranking, Langfuse, AWS Bedrock |
| **ML** | LightGBM, scikit-learn, MLflow, time-series forecasting |
| **Cloud & Tools** | AWS (EMR, Bedrock), Git, GitHub, REST APIs |

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://airflow.apache.org)
[![Spark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org)

---

## 💼 Personal Projects

### 🔹 Identity Reconciliation Service
**Node.js, TypeScript, Express, MySQL, Prisma** • [GitHub](https://github.com/Jay-736-Github/Identity-Reconciliation)
Reconciliation engine that identifies, links and merges customer profiles through `/identify` and `/order` APIs using primary-secondary contact logic.

### 🔹 Python-Based Web Vulnerability Scanner
**Python, Requests, Urllib** • [GitHub](https://github.com/Jay-736-Github/Python-Based-Web-Vulnerability-Scanner)
Modular scanner that detects missing security headers, reflected XSS, directory listings and insecure HTTP configurations across multiple targets.

### 🔹 Voice-Driven Property Listing Tool
**React, Node.js, Express, MongoDB, Web Speech API** • [GitHub](https://github.com/Jay-736-Github/Leapot_Problem_Statement1)
Agents create real-estate listings by voice; speech is converted into validated, structured listing data.

### 🔹 Real-Time Chat Application
**React, Express, Socket.io, MongoDB** • [GitHub](https://github.com/Jay-736-Github/ChatApp)
Live messaging with persistent history; reduced latency by optimizing socket handling and DB reads.

### 🔹 Globetrotter Challenge
**Next.js, Supabase, Tailwind CSS, TypeScript** • [GitHub](https://github.com/Jay-736-Github/Globetrotter)
Interactive travel guessing game with authentication, real-time feedback and score tracking.

### 🔹 Recipe Management System
**React, Node.js, Express, MySQL, JWT** • [GitHub](https://github.com/Jay-736-Github/recipe_management_system)
Full CRUD recipe app with JWT authentication and RESTful APIs.

### 🔹 Snake-Nado 🎮
**JavaScript, HTML, CSS** • [GitHub](https://github.com/Jay-736-Github/Snake-Game) • [Play Online](https://snakenado-jays-projects-b04bef62.vercel.app/)
Snake game with a hand-built game loop, increasing difficulty and live score.

---

## 🎓 Education
**B.Tech in Computer Science & Engineering**, Birla Institute of Technology, Mesra
Nov 2021 – May 2025 • CGPA 8.10

---

## 📫 Connect With Me
- 💌 Email: [jayarya.work@gmail.com](mailto:jayarya.work@gmail.com)
- 💼 LinkedIn: [jay-prakash-arya](https://linkedin.com/in/jay-prakash-arya-23a24017b)
- 🌐 Portfolio: https://jayportfolio-lac.vercel.app/
