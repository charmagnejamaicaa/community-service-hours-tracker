# Week 16 — Deployment Configuration Review

**Project 20: Community Service Hours Tracker**

## Purpose

A review of how this project is actually configured and deployed today,
checked against real evidence (git state, file contents) rather than
assumption — including an honest statement of what is NOT yet
production-ready, per the module's explicit requirement not to claim
"production ready" without support.

## 1. Environment configuration (`.env` vs `.env.example`)

Verified via `git ls-files .env.example` and `git status --short`:

- `.env.example` **is** tracked in git — a template with placeholder values,
  safe to commit.
- `.env` **is not** tracked (confirmed absent from `git status --short`
  output even while modified) — correctly excluded via `.gitignore`, so real
  secrets (DB password, app key, demo credentials) never reach GitHub.

This is the correct separation for a Laravel project and needs no change.

**Caveat found during Week 16 load testing:** `.env`'s `REQUIRE_HTTPS` flag
was temporarily set to `false` to work around a local tool limitation
(`ab.exe` lacking HTTPS support), then reverted and re-verified afterward
(see `ab-baseline-health.txt` and the HTTPS re-verification step). This is
noted here as a process risk: any temporary `.env` change for local testing
must be tracked and reverted before considering the environment ready again.
A real deployment pipeline would run this kind of config check automatically
rather than relying on a developer's memory.

## 2. Database migrations vs. manual SQL import (known limitation)

Verified via `git ls-files database/migrations`:

```
database/migrations/0001_01_01_000000_create_users_table.php
database/migrations/0001_01_01_000001_create_cache_table.php
database/migrations/0001_01_01_000002_create_jobs_table.php
database/migrations/2026_11_08_000001_add_role_and_student_to_users_table.php
database/migrations/2026_11_08_063836_create_personal_access_tokens_table.php
```

**Finding:** the application's core domain tables — `students`, `activities`,
`submissions`, `notifications` — are **not** Laravel migrations. They only
exist because of a one-time manual SQL import (`backend/schema.sql` and
`backend/schema_notifications.sql`, from the project's earlier Express
prototype) run once directly against MySQL via phpMyAdmin.

This was discovered firsthand in Week 15 when `php artisan migrate:fresh --seed`
failed with `Base table or view not found: students`, because `migrate:fresh`
only knows about the 5 migrations above — it has no knowledge of the 4
manually-imported tables.

**Why this matters for deployment:** `php artisan migrate` is the standard,
repeatable way to stand up a database on a new environment. Right now, doing
that alone on a brand-new server would leave the 4 core tables missing, and
the app would fail immediately. The real, full setup procedure today is:
"run migrations, **then** manually import `schema.sql` and
`schema_notifications.sql` via phpMyAdmin" — an undocumented, manual,
easy-to-forget step.

**Honest limitation statement:** this is a real gap, not a hidden one. It is
carried into the final readiness recommendation as a required pre-production
fix: write proper Laravel migrations for `students`, `activities`,
`submissions`, and `notifications` so `php artisan migrate` alone can build
the full schema on any environment, with no manual SQL step.

## 3. Application server (`php artisan serve`)

Confirmed by Week 16 Step 3 load testing (`ab-load-progress.txt`,
`ab-stress-progress.txt`): the dev server used throughout this entire
project, `php artisan serve`, is explicitly documented by Laravel itself as
a local-development convenience, not a production server. Under just 10
concurrent users it could not meet the stated 800ms p95 target (measured
3264ms), because it processes one request at a time rather than truly in
parallel.

**Carried into the final recommendation:** before any real (non-classroom)
usage, this needs PHP-FPM behind nginx or Apache, or Laravel Octane — not a
code change, a hosting/infrastructure change.

## 4. Release process

Reviewed against the project's actual Week 13-15 history: each week's work
is merged to `main` via fast-forward merge, tagged (`v1.0.0`, `v2.0.0`,
`v3.0.0`), and published as a GitHub Release with release notes. This gives
every past state of the app a recoverable, labeled snapshot — which directly
supports the rollback plan below.

## 5. Secrets and credentials

- Demo user passwords live in `.env` (`DEMO_USER_PASSWORD`), not hardcoded in
  source — correct.
- Database credentials live in `.env`, not source — correct.
- No API keys or third-party secrets exist yet in this project (no external
  services integrated), so there is nothing further to check here.

## Summary table

| Area | Status | Action needed before production |
| --- | --- | --- |
| `.env`/`.env.example` separation | Correct | None |
| Database migrations | **Incomplete** — 4 core tables undocumented/manual | Write migrations for students/activities/submissions/notifications |
| Application server | **Dev-only** | Move to PHP-FPM+nginx/Apache or Laravel Octane |
| Release/versioning process | Working (v1.0.0-v3.0.0 proven) | None — continue the same pattern |
| Secrets management | Correct | None |
