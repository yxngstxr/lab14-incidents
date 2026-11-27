# Runbook: CheckoutErrorBudgetFastBurn / CheckoutErrorBudgetSlowBurn

**SLO:** 99.5 % of `POST /api/checkout` requests succeed (non-5xx) over 30 days.
**Error budget:** 0.5 % of checkouts = **216 minutes** of full outage per 30 days.

| Alert | Condition | Severity | Meaning |
|---|---|---|---|
| CheckoutErrorBudgetFastBurn | burn rate > 14.4 over 1h **and** 5m | page | 2 % of the monthly budget burned in 1 hour; budget gone in < 2 days |
| CheckoutErrorBudgetSlowBurn | burn rate > 6 over 6h **and** 30m | ticket | 5 % of the budget burned in 6 hours; budget gone in < 5 days |

`burn rate = error ratio / 0.005`

## 1. Confirm (1 minute)
```promql
slo:checkout_errors:ratio_rate5m / 0.005
slo:checkout_errors:ratio_rate1h / 0.005
```
Dashboard: Grafana → lab14 → **ShopLab — RED**, panel "Checkout error budget: burn rate".

## 2. Where do the errors come from?
```promql
sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))
```
- shop `/api/checkout` **502** + payments `/api/pay` **500** → payments returns errors.
- shop 502 and **no** payments 5xx → payments is unreachable: check `up{job="payments"}` and the `TargetDown` alert.

## 3. Was there a change?
```promql
changes(process_start_time_seconds{job="payments"}[1h])
```
```logql
sum by (version) (count_over_time({service="payments"} | json [5m]))
```
A new `version` value right before the errors → a release.

## 4. What do failing requests have in common?
```logql
sum by (card) (count_over_time({service="payments"} | json | status >= 500 [10m]))
{service="payments"} | json | level="ERROR" | msg != "request"
```

## 5. Mitigate
- Errors started with a release → **roll back** first, debug later:
  `docker compose up -d payments` (back to 1.0.0)
- Payments down → `docker compose start payments`, check `docker compose logs payments`.
- Watch the 5m burn rate fall under 1, then the alert resolves.

## 6. Afterwards
Write a blameless postmortem (see `POSTMORTEM.md`), record budget spent:
`increase(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[<incident length>])`.
