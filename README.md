<div align="center">

![PharmaFlow Hero Banner](docs/images/hero_banner.svg)

<br>

[![CI](https://github.com/moaaz9222/PharmaFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/moaaz9222/PharmaFlow/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/moaaz9222/PharmaFlow?style=for-the-badge&color=38BDF8)](https://github.com/moaaz9222/PharmaFlow/releases/tag/v1.0.0)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![FAISS](https://img.shields.io/badge/Vector_Search-FAISS-0467DF?style=for-the-badge)](https://github.com/facebookresearch/faiss)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)

<br>

![PharmaFlow Multi-Agent Dashboard](docs/screenshots/pharmaflow_dashboard.png)

</div>

---

## 🎯 Overview

**PharmaFlow** is an AI-powered pharmaceutical inventory and supply-chain intelligence platform built for the Digital Egypt Pioneers Initiative (DEPI) capstone. Unlike naive LLM wrappers, PharmaFlow keeps **quantitative forecasting and inventory math strictly inside deterministic business logic**, while specialized LLM agents handle operational reasoning, risk scoring, compliance auditing, and executive reporting backed by **PubMed/FAISS RAG**.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    IN[Inventory & Demand Payload] --> ORCH[Workflow Orchestrator<br/>Per-Step Latency & Error Attribution]
    ORCH --> OPS[1. Ops Agent]
    OPS --> RISK[2. Risk Agent]
    RISK --> AUDIT{3. Auditor Agent}
    AUDIT -->|Rejected| REJ[Halt + Compliance Report]
    AUDIT -->|Approved| REP[4. Report Agent]
    RAG[PubMed / Medical Docs<br/>FAISS Vector Store] <--> API[FastAPI /api/rag & /api/workflows]
    API <--> UI[React + Vite Dashboard]
```

### Key Engineering Highlights
- **Deterministic Orchestrator (`backend/agents/orchestrator/orchestrator.py`):** Sequentially executes `Ops → Risk → Audit → Report` with per-step timing telemetry, fail-fast audit gating, and clean `WorkflowState` attribution.
- **Separation of Quantitative Math & LLM Reasoning:** Demand forecasting and safety-stock calculations remain deterministic in Python services independent of LLM outputs, preventing numerical hallucinations.
- **Medical Evidence RAG (`rag/` & `backend/api/routes/rag.py`):** Indexes pharmaceutical/PubMed literature in FAISS and injects both medical context and live inventory context into grounded responses.
- **Role-Based API & Tests:** FastAPI endpoints protected by role checks (`ADMIN`, `PHARMACIST`, `EXECUTIVE`) plus unit/integration tests in `tests/`.

---

## 📁 Repository Structure

```text
PharmaFlow/
├── backend/
│   ├── agents/           # orchestrator, ops, risk, auditor, report & shared state
│   └── api/              # FastAPI routes (auth, inventory, workflows, rag)
├── core/                 # Embeddings, LLM client & vectorstore wrappers
├── rag/                  # Chunking, indexing, retriever & RAG pipeline
├── services/             # Quantitative supply-chain business logic
├── frontend/             # React + Vite interactive dashboard
├── tests/                # Automated test suite
├── backend.Dockerfile
└── docker-compose.yml
```

---

## 🚀 Quick Start

```bash
cp .env.example .env
# Add GROQ_API_KEY in .env
docker compose up --build -d
```

- **Backend API Docs:** `http://localhost:8000/docs`
- **Health Check:** `GET /api/health`
