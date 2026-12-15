# MRF Dealer Operations

One web app for MRF's Sales and Finance teams: credit recovery and warranty claims, dealer lookup and
watch list, follow-up tasks, next-month demand forecast, and two AI features built last. Piloted in 2
regions on **synthetic data**. Fictional training project.

**Status (15 Dec 2026):** design phase. The PRD is final; the database design and architecture
diagrams are under review. There is no application code yet.

## What is here

| Path | What |
|---|---|
| [`docs/prd/vinay-joshi-final-prd-rev2.md`](docs/prd/vinay-joshi-final-prd-rev2.md) | The final PRD: the source of truth |
| [`docs/tech-stack.md`](docs/tech-stack.md) | The locked tech stack |
| [`design/`](design/) | System context diagram, module map, dependency diagram |
| [`design/database/`](design/database/) | Database design (DBML) and slice plan (build order) |
| [`DECISIONS.md`](DECISIONS.md) | Decisions made with the owner, and open questions |
| [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md) | Rules for AI agents and contributors |

## Tech stack

Backend: Python 3.12, FastAPI, SQLAlchemy 2.0, Alembic, PostgreSQL 17.
Frontend: React 19, TypeScript 5.9, Vite 7, React Router 7, TanStack Query 5, Tailwind CSS 4, shadcn/ui.
Runtime: Node 22, Docker, Cloud Run. Full table: [`docs/tech-stack.md`](docs/tech-stack.md).

## Ground rules

- Synthetic data only, with a "Synthetic data" banner on every page (PRD §11).
- No secrets in the repo; secrets come from the environment (PRD §14).
- Work happens on `feature/<topic>` branches; the owner reviews and merges every pull request.
