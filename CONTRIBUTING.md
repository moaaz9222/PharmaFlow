# Contributing to PharmaFlow

Thank you for contributing to **PharmaFlow**!

## Architecture & Invariants

- **Deterministic Quantitative Logic:** Keep demand forecasting, reorder quantities, and safety-stock calculations inside `services/` rather than inside LLM prompts.
- **Multi-Agent Workflow (`backend/agents/`):** New or updated agents (`ops_agent`, `risk_agent`, `auditor_agent`, `report_agent`) must adhere to the shared `WorkflowState` and structured Pydantic schemas.
- **Medical RAG (`rag/`):** Keep retrieval grounded in indexed PubMed/medical chunks via FAISS.

## Local Setup & Checks

1. Copy `.env.example` to `.env` and add your `GROQ_API_KEY`.
2. Spin up the full stack or run local checks:
   ```bash
   docker compose up --build -d
   ```
   Or validate Python modules locally:
   ```bash
   python -m compileall -q backend core rag services
   ```
3. Never commit `.env` secrets or bulky binary datasets.
