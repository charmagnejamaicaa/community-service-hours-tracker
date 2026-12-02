# Week 18 — Architecture and Security Defense Brief

**Project 20: Community Service Hours Tracker**

## System boundary and data flow

```
[Flutter Web client, Chrome]
      | HTTPS only (Caddy :8443 -> Laravel :3000, plain HTTP refused with 426)
[Laravel 12 REST API]
      | role-checked, ownership-checked, rate-limited
[MySQL: service_hours database]
```

**Trust boundary:** the Flutter client is public and untrusted — no secret
lives in it, and every authorization decision is re-checked server-side
(proven by Week 15's `AuthorizationTest`, 20 tests, and UAT-6's adviser
read-only confirmation). The browser only holds a short-lived bearer token
in memory (lost on refresh, by design — see Known Limitations).

## Access control model

| Role | Can do | Cannot do |
| --- | --- | --- |
| Student | Register own activities, submit own hours, view own progress | View other students' data, verify/approve anything |
| Supervisor | View and verify submitted hours | Approve hours, view progress summaries |
| Coordinator | Approve/reject hours, run the daily job, handle failed notifications, view all progress | Verify (separation of duties: verify and approve are different roles) |
| Adviser | View progress summaries (read-only) | Any write action anywhere |

Enforced at the route-middleware level (`role:...` on every authenticated
route) and again inside controllers for ownership (a student can only act on
their own `student_id`, checked against the authenticated user's token —
not a client-supplied value).

## Protected exchange

- **Passwords:** bcrypt hashed, never logged, never returned in any response.
- **Tokens:** Laravel Sanctum, SHA-256 hashed at rest, expire after 60 minutes, revoked immediately on logout or on a role/student_id change (Week 15 `UserObserver`).
- **Transport:** HTTPS enforced at the application layer (`REQUIRE_HTTPS`), not just assumed from infrastructure — plain HTTP gets a `426` before any business logic runs.
- **Rate limiting:** 5/min on login (credential-guessing defense), 60/min/user on all authenticated routes (resource-exhaustion defense, API4:2023).

## Failure handling

- Transient notification failures retry with backoff (1 min, then 5 min), then move to a manual review queue rather than retrying forever or silently dropping.
- Database unreachability is detected explicitly (`/api/health/ready`) and the app recovers automatically once the dependency returns — demonstrated live in Week 16, not just claimed.
- Overload is handled by rejecting excess requests cleanly (`429`) rather than queuing unboundedly or crashing — proven under real concurrent load (Week 16 stress test: exactly the rate-limited 60 of 150 requests succeeded, 0 crashes).

## Residual risk (stated plainly, not hidden)

1. **Database migrations gap** — core tables exist only via manual SQL import, not Laravel migrations. This is an operational/deployment risk: a new environment cannot be stood up with `php artisan migrate` alone.
2. **Dev-only application server** — `php artisan serve` cannot meet this project's own performance targets under concurrent load; a production-grade server is required before any real usage.
3. **No multi-factor authentication or password reset flow.**
4. **Single shared demo password** across all fictional accounts (acceptable for a course prototype with fictional data; not acceptable for real credentials).
5. **Token held in browser memory only** — a deliberate trade-off (avoids XSS-exploitable localStorage token theft) with the accepted cost that refreshing the page signs the user out.

Each of these is already documented with full detail in `docs/security-note.md`, `docs/week16-evidence/deployment-config-review.md`, and `README.md`'s Known Limitations section — this brief is a defense-ready summary, not new information.

## Why this architecture, not an alternative

Full reasoning and the rejected alternative (an earlier Node.js/Express
prototype, kept in `/backend` for history) are in
`docs/week17-evidence/architecture-decision-record.md`. Summary: Laravel's
built-in, security-reviewed auth/rate-limiting/testing scaffolding was
already implemented and evidenced across 5 weeks of work; the Express
prototype had none of that built and would require redoing that work from
zero in a different ecosystem, for no corresponding benefit identified.
