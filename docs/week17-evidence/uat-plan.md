# Week 17 — UAT Plan: Scope, Roles, and Acceptance Criteria

**Project 20: Community Service Hours Tracker**

**Decision question:** What exactly should be tested by stakeholders (as opposed
to developers), by whom, with what data, and what counts as "accepted"?

## Boundary: UAT vs. technical verification

This project already has strong technical verification from Weeks 13-16:
84 PHPUnit tests, a 38-request Postman regression suite, OWASP-mapped
security hardening, and real load/failure testing with evidence. **UAT does
not repeat that work.** UAT instead answers a different question: *does the
system actually do what the intended users (students, supervisors,
coordinators, advisers) need it to do, in a way they find usable and
trustworthy?* Technical correctness and stakeholder acceptance are both
necessary and neither substitutes for the other.

## In-scope roles

| Role | Who they represent | What they need from the system |
| --- | --- | --- |
| Student | A student logging their own community service hours | Register an activity, submit hours, see their own progress clearly |
| Supervisor | The person who verifies a student's submitted hours | See a queue of submitted hours, verify them accurately |
| Coordinator | Approves hours and runs oversight tasks | Approve verified hours, see all students' progress, handle failed notifications |
| Adviser | Read-only oversight role | View progress summaries without being able to change anything |

These are the same 4 roles already seeded and tested technically in Weeks
13-16 (`student1@example.test`, `supervisor@example.test`,
`coordinator@example.test`, `adviser@example.test`) — UAT reuses this
existing, already-controlled test data rather than inventing new accounts,
keeping the fictional-data boundary intact.

## Out of scope for this UAT round

- Load/performance behavior (already covered in Week 16 — UAT is about
  correctness and usability, not speed).
- Anything requiring a second real institution's data (there is no real
  partner office beyond the course's own fictional data).
- Mobile app packaging (explicitly out of scope per the module: Flutter Web
  only).

## Scenarios (one per role, run through the live Flutter Web app)

| ID | Role | Scenario |
| --- | --- | --- |
| UAT-1 | Student | Log in, register a new activity, submit hours against it, see the submission reflected in progress |
| UAT-2 | Student | Attempt an invalid submission (e.g., hours out of allowed range) and confirm the error message is clear |
| UAT-3 | Supervisor | Log in, see the queue of submitted hours, verify one submission |
| UAT-4 | Coordinator | Log in, approve a verified submission, confirm the student's progress updates |
| UAT-5 | Coordinator | View the failed-notifications queue (manual review) |
| UAT-6 | Adviser | Log in, view progress summaries, confirm no edit/approve controls are available |
| UAT-7 | All roles | Log out and confirm a logged-out user cannot reach any authenticated screen |

## Environment and test data

- Environment: local dev environment (same as Weeks 13-16) — `php artisan serve`
  behind Caddy HTTPS, Flutter Web via `flutter run -d chrome`, MySQL via XAMPP.
- Test data: the same fictional seeded accounts and sample activities/
  submissions used throughout this course project. No real personal data,
  no production environment, consistent with the module's explicit
  requirement.

## Acceptance criteria (decided before testing, not after)

A scenario is **accepted** if:
1. The user can complete the task using only the Flutter Web interface (no
   direct API calls needed).
2. The system's response (success or error) is clear enough that the user
   understands what happened without developer explanation.
3. The outcome matches what the business rule requires (e.g., a rejected
   submission actually blocks progress; an approved one actually counts).

A scenario is **rejected** (a finding) if any of the above fails. Each
rejected scenario gets a finding record (Topic 2) with a disposition: fixed
and retested, acknowledged as a known limitation, or deferred.

## Decision authority

**Charmagne Jamaica Marcos** is both the UAT facilitator (running each
scenario) and the authorized decision maker for accepting or deferring each
finding, consistent with the role established in the Week 16 workload model
(sole developer, no organizational IT exists for this course project). Each
UAT result record is self-signed/self-acknowledged for that reason, and this
is stated explicitly rather than implied.

## Evidence plan

Each scenario's run is recorded with: role used, exact steps taken, expected
result (written before running it), actual result (screenshot + any error
text), and pass/fail disposition — saved under `docs/week17-evidence/`.
