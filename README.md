# lab14-incidents — ShopLab observability lab (Variant A)

Lab work 14: incidents, alerts, SLOs and logs. **Variant A** (Tasks 1–5) + Final Challenge.

- `REPORT.md` — every task: queries, commands, screenshots, answers to the *Explain* questions
- `POSTMORTEM.md` — the Final Challenge incident review
- `report/screens/` — screenshots used in the report; `report/REPORT.docx` / `report/REPORT.pdf` — the same report as documents

## Start the stack

Requirements: Docker with the compose plugin (`docker compose version`).

```bash
mkdir -p dashboards runbooks
docker compose up -d --build
docker compose ps                  # 9 services, all Up
docker compose logs -f webhook     # alert notifications appear here
```

| UI | URL |
|---|---|
| Shop | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana (no login, dashboard **lab14 → ShopLab — RED**) | http://localhost:3000 |
| Loki API | http://localhost:3100 |

## The release

```bash
PAYMENTS_VERSION=1.1.0 docker compose up -d payments    # deploy
docker compose up -d payments                           # roll back to 1.0.0
```

## Layout

```
app/                     shop + payments (one app.py), traffic generator
monitoring/
  prometheus.yml
  rules.yml              final rules: checkout SLO recording rules, burn-rate alerts,
                         HighErrorRatio (replaces ErrorsDetected), TargetDown
  alertmanager.yml       final routing: /pager for severity=page, /tickets otherwise
  starter/               the inherited starter rules.yml / alertmanager.yml (for the before/after in Task 3)
  receiver.py, loki.yml, config.alloy, grafana/
dashboards/shoplab.json  "ShopLab — RED", provisioned automatically
runbooks/                checkout-slo.md, high-error-ratio.md, target-down.md
```

## Check the configs

```bash
docker run --rm -v "$PWD/monitoring:/m" --entrypoint promtool prom/prometheus:v3.16.0 check rules /m/rules.yml
docker run --rm -v "$PWD/monitoring:/m" --entrypoint amtool prom/alertmanager:v0.35.0 check-config /m/alertmanager.yml
curl -X POST localhost:9090/-/reload
curl -X POST localhost:9093/-/reload
```

## Stop

```bash
docker compose down
docker image rm shoplab-app:1
```
