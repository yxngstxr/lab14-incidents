# Runbook: HighErrorRatio

**Fires when:** more than 2 % of a service's requests return 5xx for 5 minutes, and the
service handles more than 0.2 req/s (no alerts on a single error at night).
**Severity:** ticket (the page for checkout comes from the SLO burn-rate alert).

## 1. Which service, which route, which status?
```promql
sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))
sum by (job) (rate(http_requests_total{status=~"5.."}[5m])) / sum by (job) (rate(http_requests_total[5m]))
```
- shop 502 on `/api/checkout` = the error comes from **payments** (shop only forwards it).
- shop 500 on `/api/search` at ~0.5 % = known background noise, below the threshold.

## 2. Read the error messages
```logql
{service="<job>"} | json | level="ERROR" | msg != "request"
{service="<job>"} | json | status >= 500
```
Pick one `request_id` and follow it across services:
```logql
{service=~"shop|payments"} |= "<request_id>"
```

## 3. Mitigate
- Started after a deploy (check `version` in logs) → roll back.
- Upstream unreachable (`upstream_error` in shop logs) → see `target-down.md`.

## 4. Close
Alert resolves by itself once the ratio is under 2 % for one evaluation. Add a note to the ticket.
