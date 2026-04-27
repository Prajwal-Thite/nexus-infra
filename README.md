# nexus-infra

> Orchestration layer for the Nexus platform — a production-style microservices application built with Node.js, GraphQL, BullMQ, and full Grafana Cloud observability.

This repository contains the Docker Compose configuration and Grafana Alloy setup that ties all services together. It is one of three repositories that make up the platform:

| Repository | Role |
|---|---|
| [nexus-api](https://github.com/Prajwal-Thite/nexus-api) | GraphQL API — Apollo Server v5, Prisma ORM, PostgreSQL |
| [nexus-worker](https://github.com/Prajwal-Thite/nexus-worker) | Background job processor — BullMQ, outbox pattern |
| **nexus-infra** (this repo) | Orchestration — Docker Compose, Grafana Alloy |

---

## Architecture

```
           ┌──────────────────────────────────────────────────┐
           │                  Docker Network                   │
           │                                                   │
           │   ┌──────────┐  GraphQL   ┌──────────────────┐  │
Client ────────▶   :9891   │◀──────────│       api        │  │
           │   └──────────┘            │  Apollo Server   │  │
           │                           │  Prisma + PG     │  │
           │                           └────────┬─────────┘  │
           │                                    │ enqueue     │
           │                           ┌────────▼─────────┐  │
           │                           │      Redis        │  │
           │                           └────────┬─────────┘  │
           │                                    │ consume     │
           │                           ┌────────▼─────────┐  │
           │                           │     worker        │  │
           │                           │  BullMQ + outbox  │  │
           │                           └──────────────────┘  │
           │                                                   │
           │   ┌───────────────────────────────────────────┐  │
           │   │  Grafana Alloy                             │  │
           │   │  scrapes metrics → Grafana Cloud           │  │
           │   │  forwards logs   → Grafana Loki            │  │
           │   └───────────────────────────────────────────┘  │
           └──────────────────────────────────────────────────┘
```

**Request flow:**
1. Client sends a GraphQL mutation to the `api`
2. `api` writes the job to the outbox (PostgreSQL) and enqueues it in Redis
3. `worker` picks up the job from the BullMQ queue and processes it
4. Grafana Alloy scrapes Prometheus metrics from both `api` and `worker` every 15s and ships them to Grafana Cloud

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose v2
- [Git](https://git-scm.com/)
- Grafana Cloud account (for observability — optional for local development)

---

## Local setup

Clone all three repositories into the same directory, then start the stack:

```bash
# 1. Create a workspace directory
mkdir my-workspace && cd my-workspace

# 2. Clone all three repos
git clone https://github.com/Prajwal-Thite/nexus-infra .
git clone https://github.com/Prajwal-Thite/nexus-api api
git clone https://github.com/Prajwal-Thite/nexus-worker worker

# 3. Set up environment variables
cp .env.example .env
# Edit .env and fill in your values

# 4. Start the full stack
docker compose up --build
```

> **Note:** The `api/` and `worker/` directories must exist as siblings to `docker-compose.yml` for the build contexts to resolve correctly.

---

## Environment variables

Copy `.env.example` to `.env` and fill in the values before starting the stack.

| Variable | Description |
|---|---|
| `POSTGRES_USER` | PostgreSQL username |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | PostgreSQL database name |
| `DATABASE_URL` | Full PostgreSQL connection string |
| `METRICS_TOKEN` | Bearer token protecting `/metrics` endpoints |
| `LOKI_URL` | Grafana Loki push URL |
| `LOKI_USERNAME` | Loki basic auth username |
| `LOKI_PASSWORD` | Loki basic auth password |
| `PROMETHEUS_URL` | Grafana Cloud Prometheus remote write URL |
| `PROMETHEUS_USERNAME` | Prometheus basic auth username |
| `PROMETHEUS_PASSWORD` | Prometheus basic auth password |

---

## Services

| Service | Port | Description |
|---|---|---|
| `api` | `9891` | GraphQL endpoint |
| `api` | `9465` | Prometheus metrics (bearer token protected) |
| `worker` | `9467` | Prometheus metrics (bearer token protected) |
| `postgres` | `5433` | PostgreSQL |
| `redis` | `6379` | Redis (BullMQ queues) |
| `alloy` | internal | Grafana Alloy — scrapes and forwards metrics |

---

## Observability

Grafana Alloy runs as a sidecar and scrapes metrics from both services over the internal Docker network (ports `9464` and `9466` — not exposed publicly). Scraped metrics are forwarded to Grafana Cloud via Prometheus remote write. Logs are shipped to Grafana Loki via `winston-loki` directly from each service.

To skip observability for local development, remove the `alloy` service from `docker-compose.yml` and leave the Loki/Prometheus variables empty.
