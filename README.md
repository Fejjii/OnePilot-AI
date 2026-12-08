<h1 align="center">OnePilot AI</h1>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
<img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-agent-1C3C3C">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
<img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-vector%20search-DC244C">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white">
</p>

<p align="center"><b>One AI assistant for company documents, the CRM, email and calendar.<br>A person approves every Gmail draft and calendar event before it is created.</b></p>

<p align="center"><a href="https://www.sofienfejji.com">Portfolio</a> · <a href="docs/architecture.md">Architecture</a> · <a href="docs/capabilities.md">Capabilities</a> · <a href="docs/evaluation.md">Evaluation</a> · <a href="docs/limitations_roadmap.md">Limitations</a></p>

> [!NOTE]
> The public demo is **offline for now**: its backend is not running. You can run the whole stack yourself, see [Run it locally](#run-it-locally).

---

## What it is

Employees lose time hunting through documents, the CRM, email and calendars. I built OnePilot AI as one assistant for a company's daily questions. An employee asks in chat, in English, French, German or Spanish. The agent answers from company documents with sources, ranks leads from the built-in CRM, researches the web, or prepares an email or a meeting.

Reading and answering stay fast. Anything that touches the outside world waits for a person: a Gmail draft or a calendar event is only created after an Owner or Admin approves it. Sending email is switched off by default.

The demo data belongs to **NovaEdge Solutions**, a fictional sample company with 19 seeded documents. It is not OnePilot itself.

| | What to look at |
| --- | --- |
| 🧭 **Routing** | A two-stage, rule-based router picks one of 15 intents and one of 12 routes in a 20-node LangGraph graph. Routing costs no model call, so its evals run offline. [Agent workflow](docs/agent_workflow.md) |
| 📚 **Answers with sources** | Section-aware chunking, one Qdrant collection per company, a weighted reranker, and no model call when the evidence is weak. [RAG system](docs/rag_system.md) |
| ✋ **Human approval** | Email and meeting requests become approval requests. Only an Owner or Admin can decide them. [Safety and privacy](docs/safety_and_privacy.md) |
| 🧪 **Quality** | 1,160 automated tests green in CI with no API keys: every outside service has an offline twin. [Evaluation](docs/evaluation.md) |

## Architecture

```mermaid
flowchart LR
  E(["Employee"]) --> WEB["Web app<br/>Next.js"]
  subgraph App["OnePilot AI"]
    WEB --> API["API<br/>FastAPI"]
    API --> AG["AI agent<br/>LangGraph"]
    AG --> T["Tools<br/>knowledge · web · CRM · email · calendar"]
    API --> RD[("Redis<br/>rate limits")]
    API --> PG[("PostgreSQL<br/>CRM · memory · audit")]
  end
  AG --> LLM["OpenAI"]
  T --> Q[("Qdrant<br/>company documents")]
  T --> S["Web search<br/>Serper"]
  T --> AP{"Approval queue<br/>a person says yes"}
  AP -->|only if approved| G["Gmail and Calendar<br/>private track only"]
```

- **Deterministic routing, model at the edge.** Stage 1 sorts the message into one of 8 classes, stage 2 picks the intent. The model writes answers and drafts; it does not choose the route. Routes call tools from a registry of 10.
- **Outside services behind adapters.** Model, embeddings, vector store, search, email and calendar each have a real adapter and an offline twin. CRM and billing run on mock adapters. CI needs no secrets.
- **Built for more than one company.** Every tenant table carries an organisation id, repositories filter by it, and each company gets its own vector collection. This is enforced in the application, not with database row-level security.
- **Two deployment tracks.** A public demo, which refuses to start in production unless Gmail and Calendar are set to mocks, and a private, authenticated track connected to real Gmail and Calendar.

Deep dive: [docs/architecture.md](docs/architecture.md)

## Tech stack

| Layer | Technology |
| --- | --- |
| Web app | Next.js 16, React 19, TypeScript, Tailwind 4, TanStack Query |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, Alembic, JWT sign-in with 4 roles (Owner, Admin, Member, Viewer) |
| AI | LangGraph, OpenAI chat and embeddings (`text-embedding-3-small`), rule-based router, tool registry, RAG with citations |
| Data | PostgreSQL (15 tables), Redis (rate limits), Qdrant (vectors, in-memory fallback) |
| Integrations | Serper web search, Gmail and Google Calendar (private track) |
| Infrastructure | Docker, Docker Compose, Vercel (web), Railway (API), GitHub Actions |

The default chat model in the repo config is `gpt-4o-mini` (`OPENAI_MODEL`); a deployment can set its own.

## Real vs simulated

| Capability | Public demo track (offline for now) | Private authenticated track |
| --- | --- | --- |
| OpenAI chat and embeddings, Qdrant, PostgreSQL, Redis, Serper | Live when configured | Live |
| Routing, CRM logic, RAG, citations, traces, approvals | Live | Live |
| Gmail drafts | **Simulated** | **Live**, approval-gated |
| Gmail send | Disabled | Disabled |
| Google Calendar writes | **Simulated** | **Live**, approval-gated |
| Speech transcription | Disabled | Available |
| Persistent agent memory | Disabled | Tenant-scoped |
| HubSpot, Stripe | Mock adapters | Mock adapters |

The public demo has cost controls: 20 chat requests a minute and 200 a day per IP address, and a shared budget of 250,000 tokens a day. Full matrix: [docs/capabilities.md](docs/capabilities.md)

## Tests and evals

CI is one GitHub Actions workflow with 3 jobs. On the last run on `main` (15 Sep 2026) it passed:

| Job | Result |
| --- | --- |
| Backend | 927 tests passed (3 skipped), plus the eval suite |
| Frontend | Typecheck, 180 tests, production build |
| Scripts | 53 tests |

The eval suite has 79 labelled cases and all of them pass:

| Suite | Cases | What it runs |
| --- | --- | --- |
| Routing | 57 | The production rule-based router (covers 13 of the 15 intents) |
| RAG | 10 | An offline keyword scorer over the 19 demo documents, not live embeddings or Qdrant |
| Safety | 12 | The prompt-injection filter, the approval policy and a static tenancy check |

These are small, deterministic regression checks with no model call. They are not an accuracy claim, and they report in CI without failing the build yet. Details: [docs/evaluation.md](docs/evaluation.md)

## Run it locally

**Prerequisites:** Python 3.11+, Node.js 20+ and [pnpm](https://pnpm.io/), Docker with Docker Compose. OpenAI and Serper keys are optional: without them the app uses its deterministic and mock fallbacks.

If a stale `VIRTUAL_ENV` is exported from an old checkout, see [docs/local_environment.md](docs/local_environment.md).

```bash
git clone https://github.com/Fejjii/OnePilot-AI.git onepilot-ai
cd onepilot-ai
cp .env.example .env

docker compose up -d postgres redis qdrant

cd backend
uv sync --extra dev   # or: pip install -e ".[dev]"
uv run alembic upgrade head
uv run uvicorn onepilot.api.main:app --reload --port 8000
```

```bash
cd frontend
pnpm install
pnpm dev
```

The frontend defaults to `http://localhost:8000`. Override it with `NEXT_PUBLIC_API_URL` in `frontend/.env.local` if needed.

```bash
cd backend
uv run python scripts/seed_demo.py
```

- App: [http://localhost:3000](http://localhost:3000)
- One-click demo locally: set `PUBLIC_DEMO_ENABLED=true` in the backend env, then use **Try the demo**
- API docs: [http://localhost:8000/docs](http://localhost:8000/docs)
- Health: [http://localhost:8000/health](http://localhost:8000/health)

<details>
<summary>Full Docker stack</summary>

```bash
cp .env.example .env
docker compose build
docker compose up -d
docker compose run --rm migrate
docker compose run --rm seed
```

</details>

### Run the tests

```bash
cd backend && uv run python -m pytest -q
cd frontend && pnpm lint && pnpm typecheck && pnpm test && pnpm build
make test
```

Public-demo smoke test against a backend you run (never print tokens):

```bash
python scripts/smoke_test_public_demo.py --base-url http://localhost:8000
```

Try these in the workspace:

1. `What services does NovaEdge Solutions offer?` (RAG with citations)
2. `Who is my most promising lead?` (CRM)
3. `Draft a follow-up email to my most promising lead.` (drafting and approval)
4. `When am I available tomorrow between 9 AM and 5 PM?` (calendar routing)

Guided walkthrough: [docs/demo_script.md](docs/demo_script.md)

## Limitations

- The public demo is offline for now.
- The JWT is stored in `localStorage`, and there are no refresh tokens or SSO.
- Chat is synchronous: no streaming, no background worker.
- Uploaded files are not kept in object storage; only their chunks are stored.
- The interface and demo documents are English only. Non-English questions use English search variants, not multilingual embeddings.
- No end-to-end browser tests.
- The evals are small and deterministic, and do not gate CI yet.

Full list: [docs/limitations_roadmap.md](docs/limitations_roadmap.md)

## Documentation

| Doc | What it is |
| --- | --- |
| [Architecture overview](docs/portfolio/ARCHITECTURE_OVERVIEW.md) | A short technical scan |
| [Architecture](docs/architecture.md) | System design in depth |
| [Agent workflow](docs/agent_workflow.md) | Routing, tools, approvals |
| [RAG system](docs/rag_system.md) | Ingest, retrieve, cite |
| [Data architecture](docs/data_architecture.md) | PostgreSQL, Redis, Qdrant, tenancy |
| [Capabilities](docs/capabilities.md) | Live vs simulated matrix |
| [Evaluation](docs/evaluation.md) | The offline regression harness |
| [Security](docs/security.md) | Auth, RBAC, guardrails |
| [Safety and privacy](docs/safety_and_privacy.md) | Approvals, isolation, demo memory |
| [Private track setup](docs/private_demo/LIVE_GOOGLE_SETUP.md) | Operator setup, variable names only |
| [Limitations and roadmap](docs/limitations_roadmap.md) | Known gaps |

---

Built by Sofien Fejji. More of my work: [www.sofienfejji.com](https://www.sofienfejji.com) · [GitHub](https://github.com/Fejjii)
