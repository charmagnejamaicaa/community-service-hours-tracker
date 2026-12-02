# Week 18 — Individual Technical Viva Preparation Sheet

**Project 20: Community Service Hours Tracker**
**Student:** Charmagne Jamaica Marcos (24-10337, BIST 3A)

This is a solo course project, so "individual contribution" below is the
entire project — but the format still forces honest self-assessment of what
is understood deeply vs. what was implemented but is weaker ground.

## Likely questions and how to answer them

| Question | Answer approach |
| --- | --- |
| "Walk me through what happens when a student submits hours." | Trace it live: Flutter form → `POST /activities/{id}/submissions` → `WorkflowController::submitHours` → validates hours (0-12), date (not future, not >30 days old) → ownership check (studentId matches token) → `DbWorkflowRepository` writes row, status `SUBMITTED` → response → dashboard reflects pending hours. |
| "Why did you choose Laravel over keeping the Node/Express prototype?" | Point to `docs/week17-evidence/architecture-decision-record.md` — built-in auth/rate-limiting/testing scaffolding already implemented and evidenced vs. the prototype having none of it built. |
| "What's the biggest unresolved issue in this project?" | The database migrations gap — core tables only exist via manual SQL import, not `php artisan migrate`. Say this without hesitation; it's already documented in 3 places (Weeks 15, 16, 17), so owning it directly is stronger than being caught not knowing it. |
| "How do you know the rate limiter actually works, not just that the code looks right?" | Point to `docs/week16-evidence/ab-stress-progress.txt` — real concurrent load test, exactly 60 of 150 requests succeeded (matching the 60/min limit precisely), 90 cleanly rejected, 0 crashes. Code review alone wouldn't prove this; the load test does. |
| "What would you do differently if you had more time?" | Convert schema.sql to real migrations first (highest-priority known limitation), then move off `php artisan serve` to a production server. Both are already named, in priority order, in the README's Maintenance Plan section — not improvised here. |
| "How do you know your authorization checks can't be bypassed from the Flutter app?" | Because the checks are server-side, not client-side — the Flutter app has no special privilege, and `AuthorizationTest.php` (20 tests) proves this directly against the API, not through the UI. Also demonstrated live in UAT-6 (adviser nav has no write controls AND the API itself would reject a write attempt even if one were attempted directly). |
| "What's the difference between your liveness and readiness checks, and why have both?" | Liveness (`/health`) answers "is the process alive" — useful for deciding whether to restart it. Readiness (`/health/ready`) answers "can it actually serve requests right now" — useful for deciding whether to route traffic to it. Conflating them (as the original single `/health` did) means a monitor could keep sending traffic to an instance whose database is down, since the process itself would still report "ok." |
| "What part of this can you modify independently, right now, without looking anything up?" | The workflow state machine (`WorkflowController`, the status transitions) and the authentication/authorization logic — these were iterated on directly across Weeks 13-15 and are the most deeply understood. Be honest if a specific Flutter widget detail is less fresh — say so rather than bluffing. |
| "Is this production ready?" | No — say this directly and immediately, then explain why: the migrations gap and the dev-server limitation are both named, with evidence, as pre-production blockers in `docs/week16-evidence/rollback-plan-and-readiness-recommendation.md`. Claiming "production ready" would contradict the project's own evidence. |

## Self-check before the viva

- Can I explain *why* each major control exists (not just that it exists)?
- Can I point to the exact file/line or exact evidence artifact for any claim I make, rather than speaking from memory alone?
- Am I ready to say "I'm not certain, but here's how I'd verify it" for anything outside the core areas above, rather than guessing confidently?
