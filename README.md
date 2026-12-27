# Self-Hosted DevOps Platform

[![CI/CD](https://github.com/semihbugrasezer/self-hosted-devops/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/semihbugrasezer/self-hosted-devops/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A small self-hosted PaaS. One API call clones a Git repository, builds a Docker image, health-checks it in a candidate container and puts it behind Traefik. Every deployment and its events are stored in PostgreSQL.

> Learning project, built to understand what a deployment platform has to do. It runs locally with Docker Compose and has no automated tests yet; see [Limitations](#limitations).

**Stack:** Node.js, Express, React, Docker Compose, Traefik, PostgreSQL, Redis, Prometheus, Grafana, Loki, GitHub Actions

## How a deployment works

```mermaid
sequenceDiagram
  participant C as Client or CI
  participant API as Platform API
  participant Docker as Docker Engine
  participant Traefik
  participant DB as PostgreSQL

  C->>API: POST /deploy
  API->>API: Check rate limit, token, repo, name, domain
  API->>DB: Create deployment record
  API->>Docker: Clone and build versioned image
  API->>Docker: Start candidate (not routed) and health-check it
  API->>Docker: Start routed container and health-check it
  Traefik->>Docker: Discover it through labels
  API->>Docker: Remove candidate and previous containers
  API->>DB: Write final status
  API-->>C: Deployment, rollout and event list
```

The previous container is removed only after the new one passes its health check. Each step is written to PostgreSQL as an event.

## What is in it

- **Deployment API** (`api/`): deploy, history, event timeline, logs, health and metrics endpoints.
- **Dashboard** (`app/`): React UI for health, deployments, event timelines and logs.
- **Routing:** Traefik finds containers through Docker labels and routes by domain.
- **Access control:** `/deploy` needs a bearer token, is rate-limited and accepts only allowed repository prefixes. The Docker API is reached through a socket proxy, and the API image runs as a non-root user.
- **Observability** (optional profile): Prometheus with alert rules, Alertmanager, Grafana, Loki, Promtail, cAdvisor and Node Exporter.
- **CI:** syntax check, dashboard and image builds, Compose validation and a Trivy scan report.

## Run locally

Requires Docker with Compose.

```sh
git clone https://github.com/semihbugrasezer/self-hosted-devops.git
cd self-hosted-devops
TRAEFIK_HTTP_PORT=8088 TRAEFIK_DASHBOARD_PORT=8089 docker compose up -d --build
```

Open the dashboard at <http://127.0.0.1:8088>, or check the API:

```sh
curl -H "Host: api.localhost" http://127.0.0.1:8088/ready
```

Deploy the included sample service:

```sh
curl -fsS -X POST http://127.0.0.1:8088/deploy \
  -H "Host: api.localhost" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer local-dev-token" \
  -d '{"repo": "file:///sample-service", "name": "sample", "domain": "sample.localhost"}'

curl -H "Host: sample.localhost" http://127.0.0.1:8088/
```

```json
{ "service": "sample-service", "message": "deployed by the self-hosted DevOps platform" }
```

Start the monitoring stack with `docker compose --profile observability up -d --build`. Grafana is on port 3001 and Prometheus on 9090.

`local-dev-token` is the local default from [api/.env.example](api/.env.example). Set your own `DEPLOY_TOKEN` and use TLS before exposing the API.

## API

| Endpoint | Purpose |
| --- | --- |
| `POST /deploy` | Build and deploy a repository that has a Dockerfile |
| `GET /deployments` | Latest deployments |
| `GET /deployments/:id` | One deployment with its events |
| `GET /logs?service=api&tail=120` | Recent container logs |
| `GET /health` · `GET /ready` | Liveness · PostgreSQL and Redis readiness |
| `GET /system/status` | Summary for the dashboard |
| `GET /metrics` | Prometheus metrics |

## Limitations

- No automated tests: `npm test` runs a syntax check only.
- The Trivy scan reports vulnerabilities but does not fail the build.
- A rollout swaps containers. There is no gradual traffic shifting and no automatic rollback after a release.
- `k8s/` and `terraform/` are example configurations and are not part of the deployment path.

## License

[MIT](LICENSE)
