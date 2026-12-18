# game-platform-infra

Shared Kafka/Redis platform for a small online game and its community.
Several "internal teams" (game, community, notification, analytics) use one platform.
The focus is operations: failure drills, monitoring, automation, and incident reports.

## Status

| Phase | Scope | Status |
|---|---|---|
| 1 | DC1: Kafka 3-broker KRaft, Redis Sentinel, Prometheus, Grafana, Loki | done (dashboards provisioned) |
| 2 | C# middleware + load generator, Sentry | todo |
| 3 | Failure drills and incident reports | todo |
| 4 | DC2 + MirrorMaker 2 | todo |
| 5 | Ops scripts, onboarding guide | todo |
| 6 | Ansible rebuild | todo |

## Quick start (DC1)

```bash
cd infra/dc1
docker compose up -d
```

| UI | URL |
|---|---|
| Grafana | http://localhost:3001 |
| Prometheus | http://localhost:9090 |
| Kafka UI | http://localhost:8080 |
| Kafka (host clients) | localhost:29092, 29093, 29094 |
| Redis master (initial) | localhost:26379 |
| Redis Sentinel | localhost:36379 |

Dashboards (Grafana > Platform folder): `Kafka - DC1`, `Redis Sentinel - DC1`.

Windows setup: see [docs/setup-windows.md](docs/setup-windows.md).
Design: see [docs/spec.md](docs/spec.md).
Incident reports: [docs/incidents/](docs/incidents/).

## Layout

```
infra/dc1/        docker compose stack for DC1
docs/spec.md      project spec
docs/incidents/   one report per failure drill
scripts/          ops automation (bash, Python)
src/              C# middleware and load generator
```
