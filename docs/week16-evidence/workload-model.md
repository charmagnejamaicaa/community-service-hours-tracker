# Week 16 — Workload Model and Acceptance Criteria

**Project 20: Community Service Hours Tracker**
**Decision question:** What load should this API be expected to handle, and what response time / throughput / error rate counts as acceptable, given this is a small internal tool for one school's community-service tracking (not a public, internet-scale product)?

## Context

The app serves one institution's students, supervisors, coordinators, and advisers — realistically dozens to a few hundred students, not thousands, with usage concentrated around activity submission and the deadline approach (per `HoursRules`/`DailyJob`). There is no public signup and no anonymous traffic; every authenticated route is already rate-limited to 60 req/min/user (Week 15), and login to 5 attempts/min (Week 14).

## User journeys modeled

| Journey | Request mix | Who | Frequency |
| --- | --- | --- | --- |
| J1 — Check progress | Login → GET `/auth/me` → GET `/students/{id}/progress` | Student | Very frequent, especially near the deadline |
| J2 — Register + submit | Login → POST `/activities` → POST `/activities/{id}/submissions` | Student | Occasional, bursty near deadline |
| J3 — Review queue | Login → GET `/submissions?status=SUBMITTED` → PATCH `/submissions/{id}/verify` or `/approve` | Supervisor/Coordinator | Regular, batches of several in a row |
| J4 — Health/monitoring | GET `/health` | Ops/monitoring | Continuous, low-volume, highest-priority to stay fast |

## Two feasible approaches considered

1. **Scale-tested like a public product** (hundreds of concurrent users, sub-100ms targets). Rejected: massively over-engineered for the actual user base, would justify infrastructure (load balancers, caching layers, horizontal scaling) this project has no organizational mandate or resources for, and the evidence would misrepresent what was actually tested.
2. **Scale-tested for the real institution** (tens of concurrent users, a short burst near deadlines). **Selected.** Matches the actual deployment context (one school, no paid infra), keeps measurements honest and reproducible on a single developer machine, and still exercises the rate limiter and database under realistic contention.

## Test types and what each asks

| Type | Question |
| --- | --- |
| **Baseline** | With exactly 1 request at a time, how fast is each endpoint on its own? |
| **Load** | At a realistic peak (10 concurrent users, representative of a classroom checking near a deadline), does response time stay acceptable and do all valid requests succeed? |
| **Stress** | Pushed well past that (50-100 concurrent), where does it start failing, and does it fail *safely* (clean 429/503, not a crash or data corruption)? |

Spike and endurance (sustained load over hours) are explicitly **out of scope** — this is a single-session, time-boxed evaluation on a development machine, not a production monitoring exercise. This limitation is stated again in the final readiness recommendation.

## Acceptance criteria (measurable, decided before testing)

| Metric | Baseline (1 user) | Load (10 concurrent) | Stress (50-100 concurrent) |
| --- | --- | --- | --- |
| p95 response time, `GET /health` | < 100 ms | < 300 ms | not required to pass, but must not hang |
| p95 response time, `GET /students/{id}/progress` (authenticated read) | < 300 ms | < 800 ms | not required to pass |
| Error rate (valid requests) | 0% | 0% | N/A — requests beyond the rate limit are EXPECTED to return 429, which counts as correct behavior, not an error |
| Throughput | N/A | sustain 10 concurrent without timeouts | server must return clean HTTP responses (429/503), never hang or crash |

**Owner / authority to accept:** Charmagne Jamaica Marcos, as sole developer and the only role authorized to sign off on this student project's readiness evaluation (no organizational IT exists for this course project).

## Evidence to preserve

Raw `ab` (Apache Bench) output for each test, saved under `docs/week16-evidence/`, with descriptive filenames (`ab-baseline-health.txt`, `ab-load-progress.txt`, `ab-stress-login.txt`, etc.) plus this interpretation document.
