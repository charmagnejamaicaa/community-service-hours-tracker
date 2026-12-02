# Week 17 — Final Technical Evaluation Matrix

**Project 20: Community Service Hours Tracker**

**Purpose:** Assemble evidence already produced across Weeks 13-17 against
the 6 quality attributes the module requires (interoperability, security,
reliability, performance, usability, maintainability), so a reviewer can see
the chain from requirement → evidence → gap without reconstructing it from
memory. This section is evidence-gathering, not new testing — it links to
what already exists.

**Important framing, per the module's own caution:** the absence of an
observed failure is not proof of safety. Where evidence is limited in scope,
that scope limit is stated here, not implied as broader coverage than it is.

## Evaluation matrix

| Quality attribute | Evidence | Where | Verdict | Known gap |
| --- | --- | --- | --- | --- |
| **Interoperability** | REST API consumed successfully by an independent Flutter Web client across all 4 roles; standard JSON request/response contracts; standard HTTP status codes and a consistent error envelope (`error.code`, `error.message`, reference id) | Weeks 13-14 Postman suite (38 requests, 5 folders); Week 17 UAT (7/7 scenarios via the real client, not direct API calls) | **Met** | No OpenAPI spec existed before Week 17 (addressed in Topic 2 of this week) |
| **Security** | Bcrypt password hashing; Sanctum bearer tokens (hashed at rest); HTTPS enforced via Caddy with HSTS; role-based authorization enforced server-side (not just hidden in the UI, confirmed by UAT-6's adviser check plus Week 14/15's dedicated `AuthorizationTest`); login rate limiting (5/min); general API rate limiting (60/min/user); token revocation on role change; OWASP API Security Top 10 mapping for API4:2023 and API5:2023 | Week 14 (`hardening-report.md` predecessor), Week 15 `hardening-report.md`, `traceability-matrix.md` | **Met**, with residual risk documented | Core domain tables are not yet covered by automated schema migrations (see Maintainability row) — a security-adjacent risk, since an undocumented manual setup step is itself a deployment risk |
| **Reliability** | 84/84 automated tests passing; demonstrated safe-failure behavior under real concurrent load (rate limiter correctly rejected exactly the expected 90 of 150 requests, 0 crashes); live failure/recovery exercise (MySQL stopped and restarted, readiness check correctly tracked both states, automatic recovery with no restart needed) | Week 15 `hardening-report.md`, `failure-injection.md`; Week 16 `ab-stress-progress.txt`, `readiness-check-evidence.md` | **Met** for the single dependency tested (MySQL) | Disk-full, out-of-memory, and network-partition scenarios explicitly out of scope (stated in Week 16 workload model) |
| **Performance** | Baseline, load, and stress tests run with real tooling (Apache Bench) against the live API, not simulated | Week 16 `ab-baseline-health.txt`, `ab-baseline-health-after-cache.txt`, `ab-load-progress.txt`, `ab-stress-progress.txt` | **Does not meet stated targets** — honestly reported, not hidden | `php artisan serve` (dev-only server) cannot meet the <300ms/<800ms targets under even 10 concurrent users (measured p95: 3264ms). Documented as a required pre-production infrastructure change (PHP-FPM+nginx/Apache or Octane), not a code defect |
| **Usability** | Responsive layout verified at desktop and narrow widths; loading/success/validation/error states all demonstrated; UAT across all 4 roles completed with clear, understandable feedback at every step; one minor friction point identified and explicitly logged, not hidden | Week 14/15 Flutter screenshots (`29-dashboard-desktop.png`, `30-dashboard-narrow.png`, `31-register-activity-narrow.png`); Week 17 `uat-result-record.md` (7/7 accepted, UAT-F1 logged) | **Met**, with 1 minor finding acknowledged | UAT-F1 (Activity ID must be manually retyped) deferred, not fixed — documented rationale in `uat-result-record.md` |
| **Maintainability** | Structured logging with correlation/reference ids and secret redaction; clear separation of controllers/repositories/services; versioned git history with tags (`v1.0.0`-`v4.0.0`) and GitHub Releases per week, each with evidence; 84 automated tests as a regression safety net | Weeks 13-16 git history and releases; `StructuredLogTest` (Week 13-ish origin, still passing) | **Partially met** | **Known limitation, carried forward honestly from Week 15/16:** `students`, `activities`, `submissions`, and `notifications` tables exist only via a one-time manual SQL import (`backend/schema.sql`), not Laravel migrations. `php artisan migrate` alone cannot rebuild the schema on a new environment. This is the single most significant maintainability gap in the project and is restated in the Week 17 handover documentation's "Known Limitations" section so no future maintainer is surprised by it |

## Overall verdict

The project demonstrates strong evidence across interoperability, security,
reliability, and usability, with the performance and maintainability
attributes carrying real, named gaps rather than being rounded up. This
matches the project's own Week 16 conclusion: ready for continued course use
and demonstration, not ready for unsupervised production use without the
specific fixes already named across Weeks 16-17 (database migrations
conversion, production-grade application server).
