# Week 16 — Readiness Check and Controlled Failure/Recovery Exercise

**Project 20: Community Service Hours Tracker**

## What changed

`GET /api/health` previously returned a static `{"status":"ok"}` with no actual
check behind it — it could report "healthy" even while the database was
completely unreachable. This conflates two different questions that a real
deployment needs answered separately:

- **Liveness** — is the PHP process itself alive and able to respond at all?
- **Readiness** — can this instance actually serve a real request right now?

### New endpoint: `GET /api/health/ready`

Added `ApiController::healthReady()`, which runs a real query (`DB::select('select 1')`)
against the database inside a try/catch:

- DB reachable → `200 OK`, `{"status":"ok","time":"..."}`
- DB unreachable → `503 Service Unavailable`, `{"status":"error","reason":"database_unreachable","time":"..."}`

`GET /api/health` is unchanged (liveness only, no dependencies checked).

Both routes are public (no `auth:sanctum`), matching the existing `/api/health`
pattern — this is intentional: a load balancer, uptime monitor, or deployment
script needs to call these without first obtaining a token, and the response
leaks nothing sensitive (only `ok`/`error`).

## Controlled failure/recovery exercise

Performed live against the running dev server (`php artisan serve --port=3000`,
HTTPS via Caddy on 8443) on 2026-12-01.

| Step | Action | `GET /api/health` | `GET /api/health/ready` |
| --- | --- | --- | --- |
| 1 | MySQL running (normal) | `200` `{"status":"ok",...}` | `200` `{"status":"ok",...}` |
| 2 | MySQL stopped (XAMPP Control Panel → Stop) | `200` `{"status":"ok",...}` (process still alive) | `503` `{"status":"error","reason":"database_unreachable"}` |
| 3 | MySQL restarted (XAMPP Control Panel → Start) | `200` `{"status":"ok",...}` | `200` `{"status":"ok",...}` (recovered automatically, no app restart needed) |

**Interpretation:** The exercise proves three things with real evidence, not
just code review:

1. The liveness/readiness distinction is real, not just a naming exercise —
   `/api/health` and `/api/health/ready` genuinely diverge when the database
   is down (step 2), which is the entire point of separating them.
2. The app recovers automatically once its dependency (MySQL) comes back —
   no restart, no manual intervention, no stuck "unhealthy" state (step 3).
   This is a strong signal for an automated deployment: a monitor that paused
   traffic to this instance during the outage could safely resume traffic as
   soon as `/api/health/ready` returns `200` again, without a human in the loop.
3. The failure was observed safely: no crash, no unhandled exception reaching
   the client, no 500 error — the `try/catch` in `healthReady()` turns a raw
   PDO/database exception into a clean, documented `503` response.

## Scope note

This exercise targeted the single dependency this app has at the HTTP layer
(MySQL). It did not test disk-full, out-of-memory, or network-partition
scenarios — consistent with the Week 16 workload model's stated scope
(single-session, time-boxed evaluation on a development machine, not a
production monitoring exercise).
