# Community Service Hours Tracker

**Course:** PFEBSIT 002 Integrative Programming and Technologies 2
**Project:** Project 20 - Community Service Hours Tracker
**Student:** Charmagne Jamaica Marcos
**ID:** 24-10337
**Section:** BIST 3A
**Institution:** University of La Salette, Inc. - College of Information Technology

## Overview

Students need accurate progress records for their required community service hours. This system lets students register service activities and submit attendance or evidence, lets partner supervisors verify the hours, and lets coordinators approve, correct, and complete the records. Automation keeps everyone informed: it calculates remaining hours, sends deadline reminders, alerts on missing verifications, and produces progress summaries.

**Users:** students, coordinators, partner supervisors, advisers.

**Workflow:** activity registration -> attendance/evidence submission -> supervisor verification -> hour approval -> correction -> completion.

## Tech Stack

- **Frontend:** Flutter Web
- **Backend:** Laravel 12 (PHP 8.2) REST API with Laravel Sanctum token sign-in
- **Database:** MySQL (XAMPP)
- **HTTPS (local):** Caddy gateway, `https://localhost:8443` to the API on port 3000
- **Scheduler:** Laravel scheduler (`php artisan schedule:work`), daily at 08:00 Asia/Manila
- **Tests:** PHPUnit (`php artisan test`, 84 tests) and Flutter widget tests (`flutter test`)
- **API documentation:** [OpenAPI 3.1 spec](docs/week17-evidence/openapi.yaml)

## Versions

| Version | Week | What it contains |
| --- | --- | --- |
| v1.0.0 | 13 | Automation foundation and reliable workflow (SA7) |
| v2.0.0 | 14 | Secure integration: sign-in, roles, HTTPS, safe logging (SA8 / IA5) |
| v3.0.0 | 15 | Integration testing and hardening: rate limiting, token revocation, pagination (IA6) |
| v4.0.0 | 16 | Performance, reliability, and deployment evaluation |
| v5.0.0 | 17 | Final UAT, technical evaluation, architecture decision, OpenAPI docs, handover (SA9 / AS3) |

## Project Status (Weeks 13-18)

| Week | Assessment | Status |
| --- | --- | --- |
| 13 | SA7 - Automation case and reliable workflow | Done (v1.0.0) |
| 14 | SA8 / IA5 - Secure integration | Done (v2.0.0) |
| 15 | IA6 - Testing and hardening | Done (v3.0.0) |
| 16 | Performance and deployment evaluation | Done (v4.0.0) |
| 17 | SA9 / AS3 - UAT and technical report | Done (v5.0.0) |
| 18 | E3 - Final demo and defense | Not started |

## Week 13 (SA7) Evidence

All documents are in the [`docs/`](docs/) folder:

- [Workflow boundary](docs/workflow-boundary.md)
- [Trigger decision](docs/trigger-decision.md)
- [Flutter screen flow](docs/screen-flow.md)
- [API contract](docs/api-contract.md)
- [Retry and recovery policy](docs/retry-recovery-policy.md)
- [Maintainability note](docs/maintainability-note.md)
- [Week 13 summary](docs/week-13-summary.md) (what was built, problems met, what is left)

Other evidence:

- **Structured logs:** JSON lines with IDs and codes only, written to `backend-laravel/storage/logs/structured.log` and to the terminal.
- **One recovered transient failure and one permanent failure sent to manual review:** run `php artisan app:demo-failures`. The permanent failure appears in `GET /api/notifications/failed` and in the Review queue screen of the Flutter app.
- **Screenshots:** [`docs/screenshots/`](docs/screenshots/)

### What is built

- **Workflow API:** register activity, submit hours, verify or reject, approve, return for correction, resubmit. Each step is checked against the workflow rules, and concurrent changes are safe (the second user gets a 409 conflict).
- **Automation:** remaining-hour calculation on approval (event-driven); deadline reminders, missing-verification alerts, and progress summaries in a daily job (scheduled).
- **Reliability:** notifications use bounded retries (3 attempts, 1 minute then 5 minutes). Temporary failures are retried and recover; permanent failures go to a manual review queue, where a coordinator marks them handled. A unique key prevents duplicate notifications.
- **Flutter Web screens:** login, dashboard, register activity, submit hours, verification queue, approval, progress summary, review queue and account, shown according to the signed-in role (student, supervisor, coordinator, adviser). Each screen handles loading, empty, error with retry, and success states.
- **Consistent errors:** every error uses `{ error: { code, message, details?, referenceId } }`, and the reference ID also appears in the logs.

## Week 14 (SA8 / IA5) Evidence

- [Security note](docs/security-note.md): controls, role table, cryptography decision record, adverse behavior, residual risk
- [API contract](docs/api-contract.md): now with sign-in, roles and the security headers
- [Week 14 summary](docs/week-14-summary.md): what was built, problems met, what is left
- **Adverse behavior demo:** `docs/security-demo.ps1` shows wrong password, no token, altered token, expired token, revoked token, wrong role, another student's data, invalid input, plain HTTP and too many sign-ins, each with its status code.
- **Tests:** `php artisan test` (81 backend tests at the time) and `flutter test` (42 tests).
- **Screenshots:** [`docs/screenshots/`](docs/screenshots/) (files 12 and up are Week 14)

### What changed in Week 14

- **Sign-in:** email and password return a token that expires after 60 minutes. The Flutter app opens on a login screen; the role comes from the server. Sign out revokes the token.
- **Role and ownership checks on every endpoint.** Students see only their own data. The Week 13 `X-Demo-Role` header is gone.
- **HTTPS:** the API refuses plain HTTP (`426`). Locally, Caddy provides `https://localhost:8443`.
- **Safer logging and errors:** passwords, tokens and emails are redacted from logs; failed logins log no email; unexpected errors show only a reference ID.
- **Login limit:** 5 attempts per minute, then `429`.

## Week 15 (IA6) Evidence

All documents are in [`docs/week15-evidence/`](docs/week15-evidence/):

- `hardening-report.md`: 3 real weaknesses found via deliberate OWASP API Security Top 10 review (not from failing tests), each mapped to a risk, the fix, and a proof test.
- `failure-injection.md`: controlled failure demo output.
- `traceability-matrix.md`: requirement -> test traceability, including the 3 new security tests.

### What changed in Week 15

- **General rate limiting:** every authenticated route is now limited to 60 requests/minute/user (API4:2023, Unrestricted Resource Consumption), in addition to the existing 5/minute login limit.
- **Token revocation on role change:** if a user's role or linked student id changes, their existing tokens are revoked immediately (closes a Broken Function Level Authorization gap, API5:2023).
- **Paginated, capped submission listing:** `GET /submissions` now accepts `limit`/`offset` (capped at 100) instead of returning unbounded results.
- **Tests:** `php artisan test` (84 tests, up from 81), full Postman regression (38 requests, 0 regressions after the fixes).

## Week 16 (Performance, Reliability, Deployment) Evidence

All documents are in [`docs/week16-evidence/`](docs/week16-evidence/):

- `workload-model.md`: baseline/load/stress definitions and acceptance criteria matched to this project's real scale (not internet-scale).
- `ab-baseline-health.txt`, `ab-baseline-health-after-cache.txt`, `ab-load-progress.txt`, `ab-stress-progress.txt`: real Apache Bench results.
- `readiness-check-evidence.md`: a live failure/recovery exercise (MySQL stopped and restarted) proving the app fails safely and recovers automatically.
- `deployment-config-review.md`: honest review, including the schema.sql-vs-migrations limitation (see Known Limitations below).
- `rollback-plan-and-readiness-recommendation.md`: a conditional, evidence-based recommendation — not an unsupported "production ready" claim.

### What changed in Week 16

- **New readiness check:** `GET /api/health/ready` verifies the database connection, distinct from the existing liveness check (`GET /api/health`), which checks only that the PHP process is alive.
- **Load testing confirmed a real limitation:** `php artisan serve` (a dev-only server per Laravel's own documentation) cannot meet the stated latency targets under even 10 concurrent users. This is an infrastructure gap, not a code defect, and is carried into Known Limitations below.

## Week 17 (SA9 / AS3) Evidence

All documents are in [`docs/week17-evidence/`](docs/week17-evidence/):

- `uat-plan.md`: UAT scope, the 4 in-scope roles, 7 scenarios, acceptance criteria, and decision authority.
- `uat-result-record.md`: all 7 UAT scenarios run live through the Flutter Web app across all 4 roles — **7/7 accepted**, plus 1 minor usability finding (acknowledged and deferred, with rationale).
- `final-technical-evaluation-matrix.md`: evidence from Weeks 13-17 organized against interoperability, security, reliability, performance, usability, and maintainability.
- `architecture-decision-record.md`: compares the current Laravel architecture against the earlier, abandoned Express prototype (`/backend`) and recommends staying with Laravel, with reasons and disadvantages stated.
- `openapi.yaml`: OpenAPI 3.1 specification for the full API, with response shapes confirmed against real Postman responses where noted.

## Repository Layout

```
/backend-laravel   Laravel REST API (current backend)
/backend           Earlier Node.js/Express prototype (kept for history; compared against in Week 17's architecture decision record)
/frontend          Flutter Web source
/docs              Documentation and evidence (including docs/screenshots, docs/week15-evidence, docs/week16-evidence, docs/week17-evidence)
```

## How to Run

Requirements: PHP 8.2+, Composer, MySQL (XAMPP), Flutter SDK, Chrome.

1. **Database:** start MySQL in XAMPP. In phpMyAdmin, run `backend/schema.sql` and then `backend/schema_notifications.sql` (this creates the `service_hours` database with fictional sample data). **Note:** this manual-import step is a known limitation — see below.
2. **Backend:**