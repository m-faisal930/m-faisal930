<h1 align="center">Muhammad Faisal</h1>
<h3 align="center">AI Engineer | Client-Facing, Forward-Deployed | LLM Agents, RAG, Python</h3>

<p align="center">
  <a href="https://faisal-portfolio-gilt.vercel.app/">Portfolio</a> •
  <a href="https://drive.google.com/file/d/19djC3B_dTF3H5nGUJ9EJAhdUzV0IMzjY/view?usp=sharing">Resume</a> •
  <a href="https://www.linkedin.com/in/mfaisal01/">LinkedIn</a> •
  <a href="mailto:faisal.muhammad7363@gmail.com">Email</a>
</p>

<p align="center">
  Lahore, Pakistan (UTC+5) · Open to remote roles and travel
</p>

---

## About Me

I'm an AI engineer who does my best work **close to the customer**. I work directly with clients to learn how their business actually runs, then build **LLM agents and RAG systems into the tools they already use**, and stay with them in production through demos, training, feedback and fixes until the system saves them real time.

Since April 2025 I've shipped two production AI products with real users: **RoRo**, an AI operations assistant for a real estate brokerage, and **Sportiv.ai**, a sports-contract compliance platform built with a lawyer client.

### How I work

1. **Discover**: learn the client's workflow first-hand and find the work worth automating
2. **Scope**: turn vague needs into something small enough to ship and measure
3. **Build in**: connect AI to the systems the team already runs on (email, calendars, accounting, documents)
4. **Make it trustworthy**: grounded answers with citations, deterministic checks on numbers, eval sets, human review where mistakes are costly
5. **Stay with it**: demos and training, production support, and iteration on real feedback

---

## Featured Work

### RoRo: AI operations assistant for real estate brokerages
**Evolve Edge Technologies · Live in production** · [Read the case study](https://faisal-portfolio-gilt.vercel.app/projects/roro)

A chat-first assistant (text and voice) and dashboard that runs a brokerage's back office from plain-language requests.

- Work directly with the client's agents and staff: requirement calls, scoping, demos, training and production support
- Integrated **Gmail, Google Calendar and Contacts** (OAuth, scheduled sync, AI-assisted follow-ups) and **QuickBooks** (invoices, commission splits, payouts)
- Built the **proactive suggestions engine**: **27 kinds** of next-action prompts from deal stages, deadlines, payments and client activity
- Extended the **LangGraph agent** behind a **13-route intent router**, measured by a **148-case eval set**
- Grounded policy answers in retrieved documents plus a **deterministic calculator**, so figures are computed, not generated
- Shipped **LLM extraction of signed offers** into deal deadlines, with human review and calendar sync
- Built an **Impact Report** that values time saved using benchmarks agreed with the client

**Tech:** Python, Django REST, LangGraph, OpenAI, Pinecone, PostgreSQL, Redis / RQ, Next.js, TypeScript, Docker, GitHub Actions

---

### Sportiv.ai: AI compliance checks for sports contracts
**Amrood Labs · Live with real users** · [sportiv.ai](https://sportiv.ai/)

- Built **directly with the client, a lawyer**, who defined what a contract review has to check
- RAG over **2,700+ federation regulations and 1,700+ CAS precedents (~1.3 GB)**: OCR, chunking, embeddings, Pinecone vector search
- Hybrid **rules + LLM** workflow around a **42-clause compliance taxonomy**, producing cited risk reports in **under a minute**
- Async worker service with Redis-backed queues, retries and staged jobs
- Cut token usage by **61.5%** and improved OCR robustness for Romanian-language contracts

**Tech:** Python, FastAPI, OpenAI, Pinecone, PostgreSQL, Redis, BullMQ, AWS (EC2, S3), OCR

---

### Parho Pakistan: AI-driven sponsorship and academic monitoring platform
[parhopakistan.com](http://www.parhopakistan.com/)

- Platform for **4 stakeholder groups** with **8 backend modules**: auth, onboarding, case management, attendance, academic performance
- Two onboarding pipelines (4-step student, 7-step school) with document uploads and validation
- **LLM-powered chatbot** and a recommendation feed ranking cases by urgency, recency and funding
- Docker, JWT auth, cloud media storage and Socket.IO real-time messaging

**Tech:** Node.js, Express.js, MongoDB, React.js, OpenAI API, Socket.IO, JWT, Docker

---

## Experience

**AI Engineer, Evolve Edge Technologies** · Oct 2026 – Present
Building RoRo with and for a real estate brokerage: client discovery, demos, training and production support, plus the LangGraph agent, integrations, Django backend and Next.js dashboard.

**AI Engineer, Amrood Labs** · Apr 2025 – Sep 2026
Production AI applications and FastAPI services: RAG pipelines, document intelligence, async processing, and Sportiv.ai built directly with a lawyer client.

**Backend AI Engineer, CBSOL Pvt Ltd**
Backend services with Python, FastAPI and REST APIs, AI-enabled backend workflows, cloud deployment and backend architecture.

---

## Tech Stack

### Client Delivery
![Requirements Discovery](https://img.shields.io/badge/Requirements_Discovery-111?style=for-the-badge)
![Scoping](https://img.shields.io/badge/Scoping-111?style=for-the-badge)
![Demos & Training](https://img.shields.io/badge/Demos_%26_Training-111?style=for-the-badge)
![Production Support](https://img.shields.io/badge/Production_Support-111?style=for-the-badge)

### AI & LLM Systems
![LangGraph](https://img.shields.io/badge/LangGraph-111?style=for-the-badge&logo=langchain)
![LangChain](https://img.shields.io/badge/LangChain-111?style=for-the-badge&logo=langchain)
![CrewAI](https://img.shields.io/badge/CrewAI-111?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-111?style=for-the-badge)
![Claude](https://img.shields.io/badge/Claude-111?style=for-the-badge&logo=anthropic)
![RAG](https://img.shields.io/badge/RAG-111?style=for-the-badge)
![Tool Calling](https://img.shields.io/badge/Tool_Calling-111?style=for-the-badge)
![Structured Outputs](https://img.shields.io/badge/Structured_Outputs-111?style=for-the-badge)
![Agent Evals](https://img.shields.io/badge/Agent_Evals-111?style=for-the-badge)
![Embeddings](https://img.shields.io/badge/Embeddings-111?style=for-the-badge)
![Vector Search](https://img.shields.io/badge/Vector_Search-111?style=for-the-badge)
![OCR](https://img.shields.io/badge/OCR-111?style=for-the-badge)

### Languages
![Python](https://img.shields.io/badge/Python-111?style=for-the-badge&logo=python)
![TypeScript](https://img.shields.io/badge/TypeScript-111?style=for-the-badge&logo=typescript)
![JavaScript](https://img.shields.io/badge/JavaScript-111?style=for-the-badge&logo=javascript)
![SQL](https://img.shields.io/badge/SQL-111?style=for-the-badge&logo=postgresql)

### Backend & APIs
![FastAPI](https://img.shields.io/badge/FastAPI-111?style=for-the-badge&logo=fastapi)
![Django REST](https://img.shields.io/badge/Django_REST-111?style=for-the-badge&logo=django)
![Flask](https://img.shields.io/badge/Flask-111?style=for-the-badge&logo=flask)
![Node.js](https://img.shields.io/badge/Node.js-111?style=for-the-badge&logo=nodedotjs)
![Express.js](https://img.shields.io/badge/Express.js-111?style=for-the-badge&logo=express)
![REST APIs](https://img.shields.io/badge/REST_APIs-111?style=for-the-badge)
![WebSockets](https://img.shields.io/badge/WebSockets-111?style=for-the-badge)
![Background Workers](https://img.shields.io/badge/RQ_%2F_BullMQ_Workers-111?style=for-the-badge)

### Integrations
![Google Workspace APIs](https://img.shields.io/badge/Google_Workspace_APIs-111?style=for-the-badge&logo=google)
![QuickBooks](https://img.shields.io/badge/QuickBooks-111?style=for-the-badge&logo=quickbooks)
![Stripe](https://img.shields.io/badge/Stripe-111?style=for-the-badge&logo=stripe)
![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-111?style=for-the-badge)

### Data & Infrastructure
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111?style=for-the-badge&logo=postgresql)
![MongoDB](https://img.shields.io/badge/MongoDB-111?style=for-the-badge&logo=mongodb)
![Redis](https://img.shields.io/badge/Redis-111?style=for-the-badge&logo=redis)
![Pinecone](https://img.shields.io/badge/Pinecone-111?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS_(EC2,_S3)-111?style=for-the-badge&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-111?style=for-the-badge&logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-111?style=for-the-badge&logo=githubactions)
![Sentry](https://img.shields.io/badge/Sentry-111?style=for-the-badge&logo=sentry)

### Frontend
![Next.js](https://img.shields.io/badge/Next.js-111?style=for-the-badge&logo=nextdotjs)
![React](https://img.shields.io/badge/React-111?style=for-the-badge&logo=react)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-111?style=for-the-badge&logo=tailwindcss)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-111?style=for-the-badge&logo=reactquery)

---

## Achievements

- **2nd Place, PSIFI XVI Web Shark (LUMS, Jan 2025)**: built a full-stack app in 2 days against 80+ university teams
- **3rd Place, Full Stack Development Hackathon (Decentral Developers, Jun 2024)**

---

## Currently Focused On

- Embedding with real businesses and shipping **AI agents into their day-to-day workflows**
- **Agent reliability**: routing evals, grounded answers, deterministic checks, human review
- **Integrations** that let AI act inside the tools teams already use
- **Measuring impact**: time saved, agreed with the client, not just claimed

---

## Connect With Me

- **Portfolio:** [faisal-portfolio-gilt.vercel.app](https://faisal-portfolio-gilt.vercel.app/)
- **Resume:** [Google Drive (PDF)](https://drive.google.com/file/d/19djC3B_dTF3H5nGUJ9EJAhdUzV0IMzjY/view?usp=sharing)
- **LinkedIn:** [linkedin.com/in/mfaisal01](https://www.linkedin.com/in/mfaisal01/)
- **Email:** faisal.muhammad7363@gmail.com
</details>
