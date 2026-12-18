# Spec: game-platform-infra

## context
- FACT: Built for a job application to a platform infra team (Kafka, Redis, Sentry, LGTM).
- FACT: Target team runs shared middleware for dozens of internal teams, Multi-DC Active-Active.
- FACT: Author background is C#/.NET 8, RabbitMQ/NATS, PowerShell. No prior prod Kafka/Redis.
- FACT: Host is Ryzen 5 5600X (6C/12T), 16GB RAM, Windows 10, NVMe SSD + HDD.
- FACT: Build window is 2026-12-18 to 2026-12-31. Application due 2027-01-03.
- DECISION: Theme is shared middleware for a small game plus its community.

## objectives
- Run a shared Kafka/Redis platform used by four simulated teams.
- Break it on purpose and write incident reports with numbers.
- Show ops automation in bash and Python.
- Show Multi-DC replication with MirrorMaker 2.

## tenants (simulated internal teams)

| Team | Produces | Consumes | Redis use |
|---|---|---|---|
| game | `game.match.ended`, `game.achievement.unlocked`, `game.purchase.completed` | - | presence (TTL keys), leaderboard (ZSET) |
| community | `community.post.created`, `community.comment.created` | game events for activity feed | post cache, rate limit |
| notification | - | achievement, comment events | fan-out via Pub/Sub or Streams |
| analytics | - | all topics | - |

- DECISION: Topic naming is `<team>.<entity>.<event>`.
- DECISION: Each team gets its own consumer group prefix `<team>-`.
- TODO: Per-team ACL and quota once the onboarding script exists.

## platform

| Component | Config | Note |
|---|---|---|
| Kafka DC1 | 3 nodes, KRaft combined mode, RF=3, min.insync=2 | heap 512MB each |
| Redis DC1 | 1 master, 2 replicas, 3 Sentinels, quorum 2 | maxmemory 256MB |
| Metrics | Prometheus, kafka-exporter, redis_exporter | |
| Logs | Loki, Alloy (docker discovery) | |
| Dashboards | Grafana | |
| Errors | Sentry SaaS (free plan) for C# apps | self-hosted needs ~16GB RAM |
| Kafka DC2 | 3 nodes, smaller heap, started only for MM2 drills | phase 4 |

- FACT: DC1 stack verified on Linux Docker 2026-12-18. Idle memory about 1.7GB.
- RISK: Kafka DC1 + DC2 + monitoring may exceed WSL 10GB limit.

## failure drills (planned)

| ID | Drill | Key question | Main metric |
|---|---|---|---|
| INC-001 | Kill one broker, then a second | When do producers with acks=all fail? | ISR size, produce errors |
| INC-002 | Kill Redis master during leaderboard writes | How many score updates are lost? | lost writes, failover time |
| INC-003 | Hot key on one partition (popular player) | How bad does lag get on one partition? | per-partition lag |
| INC-004 | Expire a hot cache key under load | Does the DB fallback stampede? | backend calls per sec |
| INC-005 | Cut DC1 to DC2 link during MM2 replication | What is replication lag and recovery? | MM2 lag, offset sync |

## schedule

| Date | Work |
|---|---|
| 12/18 | BIOS SVM, WSL2, Docker Desktop, repo |
| 12/19-20 | DC1 stack up on Windows, dashboards |
| 12/21-22 | C# middleware, load generator, Sentry SaaS |
| 12/23-25 | INC-001 to INC-004 |
| 12/26-27 | DC2 + MM2, INC-005 |
| 12/28-29 | Ops scripts, onboarding guide |
| 12/30 | Ansible rebuild (cut first if late) |
| 12/31 | README, diagram, buffer |

## constraints
- RISK: A toy project does not replace production experience. Reports must be honest about scale.
- RISK: 16GB RAM. DC2 runs only during MM2 drills.
- DECISION: Kubernetes (Strimzi), AWS, self-hosted Sentry, Redis Cluster deferred to "next steps".

## open_questions
- TODO: README language: English or Korean?
- TODO: Public repo at submission time? (needed for portfolio link)
