# Lab work 14 — Observability: incidents, alerts, SLOs and logs

**Student:** Zangar · **Variant:** A (Tasks 1–5) + Final Challenge · **Date:** 2026-11-27 (all times UTC)

The stack is the ShopLab starter from the assignment (shop, payments, traffic, Prometheus, Alertmanager,
webhook, Loki, Alloy, Grafana). Following the rule of the lab, `app.py` was treated as a black box:
every finding below was located with a metric first, explained with logs second, and only then
confirmed in the code. Every claim comes with the query that shows it.

## Setup

```bash
mkdir -p dashboards runbooks
docker compose up -d --build
docker compose ps
```

All 9 services are up:

![docker compose ps](report/screens/00_compose_ps.png)

Release log used in the whole lab (see `report/timeline.txt`):

| time (UTC) | event | payments | alert config |
|---|---|---|---|
| 13:09:03 | stack started | 1.0.0 | starter |
| 13:23:57 | **deploy** 1.1.0 | 1.1.0 | starter |
| 13:39:16 | new `rules.yml` + `alertmanager.yml` applied and reloaded | 1.1.0 | final |
| 14:10:53 | **rollback** | 1.0.0 | final |
| 14:25:53 | **deploy** 1.1.0 (Final Challenge starts) | 1.1.0 | final |
| 14:40:53 | `docker compose stop payments` | down | final |
| 14:42:53 | `docker compose start payments` | 1.1.0 | final |
| 14:47:53 | **rollback** | 1.0.0 | final |

How the tasks share these phases: Task 1 ran on 1.0.0, Task 4 during the first 1.1.0 period. Task 2 used 13:24–14:11.
Task 3 compares 13:09–13:39 (starter) with 14:10–14:40 (final). The Final Challenge is 14:25–14:48.

*Environment note:* the laptop has 1 CPU and 1.9 GB RAM for 9 containers. Around 14:29–14:31 Prometheus missed
~2.5 minutes of scrapes (`count_over_time(up[1m])` drops from 12 to 4). No container restarted. The graphs show a small
gap there. Counters are cumulative, so `increase()`/`rate()` over the gap stay correct.

---

## Task 1 — "Search is slow"

### 1.1 Average and p50 hide the problem, p95 does not

Queries (Prometheus, payments 1.0.0, 13:14Z, window 5m):

```promql
# average latency per route
sum by (route) (rate(http_request_duration_seconds_sum{job="shop"}[5m]))
  / sum by (route) (rate(http_request_duration_seconds_count{job="shop"}[5m]))

# p50 per route
histogram_quantile(0.50, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="shop"}[5m])))

# p95 per route
histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="shop"}[5m])))
```

| route | average | p50 | p95 | p99 |
|---|---|---|---|---|
| `/api/search` | 0.144 s | **0.044 s** | **1.46 s** | 2.29 s |
| `/api/checkout` | 0.080 s | 0.076 s | 0.206 s | 0.24 s |

![avg, p50, p95 per route](report/screens/t1_01_avg_p50_p95.png)

Over time (Grafana Explore): the search p95 stays at 1.3–1.8 s, while the average and the p50
of search lie flat near the bottom of the graph, below 0.25 s:

![p95 vs p50 vs average over time](report/screens/t1_02_graph_p95_vs_avg.png)

**Which route is slow:** `/api/search`. **How slow:** p95 ≈ 1.4–1.5 s (p99 ≈ 2.3 s), while the p50 is 44 ms.
Checkout is fine (p95 ≈ 0.2 s).

### 1.2 Share of searches slower than 0.5 s

```promql
1 - sum(rate(http_request_duration_seconds_bucket{job="shop",route="/api/search",le="0.5"}[5m]))
  / sum(rate(http_request_duration_seconds_count{job="shop",route="/api/search"}[5m]))
```

Result: **7.5–8.9 %** of all searches take longer than 0.5 s (value moves with the random traffic).

![share of slow searches](report/screens/t1_03_slow_share.png)

### 1.3 What the slow searches have in common (LogQL)

```logql
{service="shop"} | json | path="/api/search" and duration_ms > 500
  | line_format "{{.duration_ms}}ms   q={{.query}}"
```

![slow searches with their query text](report/screens/t1_04_logql_slow_searches.png)

Sample of the result:

```
1430.9ms  q=pen lamp chair chair bag tea
1405.8ms  q=bag laptop chair tea book phone
1292.6ms  q=laptop kazakh shoes tea lamp kazakh
 987.4ms  q=lamp tea lamp phone phone shoes
```

**Pattern:** every slow search is a **long query: 6 words, more than 20 characters**. Short queries
(1–2 words) never appear in this list.

### 1.4 Bonus — proving the pattern with one LogQL metric query

```logql
avg by (long) (
  avg_over_time({service="shop"} | json | path="/api/search"
    | label_format long=`{{ if gt (len .query) 20 }}yes{{ else }}no{{ end }}`
    | unwrap duration_ms [5m]))
```

![average duration split by long/short query](report/screens/t1_05_logql_bonus.png)

Results over 10 minutes:

| query longer than 20 chars | searches | slower than 500 ms | average duration |
|---|---|---|---|
| no | 470 | **0** | **42.9 ms** |
| yes | 45 | **45 (100 %)** | **1191 ms** |

(The counts come from the same pipeline with `count_over_time(... [10m])` and with/without `and duration_ms > 500`.)

Only then I opened the code. The cause is in `app.py`, `search()`: `if len(q) > 20: time.sleep(random.uniform(0.9, 1.4))`.
The traffic generator sends a 6-word query in 8 % of searches. That matches the 7.5–8.9 % from 1.2.

### Explain

**Why does the average look fine while some users wait more than a second?**
About 8 % of searches take ~1.2 s and 92 % take ~0.04 s. The average is
0.92 × 0.04 + 0.08 × 1.2 ≈ 0.14 s, which looks harmless. The median (p50) only describes the
typical request, so it is 44 ms and does not move at all. A latency distribution with a long tail is
bimodal: "fast for most, very slow for a few". Averages and medians describe the big fast group and
hide the tail. The p95/p99 show the tail, and the tail is what the complaining users feel. A user who
searches 10 times has a ~57 % chance to hit at least one slow search. So "sometimes hangs" is
exactly what they see.

**Why do you need both metrics and logs to answer "why"?**
Metrics are cheap aggregates with few labels (`route`, `status`). They answer **where** (`/api/search`),
**when** and **how much** (p95 1.4 s, 8 % of requests). But they cannot carry the query text: one label
value per query would explode the number of series (high cardinality). Logs keep every single
event with all its details (`query`, `duration_ms`, `request_id`). So they answer **what is different about
the slow requests** (long queries). Metrics tell you which logs to read. Logs explain what the metric
shows. With LogQL metric queries you can turn the log finding back into a number that proves it.

---

## Task 2 — An SLO for checkout, and a burn-rate alert

**SLO:** 99.5 % of checkouts succeed (non-5xx), over 30 days.

### 2.1 Error budget in minutes

```
30 days        = 30 × 24 × 60 = 43 200 minutes
error budget   = 100 % − 99.5 % = 0.5 % = 0.005
budget in time = 43 200 × 0.005 = 216 minutes  (= 3 h 36 min of a full checkout outage per 30 days)
```

Burn rate = error ratio / 0.005. Burn rate 1 spends the budget exactly in 30 days.
Burn rate 14.4 spends 2 % of it in 1 h and all of it in about 2 days. Burn rate 6 spends 5 % in 6 h and all of it in 5 days.

### 2.2 Recording rules (`monitoring/rules.yml`, group `slo-checkout-recording`)

```yaml
- record: slo:checkout_errors:ratio_rate5m
  expr: |
    (sum(rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[5m])) or vector(0))
      / sum(rate(http_requests_total{job="shop",route="/api/checkout"}[5m]))
# the same for [30m] -> slo:checkout_errors:ratio_rate30m
#              [1h]  -> slo:checkout_errors:ratio_rate1h
#              [6h]  -> slo:checkout_errors:ratio_rate6h
```

### 2.3 Two burn-rate alerts with two windows each

```yaml
- alert: CheckoutErrorBudgetFastBurn
  expr: |
    slo:checkout_errors:ratio_rate1h / 0.005 > 14.4
    and
    slo:checkout_errors:ratio_rate5m / 0.005 > 14.4
  for: 2m
  labels: { severity: page, service: shop, slo: checkout-availability }
  annotations:
    summary: "Checkout is burning its error budget {{ $value | printf \"%.1f\" }}x too fast (1h window, page threshold 14.4x)"
    runbook_url: ".../runbooks/checkout-slo.md"

- alert: CheckoutErrorBudgetSlowBurn
  expr: |
    slo:checkout_errors:ratio_rate6h / 0.005 > 6
    and
    slo:checkout_errors:ratio_rate30m / 0.005 > 6
  for: 2m
  labels: { severity: ticket, service: shop, slo: checkout-availability }
  annotations:
    summary: "Checkout is burning its error budget {{ $value | printf \"%.1f\" }}x too fast (6h window, ticket threshold 6x)"
    runbook_url: ".../runbooks/checkout-slo.md"
```

Runbook: [`runbooks/checkout-slo.md`](runbooks/checkout-slo.md): confirm → which service → was there a change →
what do failures have in common → roll back → postmortem.

Checked and loaded:

```bash
docker run --rm -v "$PWD/monitoring:/m" --entrypoint promtool prom/prometheus:v3.16.0 check rules /m/rules.yml
curl -X POST localhost:9090/-/reload
```

![promtool check](report/screens/t2_01_promtool_check.png)

![rules loaded in Prometheus](report/screens/t2_02_prom_rules.png)

### 2.4 Deploy payments 1.1.0 and watch the alerts

Timeline of this run (UTC):

| time | event | evidence |
|---|---|---|
| 13:23:57 | `PAYMENTS_VERSION=1.1.0 docker compose up -d payments` | `report/timeline.txt` |
| 13:24:25 | first failed checkout (502, unionpay) | LogQL `{service="shop"} \| json \| status=502` |
| 13:27:30 | 5m burn rate > 14.4 (raw query) | `… [5m]) / 0.005 > 14.4` (query_range) |
| 13:30:00 | 30m burn rate > 6 (raw query) | `… [30m]) / 0.005 > 6` (query_range) |
| 13:39:16 | the new rules were loaded (Task 3 phase 1 ran on the starter config until then) | `curl -X POST localhost:9090/-/reload` |
| 13:39:27 → **13:41:33** | `CheckoutErrorBudgetSlowBurn` pending → **firing**, burn rate **10.3×** | `ALERTS_FOR_STATE`, webhook `/tickets` at 13:41:57 |
| 14:05:30 | 1h burn rate reaches 14.4 | `slo:checkout_errors:ratio_rate1h / 0.005` |
| 14:06:27 → **14:08:27** | `CheckoutErrorBudgetFastBurn` pending → **firing**, burn rate **14.6×** | `ALERTS_FOR_STATE`, webhook **`/pager`** at **14:08:59** |
| 14:10:53 | rollback to 1.0.0 | `report/timeline.txt` |

The real error ratio of checkout during 13:24–14:09 was **9.57 %**, which is a **burn rate of 19.1×**:

```promql
sum(rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[45m]))
  / sum(rate(http_requests_total{job="shop",route="/api/checkout"}[45m]))      # at 14:09 → 0.0957
```

Both alerts firing in Prometheus (and `HighErrorRatio` from Task 3):

![alerts firing in Prometheus](report/screens/t2_03_prom_alerts_firing.png)

```promql
ALERTS{alertname=~"Checkout.*"}
```

![ALERTS query](report/screens/t2_04_alerts_query.png)

Burn rate over time from the recording rules (dashed lines: 6 = ticket, 14.4 = page). The recording rules exist
only since 13:39, so the next picture shows the same burn rate computed from the raw counters since the deploy
(Explore shows the browser's local time, UTC+5: 18:25 = 13:25Z).

![burn rate (recording rules)](report/screens/t2_05_burn_rate_graph.png)

![burn rate from raw counters since the deploy](report/screens/t2_05b_burn_rate_raw.png)

The notifications the receiver got (the slow burn went to `/tickets`, the fast burn paged `/pager`):

![webhook notifications](report/screens/t2_07_webhook_pager.png)

**Answer:** first the **slow-burn** alert fired (ticket, 13:41:33, burn rate 10.3×, as soon as the rules existed).
The **fast-burn** alert paged at **14:08:27**, about **44 minutes after the deploy**, with the 1h burn rate at 14.6×.
At that moment the 5m burn rate was ~17–20×.

### Explain

**Why alert on the burn rate instead of "error ratio > 0.5 %"?**
"Error ratio > 0.5 %" fires on any short spike above the SLO. A 2-minute blip at 1 % costs only ~0.003 % of the
monthly budget and does not need anybody at 3 a.m. On the other hand it says nothing about *how urgent*
a long problem is. The burn rate tells how fast the budget is being spent compared with "exactly on budget".
14.4× means 2 % of the month's budget per hour: the budget is gone in ~2 days, so a human must act now (page).
6× means the budget is gone in 5 days, so a ticket for working hours is enough. The alert severity becomes
proportional to the impact on the SLO. That is what the business actually agreed on.

**Why two windows per alert?**
The long window (1h / 6h) gives **significance**: the problem is big enough to spend a real part of the budget,
and a short spike cannot trigger it. But a long window alone is slow to **reset**. After a rollback the 1h ratio
stays high for up to an hour, and the alert would keep firing for a fixed problem. The short window (5m / 30m)
must also be above the threshold. It confirms that the problem is **still happening right now**. When the
problem stops, the short window drops within minutes and the alert resolves. Long window = precision, short window =
fast recovery. Together they give few false pages and quick resolves.

**Why did the fast-burn alert fire ~44 minutes after the deploy, although the error ratio jumped at once?**
The 5m burn rate was over 14.4 already at 13:27:30, 3.5 minutes after the deploy. But the alert also needs the
**1h** window above 14.4. The 1h window always contained the 15 minutes of clean 1.0.0 traffic from 13:09–13:24
(the stack started at 13:09), and these good requests dilute the ratio. The real error ratio was 9.6 % (19×),
so the 1h average could reach 14.4 only when ≥ 75 % of the window was "bad", i.e. 45+ minutes after the deploy.
That happened at 14:05:30. Then `for: 2m` → firing at 14:08:27, plus `group_wait: 30s` → page at 14:08:59. A bigger outage
(e.g. 100 % errors, burn 200×) would fill the 1h window above 14.4 in ~5 minutes. So the delay is proportional to the
severity: a 10 % error rate is serious, but it is not "page in 2 minutes" serious. The slow-burn ticket
(6× over 6h and 30m) had already caught it.

---

## Task 3 — The noisy alert

### 3.1 Before: the starter config, 15 min on 1.0.0 + 15 min on 1.1.0

Window **13:09:03 – 13:39:03Z** (1.0.0 until 13:23:57, then 1.1.0), starter `rules.yml` + starter `alertmanager.yml`
(kept in `monitoring/starter/`).

```bash
docker compose logs --since 2026-11-27T13:09:03Z --until 2026-11-27T13:39:03Z webhook | grep -c FIRING
```

![count before](report/screens/t3_04_count_before.png)

What the on-call phone received (every line is `severity: page`, `:: errors!!!`):

![webhook with the starter config](report/screens/t3_03_webhook_starter_tail.png)

Every label combination (`instance, job, method, route, status`) is its own alert and its own notification group
(`group_by: ["..."]`), with `repeat_interval: 1m`:

![Alertmanager with the starter config](report/screens/t3_02_am_starter.png)

In Prometheus the starter rule `ErrorsDetected` fires as 2 separate alerts at the same time (one per label set):

![Prometheus alerts with the starter rules](report/screens/t3_01_prom_alerts_starter.png)

**Which of them needed a human?**
- **1.0.0 half (6 FIRING + 4 RESOLVED):** **none.** They are all `ErrorsDetected` on `/api/search` status 500: the known
  background ~0.5 % of random search errors (`rate(...) > 0` turns true for one failed search, then false again =
  flapping FIRING/RESOLVED). The shop was healthy.
- **1.1.0 half (37 FIRING):** **one** problem needed a human: "checkout is failing for unionpay since the
  1.1.0 deploy". It came as 15 × `/api/checkout 502` + 14 × `/api/pay 500` notifications (the same incident seen
  from two services, repeated every minute) plus 8 more meaningless `/api/search 500` ones. None of them said how bad it was
  ("errors!!!", no number, no runbook). So **≈ 1 useful signal hidden in 51 notifications**.

### 3.2 A good alert instead of `ErrorsDetected`

```yaml
- alert: HighErrorRatio
  expr: |
    (
      sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
        / sum by (job) (rate(http_requests_total[5m]))
    ) > 0.02                                        # a ratio, not "> 0"
    and
    sum by (job) (rate(http_requests_total[5m])) > 0.2   # minimum traffic: no alert on 1 request of 2
  for: 5m                                           # must last, no flapping on single errors
  labels: { severity: ticket }                      # per service (by job); pages come from the SLO alert
  annotations:
    summary: "{{ $labels.job }}: {{ $value | humanizePercentage }} of requests return 5xx (last 5m, threshold 2 %)"
    runbook_url: ".../runbooks/high-error-ratio.md"
```

Why 2 %: the normal background of the shop is ~0.35 % (0.5 % of searches, searches are 70 % of traffic), payments has 0 %.
2 % is ~6× the noise floor. Both services cross it clearly during the 1.1.0 incident (shop ≈ 3–4 %, payments ≈ 10–12 %).
For checkout the paging decision comes from the SLO burn-rate alerts of Task 2. `TargetDown` got a better summary
and a `runbook_url` too. Runbooks: `runbooks/high-error-ratio.md`, `runbooks/target-down.md`, `runbooks/checkout-slo.md`.

### 3.3 A sensible `alertmanager.yml`

```yaml
route:
  receiver: tickets                 # default: not urgent
  group_by: [alertname, job]        # one notification per problem, not per label combination
  group_wait: 30s                   # collect related alerts, send them together
  group_interval: 5m                # new alerts in an existing group: at most every 5 minutes
  repeat_interval: 4h               # still firing? remind, but not every minute
  routes:
    - matchers: [severity="page"]
      receiver: pager
      repeat_interval: 1h

inhibit_rules:
  - source_matchers: [alertname="TargetDown", job="payments"]
    target_matchers: [alertname=~"CheckoutErrorBudget.*|HighErrorRatio"]

receivers:
  - name: pager
    webhook_configs: [{ url: http://webhook:8080/pager, send_resolved: true }]
  - name: tickets
    webhook_configs: [{ url: http://webhook:8080/tickets, send_resolved: true }]
```

```bash
docker run --rm -v "$PWD/monitoring:/m" --entrypoint amtool prom/alertmanager:v0.35.0 check-config /m/alertmanager.yml
curl -X POST localhost:9093/-/reload
```

### 3.4 After: the same 30 minutes with the new config

Window **14:10:53 – 14:40:53Z**: 1.0.0 for 15 minutes (rollback at 14:10:53), then 1.1.0 for 15 minutes (deploy at 14:25:53).

```bash
docker compose logs -t --since 2026-11-27T14:10:53Z --until 2026-11-27T14:40:53Z webhook
```

![count after](report/screens/t3_05_count_after.png)

| | **before** (starter) | **after** (new rules + routing) |
|---|---|---|
| window | 13:09–13:39Z | 14:10–14:40Z |
| notifications total | **51** | **6** |
| FIRING | 43 | 3 |
| RESOLVED | 8 | 3 |
| … during the 15 min on 1.0.0 (healthy) | 10 (6 FIRING + 4 RESOLVED), all `/api/search 500` noise | 3 RESOLVED (the *previous* incident ending after the rollback), 0 FIRING |
| … during the 15 min on 1.1.0 (incident) | 37 FIRING (15 checkout + 14 pay + 8 search noise) | 3 FIRING: 2 tickets + **1 page** |
| sent as `severity: page` | 51 (everything) | 2 (1 FIRING + 1 RESOLVED of the fast burn) |
| repeats of the same alert | every minute | none (`repeat_interval` 4h / 1h for pages) |
| contains the number / runbook | no ("errors!!!") | yes ("payments: 4.615 % of requests return 5xx", `runbook_url`) |
| notifications that needed a human | ~1 problem hidden in 51 messages | 1 page = 1 problem; the tickets are for the owners |

The 3 FIRING notifications after the change:

```
14:32:30 /tickets [FIRING] HighErrorRatio {job: payments} :: payments: 4.615% of requests return 5xx (last 5m, threshold 2 %)
14:34:20 /tickets [FIRING] HighErrorRatio {job: shop}     :: shop: 3.556% of requests return 5xx (last 5m, threshold 2 %)
14:34:52 /pager   [FIRING] CheckoutErrorBudgetFastBurn    :: Checkout is burning its error budget 15.4x too fast (1h window, page threshold 14.4x)
```

The healthy 1.0.0 period produced **no** FIRING notification at all. The single search 500s no longer reach anybody.
The incident produced exactly one page, with a number and a runbook. This time it paged 9 minutes after the deploy,
because the 1h window still contained the errors of the first incident.



### Explain

**What is alert fatigue and why is it dangerous?**
Alert fatigue is when people receive so many alerts, most of them not actionable, that they stop reacting. They mute
the channel, swipe notifications away, or acknowledge without looking. It is dangerous because the important alert
looks exactly like the 50 unimportant ones before it. In this lab the real incident (unionpay checkouts failing after a
deploy) arrived as notification no. 11, right after ten notifications about harmless search errors, and it looked exactly the same ("errors!!!").
A muted channel means the real outage is found by customers, not by monitoring. Detection time grows from minutes to hours.
It also burns out the on-call people.

**What makes an alert actionable?**
- It describes a **symptom users feel** (failed checkouts, error-budget burn), not a single event.
- It fires only when there is **something to do now**: a threshold on a ratio/burn rate, a minimum of traffic, and `for:`
  so that short blips resolve by themselves.
- It goes to the **right place with the right urgency** (page vs ticket) and is **grouped** into one notification per problem.
- The text says **what, where, how bad**: service, number ("payments: 12.17 % of requests return 5xx"),
  and a **runbook_url** with the first steps.
- If nobody would do anything when it fires, it is not an alert. It is a dashboard panel or a log query.

**Why does a single 500 on /api/search not deserve a page?**
Because it is within the normal error rate of the service and costs almost nothing. The shop always returns ~0.5 % search
errors, and the user simply retries. Even the SLO tolerates 0.5 % failures. A page wakes a human at night. That is only
justified when users are hurt *significantly and for a sustained time* and waiting until the morning would make it worse
(e.g. burning 2 % of the monthly budget per hour). One 500 is a data point for a dashboard and for the error ratio,
not an incident. Paging on it trains people to ignore pages.

---

## Task 4 — Follow one checkout across two services

Payments 1.1.0 was deployed at 13:23:57Z, so failed checkouts exist.

### 4.1 Find a failing checkout in the shop logs

```logql
{service="shop"} | json | status=502
```

![failing checkouts in shop logs](report/screens/t4_01_shop_502.png)

Taken request: **`X-Request-ID: d486a0d5a82349f9`** (13:24:25Z, card `unionpay`, `upstream_status: 500`).

### 4.2 All lines of this request from both services with one query

```logql
{service=~"shop|payments"} |= "d486a0d5a82349f9"
```

(In the screenshot the same query is followed by `| json | line_format "..."` to fit one line per log.)

![one request in shop and payments](report/screens/t4_02_trace_d486a0d5a82349f9.png)

Raw lines returned:

![raw lines of the request](report/screens/t4_02b_trace_raw.png)

The story is told by 3 lines, all within 2 ms:
1. **payments** `/api/pay` → `status 500`, `card: unionpay`, version **1.1.0**
2. **payments** `ERROR "currency KZT not supported by the new unionpay client"`
3. **shop** `/api/checkout` → `status 502`, `upstream_status: 500`

### 4.3 My own request with a chosen ID

```bash
curl -si -X POST localhost:8000/api/checkout -H 'X-Request-ID: lab-zangar-1' \
  -H 'Content-Type: application/json' \
  -d '{"card":"unionpay","amount":1000,"card_number":"4000000000000000"}'
curl -si -X POST localhost:8000/api/checkout -H 'X-Request-ID: lab-zangar-2' \
  -H 'Content-Type: application/json' \
  -d '{"card":"visa","amount":2500,"card_number":"4000000000000002"}'
```

![curl with my own request id](report/screens/t4_03_curl.png)

The unionpay request fails with 502, the visa request succeeds. In both cases the shop sends the ID back in the
`X-Request-ID` response header. Found in Loki:

```logql
{service=~"shop|payments"} |= "lab-zangar-1"
```

![my request in both services](report/screens/t4_04_trace_lab-zangar-1.png)

### 4.4 Where the ID is passed on in `app.py`

![app.py: request id](report/screens/t4_05_code.png)

- **line 39** (`before_request`): take the incoming `X-Request-ID` header, or generate a new one.
- **line 51**: return it to the client in the response header.
- **line 54**: write it into every log line as `request_id`.
- **line 88** (`checkout`): **pass it on** to payments in the `X-Request-ID` header of the `/api/pay` call.

**If line 88 were missing**, payments would not receive the header. Its own `before_request` would then
generate a *new random* ID. Every checkout would have two unrelated IDs. The shop's 502 line and the
payments' 500 line + error message could no longer be joined. The query in 4.2 would return only the shop
line, and we would have to guess by timestamps which payment failure belongs to which customer.
Under real load, with many requests per second, that is impossible.

### 4.5 Why `service` is a Loki label but `request_id` is not

Loki indexes **only labels**. Each unique combination of label values is a separate **stream** with its
own index entries and chunks. `service` has a handful of values (shop, payments, …). That makes a few streams,
a small index, and it is the natural first filter (`{service="shop"}`). `request_id` is unique for every
request. As a label it would create one tiny stream per request: millions of streams, a huge index,
thousands of tiny chunks. This is the "high cardinality" problem, and Loki slows down or rejects
the writes. So `request_id` stays in the log line. We find it with a line filter (`|= "..."`) or
`| json | request_id="..."`, which scans only the chunks of the already selected streams.

### Explain

**How does a request_id turn logs from two services into one story?** Each service only sees its own half:
the shop knows "the customer got 502", payments knows "unionpay failed with KZT". The `request_id` is a
shared key generated once at the edge and propagated with every downstream call. With one query
on that key we get the lines of both services in time order: the request entered shop, payments
failed with a specific error, shop translated it into 502. It is a "join" across services, and it lets support
go from a customer screenshot straight to the root cause.

**What would a trace add?** A distributed trace (OpenTelemetry → Tempo/Jaeger) records **spans**: start time and
duration of every step (shop handler, HTTP call to payments, payments handler, even DB calls), in a parent/child
tree. Logs with a request_id give us *what happened*. A trace adds *where the time went* (e.g. 60 ms of the
83 ms were spent inside payments) and the causal structure of calls. That includes retries and parallel calls. Exemplars
can link a slow bucket in a Prometheus histogram directly to a trace of one such slow request.

---

## Task 5 — The dashboard, as code

File: [`dashboards/shoplab.json`](dashboards/shoplab.json). Grafana loads it through the provisioning provider
`monitoring/grafana/dashboards/provider.yml` (folder **lab14**, uid `shoplab-red`).

| Row | Panel | Query | Unit |
|---|---|---|---|
| Service health (RED) — on-call | Rate by service / route | `sum by (job, route) (rate(http_requests_total{route!="/healthz"}[1m]))` | req/s |
| | 5xx ratio by service (threshold line at 2 % = `HighErrorRatio`) | `sum by (job) (rate(http_requests_total{route!="/healthz",status=~"5.."}[1m])) / sum by (job) (rate(http_requests_total{route!="/healthz"}[1m]))` | percentunit |
| | p95 latency by route (threshold line at 0.5 s) | `histogram_quantile(0.95, sum by (job, route, le) (rate(http_request_duration_seconds_bucket{route!="/healthz"}[5m])))` | s |
| SLO and evidence — service owner / incident review | Checkout error budget: burn rate (threshold lines at **6** and **14.4**) | `slo:checkout_errors:ratio_rate5m / 0.005`, `…ratio_rate1h / 0.005`, `…ratio_rate6h / 0.005` | none (×) |
| | Errors in logs (Loki): shop + payments | `{service=~"shop\|payments"} \| json \| level="ERROR" \| line_format "…"` | logs |

All time series panels have `min: 0` (y-axis from 0). The dashboard time zone is UTC.
`/healthz` is excluded so that my own health checks do not show up as traffic.

The dashboard during the lab run (13:05–14:14Z: 1.1.0 deployed at 13:24, rolled back at 14:11):

![ShopLab — RED](report/screens/t5_01_dashboard.png)

What it shows at a glance: the shop 5xx ratio jumps from ~0.4 % to ~3–4 % and payments to ~10–20 % right after
13:24 (row 1). The search p95 is constantly ~1.5 s, above the 0.5 s line (Task 1). The checkout burn rate crosses
6 and then 14.4 (row 2), and the logs panel shows *why*: `/api/checkout status=502` from shop and
`currency KZT not supported…` from payments 1.1.0.

#### Loads by itself after `docker compose down && docker compose up -d`

At 15:16Z (after the Final Challenge) the whole stack was removed and recreated. Grafana starts with an empty database
(new folder id). The provider reads `dashboards/shoplab.json` from the mounted directory, and the dashboard is there again
with the same uid, title, folder and tags. Nobody imported anything.

```bash
docker compose down && docker compose up -d
curl -s 'localhost:3000/api/search?query=ShopLab'
```

![down and up](report/screens/t5_02_down_up.png)

![dashboard list after the reload](report/screens/t5_03_dashboard_list.png)

The dashboard 5 minutes after the reload. The panels show only the new data: without volumes, `down` also deleted
the Prometheus and Loki data. The dashboard *definition* survives because it lives in git, not in Grafana.

![dashboard after the reload](report/screens/t5_04_dashboard_after_reload.png)

**A bug found by this test.** Right after the reload the burn-rate panel showed *"No data"* instead of 0. With
payments 1.0.0 no checkout has failed yet, so the series `http_requests_total{route="/api/checkout",status=~"5.."}`
does not exist, and the division returns an empty result. That means the SLO alerts would be **blind** after every fresh
start until the first error. Fix in `rules.yml`: `(sum(rate(…5xx…)) or vector(0)) / sum(rate(…all…))`, see 2.2.
After `curl -X POST localhost:9090/-/reload` the recording rules return 0 and the panel draws the line at 0:

![burn rate panel after the fix](report/screens/t5_05_burn_rate_fixed.png)

### Explain

**Why keep dashboards in git instead of only in Grafana?**
- **Reproducible:** the stack can be destroyed and rebuilt (new laptop, new cluster, disaster recovery) and the
  dashboard comes back by itself through provisioning. Nobody has to click it together again.
- **Reviewed and versioned:** a change to a panel or query is a diff in a pull request. Someone can review it, we can
  see who changed what and why, and we can roll back a broken change like code.
- **Consistent with the alerts:** the burn-rate panel uses the same recording rules (`slo:checkout_errors:*`)
  and the same thresholds (6, 14.4) as `rules.yml`. They live in the same repository and change together.
- **No snowflakes:** a dashboard edited only in the UI exists in one Grafana database. It drifts, can be lost, and cannot
  be copied to staging/production reliably.

**Who is each row for?**
- **Row 1 "Service health (RED)" — the on-call engineer during an incident.** Rate, Errors, Duration per
  service and route answer the first questions within seconds: is traffic normal, which service returns errors, which
  route is slow? It is about *right now*.
- **Row 2 "SLO and evidence" — the service owner / product side and the incident review.** The burn rate shows how much of
  the 30-day error budget is being spent, in the language of the SLO the business agreed on (are we allowed to
  ship more risky releases?). The error logs next to it give the evidence for the postmortem and the link from "how bad"
  to "what exactly".

---

## Final Challenge

Reproduced in order: deploy payments 1.1.0 (14:25:53) → wait 15 min → `docker compose stop payments` (14:40:53) →
2 min → `docker compose start payments` (14:42:53) → 5 min → rollback to 1.0.0 (14:47:53).
The full analysis is in **[POSTMORTEM.md](POSTMORTEM.md)**: 255 failed checkouts in 22 minutes,
1.8 % of the 30-day error budget. Timeline with evidence, detection, root cause and action items are there too.

---

## Cleanup

```bash
git status          # no .env, no secrets
docker compose down
docker image rm shoplab-app:1
```
