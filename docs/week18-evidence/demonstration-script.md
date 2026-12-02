# Week 18 — Technical Demonstration Script and Recovery Plan

**Project 20: Community Service Hours Tracker**

## Pre-demo checklist (run before the audience arrives)

1. MySQL running (XAMPP Control Panel → Start MySQL)
2. Backend: `cd backend-laravel && php artisan serve --port=3000`
3. HTTPS gateway: `caddy reverse-proxy --from localhost:8443 --to 127.0.0.1:3000`
4. Confirm `REQUIRE_HTTPS=true` in `.env` (must NOT be the Week 16 load-testing override)
5. Confirm readiness: open `https://localhost:8443/api/health/ready` → expect `200 {"status":"ok"}`
6. Frontend: `cd frontend && flutter run -d chrome`
7. Have all 5 demo accounts' credentials ready (`student1`, `student2`, `supervisor`, `coordinator`, `adviser` @example.test + the shared demo password)

## Demo order (~8-10 minutes, normal path)

1. **Student** — log in, show dashboard (progress bar, hours breakdown), register an activity, submit hours, show pending hours update live.
2. **Student (adverse case)** — attempt an invalid submission (hours > 12) to show validation and clear error messaging — proves the system doesn't just show happy paths.
3. **Supervisor** — log in, show the verification queue with full context (student, activity, evidence), verify the submission.
4. **Coordinator** — log in, approve the verified submission, show the student's approved hours increase; briefly show the Manual Review Queue (empty state).
5. **Adviser** — log in, show the read-only progress summary across all students, point out there are no edit/approve controls in the nav (role boundary enforced, not just hidden by convention).
6. **Security headers / HTTPS** — open browser dev tools Network tab briefly, show the request going to `https://localhost:8443`, mention plain HTTP is refused (`426`).
7. **Automated evidence (optional, time permitting)** — run `php artisan test` live to show 84/84 passing in front of the panel.

## Prepared failure/recovery demonstration (required by the module)

**Scenario:** stop MySQL mid-session, show the readiness check correctly detect it, then restart and show automatic recovery.

1. Hit `https://localhost:8443/api/health` — show `200 ok` (liveness: process still alive).
2. Stop MySQL in XAMPP.
3. Hit `https://localhost:8443/api/health/ready` — show `503` (readiness correctly detects the dependency is down).
4. Restart MySQL.
5. Hit `/api/health/ready` again — show it returns to `200` automatically, no app restart needed.

This is the same exercise already proven and evidenced in `docs/week16-evidence/readiness-check-evidence.md` — the demo simply re-performs it live.

## Backup evidence path (if live demo fails during review)

If MySQL, Caddy, or the Flutter dev server fails to start during the actual
review session, do not attempt to debug live in front of the panel. Instead:

- Show the screenshots in `docs/screenshots/` covering the same workflow states.
- Show the raw evidence files directly: `docs/week15-evidence/`,
  `docs/week16-evidence/`, `docs/week17-evidence/`.
- State plainly that the live environment is unavailable right now and that
  the preserved evidence shows the same behavior that would be demonstrated
  live — this is itself the honest, professional response the module expects,
  not a cause for panic.

## Timing budget

- Pre-demo checklist: do before the session, not during it.
- Normal-path demo (steps 1-6): ~8 minutes.
- Failure/recovery demo: ~2 minutes.
- Leaves time for Q&A / viva within a typical defense slot.
