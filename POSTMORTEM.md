# Postmortem: checkout failures after payments 1.1.0 + payments outage

**Date:** 2026-11-27 · **Duration:** 22 min (14:26–14:48 UTC) · **Severity:** SEV-2 (checkout degraded, 2 min fully down)
**Author:** Zangar · **Status:** resolved · *Blameless: this document is about how the system allowed the failure, not about who made it.*

## Summary

At 14:25:53 payments 1.1.0 was deployed. Its new unionpay client rejects the KZT currency, so every unionpay payment
(~10 % of all checkouts) failed with 500, which the shop returned to customers as 502. At 14:40:53 the payments service
was stopped for 2 minutes, and during that time **every** checkout failed with "payments unreachable". The incident ended
with a rollback to payments 1.0.0 at 14:47:53.

## Impact

```promql
sum by (status) (increase(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[22m] @ <14:48:00Z>))   # 255  (all 502)
sum(increase(http_requests_total{job="shop",route="/api/checkout"}[22m] @ <14:48:00Z>))                            # 1228
```

![impact](report/screens/fc_04_impact_increase.png)

| | value |
|---|---|
| failed checkouts | **255 of 1228 (20.8 %)** in 22 minutes |
| … because of the unionpay bug (14:26–14:41 and 14:43–14:48) | ~105, error ratio 9.4–10.2 % (only unionpay customers) |
| … because payments was down (14:41:05–14:43:12, 2 min 7 s) | ~150, **100 %** of checkouts in that time |
| duration of the impact | 22 min (first failed checkout 14:26:11 → rollback finished 14:48:06) |
| normal checkout traffic | 1.10 req/s = 66 checkouts/min ≈ 2.86 M checkouts per 30 days |
| **error budget used (SLO 99.5 % / 30 days)** | budget = 0.5 % × 2.86 M = **14 290 failed checkouts** (= 216 min of full outage). 255 / 14 290 = **1.8 % of the monthly budget** (≈ 3.9 min of full outage) |

The same bug had already been released once that day (13:24–14:11, Tasks 2–3: 322 more failed checkouts). Together
the two incidents used **577 failed checkouts ≈ 4.0 % of the 30-day budget** in one afternoon.

Customer-visible effect: unionpay customers could not pay at all for 22 minutes ("payment failed"). During the 2-minute
outage nobody could pay ("payments unreachable"). Search was not affected.

## Timeline (UTC)

| time | event | evidence |
|---|---|---|
| 14:10:53 | payments 1.0.0 running, error ratio 0 (after the earlier rollback) | `report/timeline.txt` |
| **14:25:53** | **deploy payments 1.1.0** (`PAYMENTS_VERSION=1.1.0 docker compose up -d payments`) | `report/timeline.txt`; `changes(process_start_time_seconds{job="payments"}[1h])` = 4 at 14:50 (deploy, stop/start, rollback + the 14:10 rollback) |
| 14:26:11 | **first error**: `POST /api/checkout 502`, card unionpay, `upstream_status 500` | `{service="shop"} \| json \| status=502` |
| 14:26:13 | payments 1.1.0 starts writing full `card_number` into its logs (1223 lines until the rollback) | `{service="payments"} \|~ "[0-9]{16}"` |
| 14:27:06 | `HighErrorRatio{job="payments"}` pending | `ALERTS`, `report/alerts_poll.log` |
| **14:32:30** | **first alert**: `/tickets HighErrorRatio payments: 4.615 % of requests return 5xx` | `docker compose logs -t webhook` |
| 14:34:20 | `/tickets HighErrorRatio shop: 3.556 %` | webhook |
| **14:34:52** | **first useful alert (page)**: `/pager CheckoutErrorBudgetFastBurn … 15.4x too fast` | webhook; `ALERTS{alertname="CheckoutErrorBudgetFastBurn"}` firing since 14:34:24 |
| **14:40:53** | **outage**: `docker compose stop payments` | `report/timeline.txt` |
| 14:41:05 | first `payments unreachable` (`upstream_error: Connection refused`), every checkout 502 | `{service="shop"} \| json \| upstream_error != ""` |
| 14:41:41 | `TargetDown{job="payments"}` firing. Checkout alerts are **inhibited** in Alertmanager | `ALERTS`, Alertmanager API (`inhibitedBy`) |
| 14:42:10 | `/pager TargetDown payments is down` | webhook |
| 14:42:53 | `docker compose start payments` (still 1.1.0) | `report/timeline.txt` |
| 14:43:12 | last `payments unreachable`. Unionpay errors continue | LogQL above |
| 14:47:10 | `/pager [RESOLVED] TargetDown` | webhook |
| **14:47:53** | **rollback to 1.0.0** (`docker compose up -d payments`) | `report/timeline.txt` |
| 14:48:06 | rollback finished, last failed checkout | LogQL / `rate(...)` back to 0 |
| 14:49:43 | `CheckoutErrorBudgetFastBurn` inactive (5m burn rate back to 0) | `report/alerts_poll.log` |
| 14:49:52 | `/pager [RESOLVED] CheckoutErrorBudgetFastBurn` | webhook |
| 14:52:30 / 14:54:20 | `/tickets [RESOLVED] HighErrorRatio` payments / shop | webhook |
| 15:13:02 → **15:14:42** | **resolved**: `CheckoutErrorBudgetSlowBurn` inactive, then `/tickets [RESOLVED]` (the 30m window had to forget the outage). All alerts are now inactive. | `ALERTS`, webhook |

Graphs of the failures by cause (Explore shows local time UTC+5: 19:26 = 14:26Z):

![502 by cause](report/screens/fc_06_failures_by_cause.png)

![payments unreachable in shop logs](report/screens/fc_05_logs_unreachable.png)

During the outage, Prometheus and Alertmanager (TargetDown active, all checkout alerts suppressed by the inhibition rule):

![alerts during the outage](report/screens/fc_01_prom_alerts_outage.png)

![inhibited alerts (Alertmanager API)](report/screens/fc_03_am_api_inhibited.png)

![Alertmanager groups during the outage](report/screens/fc_02_am_inhibited.png)

All notifications of the incident:

![webhook during the incident](report/screens/fc_07_webhook_incident.png)

The dashboard over the whole incident:

![dashboard during the incident](report/screens/fc_08_dashboard_incident.png)

## Detection

- **Which alert told us first?** `HighErrorRatio{job="payments"}` (ticket) at 14:32:30, **6.5 min** after the first error.
  It pointed at the right service (payments, 4.6 % 5xx). **The first page** was `CheckoutErrorBudgetFastBurn` at 14:34:52,
  **8.7 min** after the first error: "checkout burning its error budget 15.4× too fast" + runbook.
  It fired this quickly only because the 1h window still contained the errors of the earlier release that day. On a
  clean history the same 10 % error rate took ~44 min to page (Task 2).
- **For the outage:** `TargetDown` paged at 14:42:10, **69 s** after payments stopped. The inhibition rule kept the
  checkout alerts from paging a second time for the same cause.
- **Which ones were noise?**
  - With the **starter config** (Task 3) the same kind of incident produced ~40 `ErrorsDetected` pages per 15 min
    ("errors!!!", one per label combination, every minute). The real one was impossible to see among them.
  - In this run: `HighErrorRatio{job="shop"}` is a duplicate of the payments one (the shop only forwards the error).
    The `RESOLVED TargetDown` came at 14:47:10, 4 minutes after payments was back (`group_interval: 5m`), so it is not
    useful for knowing *when* recovery happened.
  - **Missing:** no alert says "a new version was deployed and errors started". The deploy itself was not an
    event in our monitoring. We found it by `changes(process_start_time_seconds)` and the `version` field in logs.
    Also no alert for the card numbers in the logs (found only by looking).

## Root cause

1. **payments 1.1.0 fails every unionpay payment.** The new unionpay client does not support the KZT currency:

   ```logql
   sum by (card) (count_over_time({service="payments"} | json | status >= 500 [25m]))   # only {card="unionpay"}: 120
   {service="payments"} | json | level="ERROR" | msg != "request"                       # "currency KZT not supported by the new unionpay client"
   sum by (version) (count_over_time({service="payments"} | json | status >= 500 [5m])) # only version="1.1.0"
   ```
   ```promql
   sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))
   # payments /api/pay 500  →  shop /api/checkout 502 (the shop is the messenger, payments is the cause)
   ```
   Errors start 18 s after the deploy and stop with the rollback. Card types visa/mastercard never fail. The error ratio
   (~10 %) equals the unionpay share of the traffic (1 of 10 cards).

2. **The release could reach 100 % of traffic with nothing to stop it.** There was no test with a unionpay/KZT payment,
   no canary (a small share of traffic on 1.1.0 first, checked with the burn rate), and no automatic rollback on the
   SLO alert. The bug was the same as in the earlier release that day, so it was released twice.

3. **Payments was a single instance with no redundancy.** Stopping one container made checkout 100 % unavailable
   (`upstream_error: Connection refused`). The shop does not retry, does not queue payments and has no fallback.

4. **Contributing: 1.1.0 logs full card numbers** (`card_number` field, 1223 lines in Loki, kept 168 h by `retention_period`).
   That is a security incident on its own, not caused by but shipped with the same release:
   ```logql
   sum by (version) (count_over_time({service="payments"} |~ `[0-9]{16}` | json [25m]))   # {version="1.1.0"}: 1223
   ```

## What went well

- The SLO burn-rate page came with a number (15.4×), the severity and a runbook. The runbook's step 3 ("was there a change?")
  leads straight to the release.
- `request_id` propagation let us join a customer's failed checkout (shop 502) with the payments error message in one LogQL query.
- Logs have a `version` field, so "which version fails" is one query.
- Routing worked: real problems → `/pager`, owners → `/tickets`. **Inhibition** suppressed 4 checkout alerts while
  `TargetDown` explained them, so there was one page for the outage, not five.
- Rollback is one command and took 13 s.

## What went badly

- The **same broken release was deployed twice** on the same day. Nothing in the pipeline remembered that 1.1.0 was bad.
- Detection relied on error *ratios*, and they need minutes. 6.5 min until the first ticket, 8.7 min until the first page.
  The rollback came 22 min after the deploy.
- A deploy is not visible in Prometheus/Grafana (no annotation, no `version` label in metrics). The link "errors started at
  the deploy" had to be reconstructed by hand from `process_start_time_seconds` and logs.
- One stopped container = checkout fully down. `docker compose stop` also needed ~12 s (14:40:53 → first
  connection refused at 14:41:05): the Flask process does not handle SIGTERM, so Docker waits 10 s and kills it
  instead of letting it drain requests.
- The resolved notification for `TargetDown` came 4 min late (`group_interval: 5m`).
- Full card numbers went into the log pipeline (Loki, 7-day retention) and nobody was alerted.

## Action items

| # | action | type | owner | priority |
|---|---|---|---|---|
| 1 | Add a contract/integration test for payments: one payment per card type **and currency (KZT)** must succeed before a release can be built. | prevent | Zangar | P1 |
| 2 | Canary releases for payments (week 12): 1.1.0 gets 10 % of traffic for 15 min. Promote only if the checkout 5m burn rate of the canary stays < 1, else **automatic rollback**. | prevent / mitigate | Zangar | P1 |
| 3 | Redact secrets in payments logs: log only the last 4 digits of `card_number`. Add a LogQL alert rule (Loki ruler) for `\|~ "[0-9]{16}"` in any service. Delete the affected log streams from Loki. | prevent / detect | Zangar | P1 |
| 4 | Expose the version in metrics (`build_info{version}` gauge) and add Grafana deploy annotations. Add an alert "5xx ratio of a new version > 2 % within 10 min after a deploy" that pages faster than the 1h burn window. | detect | Zangar | P2 |
| 5 | Run at least 2 payments replicas behind a service/load balancer, add a readiness check, and let the shop retry idempotent payment calls once (with the same `X-Request-ID` as idempotency key). | mitigate | Zangar | P2 |
| 6 | Handle SIGTERM in the app (graceful shutdown) so a stop/redeploy drains requests instead of dropping them. | mitigate | Zangar | P3 |
| 7 | Alertmanager: shorter `group_interval` for the pager route (1m) so recoveries are reported on time. Drop `HighErrorRatio` for `shop` when the upstream (payments) alert fires (inhibit by dependency). | detect | Zangar | P3 |
| 8 | Mark payments 1.1.0 as "bad" in the release registry so it cannot be deployed again until #1 passes. | prevent | Zangar | P1 |
