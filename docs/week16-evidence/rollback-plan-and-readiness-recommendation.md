# Week 16 — Rollback Plan and Final Readiness Recommendation

**Project 20: Community Service Hours Tracker**

## Rollback plan

Every week's work (Weeks 13-15) was merged to `main`, tagged (`v1.0.0`,
`v2.0.0`, `v3.0.0`), and published as a GitHub Release. This gives a concrete,
tested rollback procedure, not just a theoretical one:

1. **Identify the last known-good tag.** `git tag --list` shows all released
   versions; each GitHub Release page documents what changed and links its
   evidence.
2. **Roll the deployed code back:**
   ```
   git checkout v3.0.0
   ```
   (or, for a server deployment rather than a local checkout, re-deploy the
   release artifact/zip attached to that tag's GitHub Release.)
3. **Roll the database back, if the failed release included migrations.**
   Laravel supports `php artisan migrate:rollback --step=N` for the real
   migrations. **Caveat, carried over from the deployment config review:**
   this does NOT cover the 4 manually-imported tables (`students`,
   `activities`, `submissions`, `notifications`), since they aren't
   migrations. Until those are converted to real migrations, a database
   rollback for those tables means restoring from a manual MySQL backup
   (e.g., a `mysqldump` taken before the deploy) — this is a real gap, listed
   again below as a required pre-production fix.
4. **Verify the rollback worked** using the same evidence this project
   already produces every week: run `php artisan test` (expect 84/84
   passing), hit `/api/health` and `/api/health/ready` (expect `200`), and
   spot-check one Postman request per role.
5. **Communicate the rollback** — for this project, that means a short note
   in the next GitHub Release or a commit message explaining why the
   previous version was reverted to, so the history stays honest.

**Trigger conditions for a rollback** (decided in advance, not improvised
during an incident): `/api/health/ready` returning `503` persistently (not
recoverable by restarting MySQL, per the Week 16 failure/recovery exercise),
a spike in `5xx` responses, or a regression caught by `php artisan test`
after a deploy that wasn't caught before merge.

## Final readiness recommendation

**Recommendation: Conditional approval for continued use as a course/demo
project — NOT a production-ready claim.**

This project meets a real, demonstrated bar for its actual purpose (a
graded course deliverable with a live demo and oral defense), but does not
meet the bar for real, unsupervised production use by an actual institution.
Both of those things are true at once, and this report states both rather
than rounding up to "production ready," per the Week 16 module's explicit
warning against that overstatement.

### What is genuinely solid (backed by evidence already delivered)

- Core workflow logic is correct end-to-end (Week 13 Postman suite, 38
  requests, 5 folders, zero regressions after Week 15 fixes).
- Authentication and authorization are enforced correctly, including under
  real test coverage (84/84 PHPUnit tests, OWASP-mapped hardening in Week 15).
- The app fails *safely* under overload — proven with live traffic
  (`ab-stress-progress.txt`: exactly the rate-limited 60 requests succeeded,
  90 were cleanly rejected, zero crashes, zero hangs).
- The app recovers automatically once a failed dependency (MySQL) comes back
  — proven live in Week 16's failure/recovery exercise, with no restart
  needed.
- Liveness and readiness are now correctly distinguished at the HTTP level
  (`/api/health` vs `/api/health/ready`), which is the actual mechanism a
  real deployment platform needs to make restart-vs-wait decisions safely.
- Every release is reproducible and reversible (git tags + GitHub Releases,
  Weeks 13-15 already proven in practice).

### What is a required fix before any real production use (not yet done, explicitly out of scope for this course project's remaining weeks unless assigned)

1. **Database migrations gap.** Convert `schema.sql` / `schema_notifications.sql`
   into real Laravel migrations for `students`, `activities`, `submissions`,
   and `notifications`, so `php artisan migrate` alone builds the full schema
   with no manual step. This also removes the rollback gap noted above.
2. **Production-grade application server.** Replace `php artisan serve` with
   PHP-FPM behind nginx/Apache, or Laravel Octane, before any usage beyond a
   single developer's machine — proven necessary by the Week 16 load test
   (p95 3264ms at just 10 concurrent users, vs. an 800ms target).
3. **Process discipline for `.env` changes.** The temporary
   `REQUIRE_HTTPS=false` change made for local load testing is a reminder
   that any manual `.env` edit needs an explicit, written revert step and
   verification — this was caught and reverted correctly this time, but a
   real deployment pipeline should not depend on a developer remembering.

### Scope boundary (stated plainly, not hidden)

This evaluation covers one dependency (MySQL) and one failure mode
(database down). It does not cover disk-full conditions, out-of-memory,
network partitions, or sustained (multi-hour) load — consistent with the
Week 16 workload model's stated scope: a single-session, time-boxed
evaluation on a development machine, not a production monitoring exercise.

**Owner / authority to accept this recommendation:** Charmagne Jamaica
Marcos, as sole developer and the only role authorized to sign off on this
student project's readiness evaluation (no organizational IT exists for this
course project) — consistent with the authority statement in the Week 16
workload model.
