# Week 18 — Course Evidence Map and Readiness Checklist

**Project 20: Community Service Hours Tracker**

Links every course requirement to where its evidence actually lives, so a reviewer never has to take a claim on faith.

| Requirement / CLO area | Evidence | Location |
| --- | --- | --- |
| Bounded workflow (actors, trigger, validation, outputs) | Workflow boundary doc | `docs/workflow-boundary.md` |
| Automation (event-driven + scheduled) | Trigger decision, daily job | `docs/trigger-decision.md`, `php artisan app:daily-job` |
| Retry/recovery for unreliable dependencies | Retry policy + failure injection demo | `docs/retry-recovery-policy.md`, `docs/week15-evidence/failure-injection.md` |
| Authentication | Sanctum login, token expiry/revocation | `docs/security-note.md`, `AuthenticationTest.php` (14 tests) |
| Authorization (role + ownership) | Role table, per-role tests | `docs/security-note.md`, `AuthorizationTest.php` (20 tests) |
| Secure transport | HTTPS enforcement via Caddy, HSTS | `docs/security-note.md`, `security-demo.ps1` |
| OWASP API Security hardening | Rate limiting, token revocation, pagination | `docs/week15-evidence/hardening-report.md` |
| Testing (unit + feature) | 84/84 PHPUnit tests passing | `backend-laravel/tests/`, `docs/week16-evidence/test-suite-after-readiness-check.txt` |
| Integration regression | 38-request Postman suite, 0 regressions | Postman collection (Weeks 13-15) |
| Performance evaluation | Workload model + real load/stress tests | `docs/week16-evidence/workload-model.md`, `ab-*.txt` |
| Reliability / liveness vs readiness | `/health` vs `/health/ready`, live failure/recovery | `docs/week16-evidence/readiness-check-evidence.md` |
| Deployment configuration review | Honest config review incl. migrations gap | `docs/week16-evidence/deployment-config-review.md` |
| Rollback plan | Tag-based rollback procedure | `docs/week16-evidence/rollback-plan-and-readiness-recommendation.md` |
| User acceptance testing | 7/7 scenarios across 4 roles | `docs/week17-evidence/uat-plan.md`, `uat-result-record.md` |
| Final technical evaluation | 6-attribute evidence matrix | `docs/week17-evidence/final-technical-evaluation-matrix.md` |
| Architecture decision | Laravel vs. abandoned Express prototype | `docs/week17-evidence/architecture-decision-record.md` |
| API documentation | OpenAPI 3.1 spec | `docs/week17-evidence/openapi.yaml` |
| Handover / maintenance plan | README known limitations + maintenance plan | `README.md` |
| Flutter Web interface (all required states) | Screenshots, responsive-layout evidence | `docs/screenshots/` |
| Version history / change control | Tags v1.0.0-v5.0.0, each with a GitHub Release | GitHub Releases page |

## Readiness checklist

- [x] Every requirement above has at least one evidence artifact (not just a claim)
- [x] At least one adverse/failure case is demonstrated, not just the happy path (login lockout, invalid hours, rate limiting, MySQL outage)
- [x] Known limitations are documented, not hidden (migrations gap, dev server, UAT-F1)
- [x] No real secrets, credentials, or personal data anywhere in the repo (`.env` gitignored, fictional demo accounts only)
- [x] Every week's work is tagged and released (rollback is possible, not just theoretical)
- [ ] Demonstration script rehearsed at least once before the live defense (Topic 2, below)

## Gaps this map reveals (stated honestly, not smoothed over)

1. The database migrations gap (Weeks 15-16) is still open — this is the single most-cited limitation across Weeks 16 and 17, and should be the first thing mentioned if asked "what's not finished."
2. The dev-only application server limitation (Week 16) is still open — same treatment.
3. UAT-F1 (Activity ID manual retype) is a known, deferred usability item, not a blocker.

None of these gaps block the course defense — they are exactly the kind of "honest limitation statement" the module requires, and all three are already fully documented with evidence, not just mentioned here for the first time.
