# AgentOS

**Enterprise Multi-Tenant Multi-Agent Memory Operating System**
Built on the NVIDIA agentic AI stack (NeMo Agent Toolkit · NeMo Retriever · NIM · NeMo Guardrails) for the NVIDIA Hackathon, Track A.

This repository follows the project roadmap one story at a time. You are at the very first milestone.

---

## Where we are in the roadmap

| Status | Story |
|--------|-------|
| ✅ now  | **Day 1 — Get NIM access working (key + smoke test)** |
| ✅ now  | **Phase 0 — dev environment + services skeleton** |
| ⏭ next | Day 1 — Minimal RAG over your PDFs (embed + rerank) |

---

## What's inside

```
agentos/
├── src/agentos/
│   ├── config.py        # loads + validates settings from .env (no secrets in code)
│   └── nim_client.py    # reusable NVIDIA NIM client: chat + embeddings
├── scripts/
│   └── smoke_test.py    # Day-1 acceptance check: proves NIM access works
├── app/
│   └── main.py          # FastAPI service skeleton (health endpoints)
├── docker-compose.yml   # Postgres+pgvector & Redis — for LATER stories, not today
├── pyproject.toml       # dependencies + packaging
└── .env.example         # template for your secrets
```

---

## Prerequisites

- **Python 3.10+** (`python --version`)
- A free **NVIDIA API key**. Get one in ~5 minutes:
  1. Go to <https://build.nvidia.com> and sign up (free, no credit card).
  2. Click your profile → **API Keys** → **Generate Key**.
  3. Copy the `nvapi-...` key now — it is shown only once.
  - Free tier: 1,000 inference credits, 40 requests/minute. No GPU required.

> You do **not** need Docker for today's smoke test. It's only used in later stories.

---

## Setup (Windows + Git Bash)

From your project root on `D:` in Git Bash:

```bash
# 1. create and activate a virtual environment
python -m venv venv
source venv/Scripts/activate        # Git Bash on Windows uses Scripts/, not bin/

# 2. install the project (editable) + its dependencies
pip install -e .

# 3. create your .env from the template and paste your key
cp .env.example .env
# then open .env and set:  NVIDIA_API_KEY=nvapi-your-real-key
```

(On macOS/Linux the only difference is step 1: `source venv/bin/activate`.)

---

## Run the Day-1 smoke test

```bash
python scripts/smoke_test.py
```

Expected output:

```
Endpoint : https://integrate.api.nvidia.com/v1
Chat     : meta/llama-3.3-70b-instruct
Embedding: nvidia/nv-embedqa-e5-v5

[chat]  reply: NIM OK
[embed] got a vector of dimension 1024

ALL CHECKS PASSED  ✅   NIM access is working.
```

If you see `CONFIG ERROR` → your `.env` is missing the key.
If you see a `401` → the key is wrong.
If you see a `429` → you hit the 40 req/min free limit; wait a minute.

---

## Run the service skeleton (optional today)

```bash
uvicorn app.main:app --reload
# then open http://127.0.0.1:8000/docs
```

---

## What each model is for

- **Chat model** (`meta/llama-3.3-70b-instruct`) — generates answers. Swap to a Nemotron model in `.env` anytime.
- **Embedding model** (`nvidia/nv-embedqa-e5-v5`) — turns text into vectors so we can search by meaning (used next, for RAG).
- **Rerank model** (set in `.env`, wired up in the next story) — reorders search hits so the best evidence comes first.

All three are NVIDIA NIM endpoints. Because the API is **OpenAI-compatible**, the same code will work against **self-hosted NIM containers** later by changing only `NIM_BASE_URL`.
