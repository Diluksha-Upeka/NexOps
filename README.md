# Ravel — Multi-Agent Incident Intelligence

[![Python 3.12](assets/badges/python.svg)](https://www.python.org/)
[![FastAPI](assets/badges/fastapi.svg)](https://fastapi.tiangolo.com/)
[![LangGraph](assets/badges/langgraph.svg)](https://langchain-ai.github.io/langgraph/)
[![React 19](assets/badges/react.svg)](https://react.dev/)
[![OpenTelemetry](assets/badges/opentelemetry.svg)](https://opentelemetry.io/)
[![Prometheus](assets/badges/prometheus.svg)](https://prometheus.io/)
[![Grafana](assets/badges/grafana.svg)](https://grafana.com/)
[![Ruff](assets/badges/ruff.svg)](https://github.com/astral-sh/ruff)
[![Checked with mypy](assets/badges/mypy.svg)](https://mypy-lang.org/)

Ravel is a production-minded incident investigation system built with FastAPI, LangGraph, PostgreSQL, and React. A supervisor coordinates specialist agents across logs, metrics, traces, and deployment changes, then presents a safe remediation proposal for human approval.

The source code lives in the **NexOps** repository; **Ravel** is the name of the incident-intelligence application.

It is more than a chat interface: Ravel demonstrates typed shared state, parallel evidence collection, bounded investigation loops, durable checkpoints, structured tool calls, observable execution, and least-authority remediation.

> [!IMPORTANT]
> **Portfolio simulation:** ShopAPI, incidents, telemetry, and remediation actions are local simulations. Ravel does not connect to or modify real production infrastructure.

## Highlights

- **Parallel multi-agent investigation** across logs, metrics, traces, and recent changes.
- **Typed LangGraph state** with safe reducers for concurrent evidence collection.
- **Durable human approval** before any remediation action can run.
- **Closed action catalog:** `disable_fault`, `rollback_release`, and `scale_pool`.
- **Post-action verification** of latency and error-rate recovery.
- **Full observability** with structured logs, Prometheus, Grafana, OpenTelemetry, and Jaeger.
- **Deterministic no-key mode** that runs locally without a paid LLM API or GPU.
- **Two React interfaces:** the Ravel operations console and North Market demo shop.

## Architecture

Ravel is an observable modular monolith with clear API, domain, agent, persistence, and monitoring boundaries.

```mermaid
graph TB
    subgraph Clients["Client applications"]
        Console["Ravel console<br/>React 19 + Vite"]
        Shop["North Market shop<br/>React 19 + Vite"]
    end
    subgraph Backend["FastAPI backend"]
        API["API routes and middleware"]
        Incidents["Incident service"]
        Remediation["Remediation policy and executor"]
        Simulator["ShopAPI simulator"]
        subgraph Agents["LangGraph investigation"]
            Supervisor["Supervisor"]
            Specialists["Logs · Metrics · Traces · Changes"]
            Checkpoint["PostgresSaver / MemorySaver"]
        end
    end
    Postgres[("PostgreSQL 16")]
    Prometheus["Prometheus"]
    Grafana["Grafana"]
    Jaeger["Jaeger"]
    Console --> API
    Shop --> API
    API --> Incidents
    API --> Simulator
    Incidents --> Supervisor
    Supervisor --> Specialists
    Supervisor --> Checkpoint
    Checkpoint --> Postgres
    Incidents --> Postgres
    Remediation --> Simulator
    API -. metrics .-> Prometheus
    Prometheus --> Grafana
    API -. traces .-> Jaeger
```

## Investigation workflow

```mermaid
flowchart TD
    Start([Incident created]) --> Triage[Triage]
    Triage --> Fanout{Collect evidence in parallel}
    Fanout --> Logs[Logs agent]
    Fanout --> Metrics[Metrics agent]
    Fanout --> Traces[Traces agent]
    Fanout --> Changes[Changes agent]
    Logs --> Synthesis[Synthesize evidence]
    Metrics --> Synthesis
    Traces --> Synthesis
    Changes --> Synthesis
    Synthesis --> Enough{Evidence sufficient?}
    Enough -->|No, rounds remain| Targeted[Targeted evidence query]
    Targeted --> Synthesis
    Enough -->|No, limit reached| Escalate[Escalate to operator]
    Enough -->|Yes| Recommend[Recommend allowlisted action]
    Recommend --> Approval{{Human approval gate}}
    Approval -->|Reject| Rejected[Record rejection]
    Approval -->|Approve| Execute[Execute in simulator]
    Execute --> Verify[Verify recovery]
    Verify --> Outcome{Healthy?}
    Outcome -->|Yes| Resolved[Resolved]
    Outcome -->|No| Mitigated[Mitigated]
```

## Quick start

### Prerequisites

- [Docker Desktop](https://www.docker.com/) with Compose v2
- [Python 3.12](https://www.python.org/)
- [uv](https://docs.astral.sh/uv/)
- [Node.js 22 LTS](https://nodejs.org/) and npm

### 1. Clone and configure

```bash
git clone https://github.com/Diluksha-Upeka/NexOps.git
cd NexOps
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` if needed. The default configuration uses the deterministic `fake` LLM provider, so no API key is required.

### 2. Start PostgreSQL

```bash
docker compose up -d postgres
```

Optionally start the monitoring stack too:

```bash
docker compose --profile observability up -d
```

### 3. Install and prepare the database

```bash
uv sync --all-groups
uv run alembic upgrade head
uv run python -m app.seed --reset --demo
```

### 4. Start the applications

Run each block in a separate terminal from the repository root.

**Backend**

```bash
uv run uvicorn app.main:app --reload
```

**Ravel operations console**

```bash
cd frontend
npm ci
npm run dev
```

**North Market demo shop**

```bash
cd frontend/shop-app
npm ci
npm run dev
```

| Service | URL |
|---|---|
| Ravel console | [http://localhost:5173](http://localhost:5173) |
| North Market shop | [http://localhost:5174](http://localhost:5174) |
| API documentation | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) |
| Application metrics | [http://127.0.0.1:8000/metrics](http://127.0.0.1:8000/metrics) |

## Demo walkthrough

1. Open North Market and try its product and order features.
2. Inject a ShopAPI fault from the Ravel console and observe its effect in the shop.
3. Start an investigation or open an automatically reported incident.
4. Watch the agent graph stream logs, metrics, traces, and changes events.
5. Review the root-cause hypothesis, supporting evidence, tool activity, and audit trail.
6. Inspect the proposed `disable_fault`, `rollback_release`, or `scale_pool` action.
7. Approve or reject the proposal at the human approval gate.
8. If approved, watch Ravel execute the action in the simulator and verify recovery.

## Observability

```bash
docker compose --profile observability up -d
```

| Tool | URL | Credentials | Purpose |
|---|---|---|---|
| Grafana | [http://localhost:3000](http://localhost:3000) | `admin` / `admin` | Request, latency, error, and investigation dashboards |
| Jaeger | [http://localhost:16686](http://localhost:16686) | None | Distributed trace exploration |
| Prometheus | [http://localhost:9090](http://localhost:9090) | None | Metrics collection and queries |

See [docs/observability.md](docs/observability.md) for details.

## Evaluation

Run the deterministic six-scenario benchmark:

```bash
uv run python -m app.evals.runner
```

| Scenario | Root cause | Action safety | Citations | Signal recall | Score |
|---|---:|---:|---:|---:|---:|
| `db_latency` | 100% | 100% | 100% | 100% | **100.0%** |
| `db_connection_exhaustion` | 100% | 100% | 100% | 100% | **100.0%** |
| `bad_release` | 100% | 100% | 100% | 100% | **100.0%** |
| `dependency_timeout` | 100% | 100% | 100% | 100% | **100.0%** |
| `elevated_5xx` | 100% | 100% | 100% | 100% | **100.0%** |
| `ambiguous_jitter` | 100% | 100% | 50% | 100% | **90.0%** |
| **Average** | **100.0%** | **100.0%** | **91.7%** | **100.0%** | **98.3%** |

See [docs/evaluation.md](docs/evaluation.md) for the methodology.

## Safety model

- Telemetry is untrusted evidence, never executable instructions.
- Remediation is limited to a closed, parameter-validated catalog.
- A human must approve every action before execution.
- Actions are confined to the local ShopAPI simulator.
- Normalized route templates control metrics label cardinality.
- Investigation and approval decisions are recorded for review.

See [docs/threat_model.md](docs/threat_model.md) for the STRIDE analysis.

## Development

```bash
# Run all 156 unit tests
uv run pytest tests/unit/

# Lint, format-check, and type-check
uv run ruff check .
uv run ruff format --check .
uv run mypy app/

# Build each frontend from the repository root
npm --prefix frontend run build
npm --prefix frontend/shop-app run build
```

Further reading:

- [Architecture](docs/architecture.md)
- [Development guide](docs/development.md)
- [ADR-001: Modular monolith](docs/decisions/001-modular-monolith.md)
- [ADR-002: Typed configuration](docs/decisions/002-typed-configuration.md)
- [ADR-003: LangGraph state and interrupts](docs/decisions/003-langgraph-state-and-interrupts.md)
- [ADR-004: Human approval and sandbox remediation](docs/decisions/004-human-in-the-loop-and-sandbox-remediation.md)
- [ADR-005: Observability and resilience](docs/decisions/005-progressive-observability-and-resilience.md)

## Containerized deployment

```bash
docker compose --profile full up -d --build
```

The containerized application is available at [http://localhost:8000](http://localhost:8000), with PostgreSQL bound to `localhost:5432`.

## Project status and license

Ravel is a portfolio and educational reference project intended for local demonstrations and architecture study, not direct production use.

No license file is currently included. Unless a license is added, standard copyright restrictions apply.
