# Week 17 — Architecture Decision Record

**Project 20: Community Service Hours Tracker**

**Decision question:** Which backend architecture should this project use
to continue being built, deployed, and maintained — and is the Laravel
architecture already in place still the right choice now that the project
is functionally complete?

## Context

This project has two real, evidenced backend approaches to compare, not
hypothetical ones: the current Laravel 12 REST API (`backend-laravel/`,
used for all of Weeks 13-17), and an earlier Node.js/Express prototype
(`backend/`, kept in the repository for history rather than deleted). Both
targeted the same database shape (`schema.sql`), and the Express version
was abandoned before Week 13 in favor of Laravel, but it remains a genuine,
not strawman, alternative for this comparison.

## Alternative A: Current — Laravel 12 monolithic REST API (synchronous)

- One Laravel application: controllers, Eloquent-ish repositories, Sanctum
  auth, a single MySQL database, synchronous request handling throughout
  (including the daily reminder job, run via `php artisan jobs:run` or
  manually, not a background queue).
- Deployed today via `php artisan serve` (dev-only; see Week 16 finding).

## Alternative B: Node.js/Express prototype (abandoned, kept for history)

- The original `backend/` folder: Express routes, raw SQL via a MySQL driver,
  no framework-level auth/validation/rate-limiting scaffolding — those would
  have had to be hand-built or added via separate npm packages
  (e.g., `express-rate-limit`, `jsonwebtoken`, `helmet`).

## Comparison

| Criterion | A: Laravel (current) | B: Express (prototype, not continued) |
| --- | --- | --- |
| **Complexity** | Higher framework surface area, but most of it (auth, validation, migrations, testing) is provided, not hand-built | Lower framework overhead, but every cross-cutting concern (auth, rate limiting, structured logging, CORS, HTTPS enforcement) must be individually selected and wired by hand |
| **Reliability** | Built-in testing framework used for 84 passing tests; Sanctum and rate limiting are maintained, security-reviewed framework code | Would require assembling and maintaining several independent npm packages for the same guarantees, each with its own update/security cadence |
| **Security** | Sanctum token handling, bcrypt hashing, and CSRF/HTTPS middleware are framework-maintained and used throughout Weeks 14-15's OWASP-mapped hardening | No equivalent built-in; the prototype had no auth, rate limiting, or hardening implemented at all — this is a real, not theoretical, gap, confirmed by inspecting the actual prototype code |
| **Cost / implementation effort** | Already fully implemented, tested, and evidenced across 5 weeks of work | Would require redoing essentially all of Weeks 14-16's work (auth, hardening, rate limiting, testing, load testing) from zero, in a different language ecosystem |
| **Available skills** | Demonstrated — the whole project to date is built and understood in Laravel/PHP | The original prototype was abandoned before significant functionality was built, so there is no comparable depth of Express experience on this project to draw on |
| **Change impact** | Switching now would mean re-implementing core workflow logic, all 84 tests, and all security hardening in a different stack, for a project that is otherwise functionally complete | N/A — switching to B now is itself the change under evaluation |
| **Data ownership / supportability** | Same MySQL database either way; Laravel's migration system (once the schema.sql gap is closed, per Week 16) gives a clearer path to supportability than hand-written SQL files | The prototype never had a migration system; schema changes would have been manual SQL edits indefinitely |

## Decision

**Recommendation: Continue with Alternative A (the current Laravel
architecture). Do not switch to or revive Alternative B.**

This is not a close call: Alternative B was abandoned before meaningful
security or testing work was done on it, and switching now would discard
84 passing tests, the full OWASP-mapped hardening from Week 15, and the
load-testing evidence from Week 16 — for a stack with no corresponding
evidence of its own. The honest reason Alternative A looks strong here is
partly survivorship: it is the path that was actually invested in. That is
disclosed here rather than presented as if both paths received equal effort.

## Consequences

**Disadvantages and new responsibilities that come with staying on Laravel,**
stated plainly rather than omitted:

- Laravel's own conventions (Eloquent, service container, artisan) must
  continue to be learned and maintained by whoever maintains this project
  next — this is real onboarding cost for a future maintainer unfamiliar
  with Laravel.
- The dev-only `php artisan serve` limitation (Week 16) is a real
  infrastructure decision that still needs to be made (PHP-FPM+nginx/Apache
  or Laravel Octane) regardless of this architecture decision — choosing
  Laravel does not solve that by itself.
- The schema.sql-vs-migrations gap (Weeks 15-16) is independent of this
  decision too and still needs its own fix.

## Review condition

Revisit this decision if: the institution requires a tech stack the IT
department already standardizes on (not stated as a current requirement),
or if a future maintainer with no PHP/Laravel background is assigned and
re-platforming is judged cheaper than their onboarding — neither condition
is true today.
