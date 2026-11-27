# Runbook: TargetDown

**Fires when:** Prometheus cannot scrape a service (`up == 0`) for 30 seconds. **Severity:** page.
While `TargetDown{job="payments"}` fires, Alertmanager **inhibits** checkout error alerts
(they are a consequence, not a second problem).

## 1. Confirm
```promql
up
changes(process_start_time_seconds[15m])
```
```bash
docker compose ps
docker compose logs --tail 50 <service>
```

## 2. Impact
```promql
sum(rate(http_requests_total{job="shop",route="/api/checkout",status="502"}[1m]))
```
```logql
{service="shop"} | json | upstream_error != ""
```
(`payments unreachable` in shop logs = every checkout fails.)

## 3. Fix
```bash
docker compose start <service>        # or: docker compose up -d <service>
```
Check `up == 1` and that the checkout 5xx ratio drops to 0.

## 4. Afterwards
Find out why it stopped (OOM, crash, manual stop, failed deploy) and write it into the incident ticket.
