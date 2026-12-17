<div align="center">

# ECHOFRAME

**Every decision creates a different reality.**

An experimental causal simulation environment for exploring interconnected systems, manipulating variables and comparing alternative outcomes.

![Build status](https://img.shields.io/badge/status-experimental-8B5CFF?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/API-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-36FFC3?style=flat-square)

</div>

---

## Overview

ECHOFRAME is a local-first causal modelling workbench. A model is represented as a directed graph of events, variables, conditions, probability gates, time inputs, external factors, logic gates and outputs. A deterministic TypeScript engine evaluates the graph in dependency order and records a full sequence of state snapshots.

The included **THE CASCADE EFFECT** model is fictional. It illustrates how a fictional service's sudden user growth could influence server capacity, operating cost, latency, revenue, satisfaction and retention. Its values are illustrative model indexes, not measured company data or scientific forecasts.

## Current implementation

- **System overview:** workspace telemetry derived from the current graph, activity log, topology view and quick actions.
- **Universe editor:** React Flow graph canvas, eight component types, connect/delete/move/select, node inspector, search, minimap, zoom/pan, save, JSON export, duplicate, undo/redo for explicit graph operations and graph validation.
- **Simulation lab:** run, pause/resume playback, reset timeline, configurable duration and speed, state snapshots, variable trajectories, fixed seeds and Monte Carlo ensemble summaries.
- **Parallel universes:** local graph branches with independent starting conditions and fixed-seed outcome comparison.
- **Time machine:** persisted run archive, step-level snapshot scrubbing and non-destructive branching from a selected checkpoint.
- **Explore:** local demonstration model library with duplicate-to-workspace actions.
- **API:** FastAPI authentication, private project CRUD, run storage, public project listing and owner checks.
- **Persistence:** universes and run archives are stored in browser local storage. An authenticated API connection can sync the current universe to the FastAPI service.

The API is optional for local graph editing and simulations. The current implementation does not include WebSocket collaboration, a live public marketplace, hosted deployment configuration, or production identity-provider integration.

## Screenshots

Place captures in `docs/screenshots/` and update this section when publishing a release. Suggested captures:

| Screen | Suggested filename |
|---|---|
| System overview | `overview.png` |
| Universe editor | `editor.png` |
| Simulation lab | `simulation-lab.png` |
| Parallel universes | `parallel-universes.png` |
| Time machine | `time-machine.png` |

## Architecture

```mermaid
flowchart LR
  U[Operator] --> W[React + TypeScript web app]
  W --> RF[React Flow graph editor]
  W --> E[Simulation engine package]
  E --> V[Graph validation]
  E --> D[Dependency ordering]
  E --> S[Deterministic state transitions]
  E --> M[Monte Carlo aggregator]
  W --> LS[(Browser local storage)]
  W -->|Bearer token / REST| API[FastAPI]
  API --> AUTH[Argon2 + JWT authentication]
  API --> DB[(SQLite development / PostgreSQL deployment)]
```

### Monorepo layout

```text
echoframe/
├── apps/
│   ├── web/                      # Vite, React, TypeScript, React Flow
│   └── api/                      # FastAPI, SQLAlchemy, JWT, Alembic
├── packages/
│   └── simulation-engine/        # Pure TypeScript causal engine
├── database/                     # Database notes and schema guidance
├── docs/                         # Architecture and model documentation
├── package.json                  # npm workspaces
└── LICENSE
```

## Technology stack

| Layer | Technology |
|---|---|
| Web application | React, TypeScript, Vite |
| Graph editor | `@xyflow/react` |
| Interface icons | `lucide-react` |
| Causal engine | TypeScript, deterministic seeded PRNG |
| API | Python, FastAPI, Pydantic |
| ORM | SQLAlchemy 2 |
| Database | SQLite for local development; PostgreSQL URL supported |
| Authentication | Argon2 password hashing, signed JWT bearer tokens |
| Migrations | Alembic |
| Engine tests | Node test runner |
| API tests | Pytest + FastAPI TestClient |

## Requirements

- Node.js 20 or newer and npm 10 or newer.
- Python 3.11 or newer for the API.
- PostgreSQL 15+ when using a shared or hosted database. SQLite is the local default.

## Installation

### 1. Install JavaScript dependencies

From the repository root:

```bash
npm install
```

### 2. Start the web application

```bash
npm run dev
```

Open [http://localhost:4173](http://localhost:4173).

The graph editor, demo scenario and simulations run locally in the browser. The browser stores universe branches and the run archive in local storage.

### 3. Start the API (optional)

```bash
cd apps/api
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements-dev.txt
cp .env.example .env
```

For local development, the API defaults to SQLite. To use PostgreSQL, set `ECHOF_DATABASE_URL` in `apps/api/.env`, for example:

```env
ECHOF_DATABASE_URL=postgresql+psycopg://echoframe:your-password@localhost:5432/echoframe
ECHOF_JWT_SECRET=replace-this-with-a-long-random-secret
ECHOF_CORS_ORIGINS=http://localhost:4173
```

Apply schema migrations and start the service:

```bash
alembic upgrade head
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The API docs are available at [http://localhost:8000/docs](http://localhost:8000/docs).

The web app's account control connects to `http://localhost:8000` by default. Override this with `VITE_API_URL` when deploying the web app elsewhere.

## Development commands

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the simulation package and web app for production |
| `npm test` | Run TypeScript engine tests |
| `npm run dev:api` | Start FastAPI with reload (from the repo root, after API dependencies are installed) |
| `cd apps/api && pytest -q` | Run API tests |
| `cd apps/api && alembic upgrade head` | Apply database migrations |

## Simulation model

The engine uses a directed acyclic graph (DAG). An edge's signed weight is read from `edge.weight` or `edge.data.weight`. A variable/output node combines upstream signals as:

\[
T_i(t) = \operatorname{clamp}\left(B_i + R_i\sum_j s_j(t)w_{ji} + g_i t,\; m_i,\; M_i\right)
\]

where:

- \(B_i\) is the node baseline;
- \(R_i = M_i - m_i\) is its value range;
- \(s_j(t)\) is the normalized signal from an upstream node;
- \(w_{ji}\) is the signed edge weight;
- \(g_i\) is the per-step trend;
- \(m_i\) and \(M_i\) are the configured minimum and maximum.

A variable's state moves toward its target using its response coefficient \(a_i\):

\[
X_i(t+1) = X_i(t) + a_i\left(T_i(t)-X_i(t)\right)
\]

Event nodes fire at or after their configured trigger step according to their probability. A seeded xorshift32 generator makes probabilistic decisions reproducible for a fixed seed and graph. The Monte Carlo helper runs seed-offset trials and aggregates mean, median, 10th percentile and 90th percentile values.

This is a deliberately transparent, compact model, not a general-purpose scientific solver. It does not infer causality from observations, estimate coefficients automatically, solve differential equations or certify model validity. The user must define the causal relationships and parameter values.

More detail: [`docs/simulation-model.md`](docs/simulation-model.md).

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/auth/register` | Create account and return bearer token |
| `POST` | `/auth/login` | Authenticate and return bearer token |
| `GET` | `/auth/me` | Current account details |
| `GET` | `/projects` | List owned private projects |
| `POST` | `/projects` | Create a project |
| `GET` | `/projects/{id}` | Read an owned project |
| `PUT` | `/projects/{id}` | Update an owned project |
| `DELETE` | `/projects/{id}` | Delete an owned project |
| `GET` | `/projects/{id}/runs` | List runs for an owned project |
| `POST` | `/projects/{id}/runs` | Store a run result |
| `GET` | `/public/projects` | List projects explicitly marked public |

All private project and run routes require a valid bearer token and verify project ownership. The browser UI currently syncs the current graph as a private project; run history continues to persist locally in the browser.

## Security notes

- Passwords are hashed with Argon2; plaintext passwords are never stored.
- JWT signing secrets must be changed before deployment.
- The default SQLite setup is for local development.
- Configure restrictive CORS origins and HTTPS in production.
- Add rate limiting, email verification, account recovery, secret rotation and deployment monitoring before exposing the API publicly.
- Do not store sensitive or regulated data in demonstration simulations.

## Roadmap

- [x] Deterministic TypeScript simulation engine and graph validation.
- [x] Eight node types and an interactive React Flow canvas.
- [x] Fictional Cascade Effect scenario.
- [x] Run snapshots, local archive and Monte Carlo summaries.
- [x] Parallel graph branches and fixed-seed comparison.
- [x] FastAPI account and private project API.
- [x] Browser-to-API private project sync.
- [ ] WebSocket collaboration and shared cursors.
- [ ] True public publishing, moderation and discovery API.
- [ ] Import/restore from externally shared model files.
- [ ] More distribution families and calibration tools.
- [ ] Full Playwright end-to-end suite and production deployment pipeline.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Please include tests for engine changes and document any change to the simulation equations or graph schema.

## License

MIT. See [`LICENSE`](LICENSE).
