# Week 17 — UAT Result Record

**Project 20: Community Service Hours Tracker**
**Conducted by:** Charmagne Jamaica Marcos (facilitator and sole authorized decision maker, per the UAT plan)
**Date:** 2026-12-02
**Environment:** Local dev — `php artisan serve` behind Caddy HTTPS, Flutter Web (`flutter run -d chrome`), MySQL via XAMPP. Fictional seeded test data only (`student1@example.test`, `supervisor@example.test`, `coordinator@example.test`, `adviser@example.test`).

## Results

| ID | Scenario | Role | Expected result | Actual result | Disposition |
| --- | --- | --- | --- | --- | --- |
| UAT-1 | Register activity + submit hours | Student | Student completes both actions and sees the submission reflected in progress | Activity registered (ID 5), hours submitted (submission ID 7), dashboard "Pending" updated from 4.5 → 9.5 hours immediately | **ACCEPTED** |
| UAT-2 | Invalid hours submission | Student | Clear rejection, no crash | Entering 15 hours (over the 12-hour cap) returned: "Hours must be greater than 0 and at most 12." | **ACCEPTED** |
| UAT-3 | Verify a submission | Supervisor | Supervisor sees queue, can verify | Verification Queue showed submission #7 with full context (student, activity, hours, date, evidence note); "Submission verified" confirmation shown | **ACCEPTED** |
| UAT-4 | Approve a verified submission | Coordinator | Coordinator can approve, student's progress updates | Approved successfully | **ACCEPTED** |
| UAT-5 | View failed-notifications queue | Coordinator | Screen displays clearly whether or not there are items | "Manual Review Queue" showed a clear empty state: "Nothing needs manual action right now." | **ACCEPTED** |
| UAT-6 | Read-only access check | Adviser | No edit/approve controls visible anywhere | Nav showed only Dashboard, Summary, Account — no Approval/Verification/Register/Submit options. Progress Summary showed per-student overview with overdue flagging | **ACCEPTED** |
| UAT-7 | Logged-out access blocked | All roles | Logged-out user cannot reach any authenticated screen | Logging out and attempting to return redirected cleanly to the sign-in page | **ACCEPTED** |

**All 7 scenarios accepted. 0 scenarios rejected.**

## Findings (not blocking, logged for completeness)

### Finding UAT-F1 — Activity ID must be manually remembered and retyped

**Severity:** Minor (usability, not a defect)

**Observation:** After registering an activity, the student is shown the new
activity's ID in a success message ("Your activity ID is 5. Use it on the
Submit hours screen.") but must manually remember and retype that number on
the next screen — there is no dropdown or pre-fill linking the two screens.

**Impact:** Low — the message is clear, and the workflow still completes
correctly in both the normal and invalid-input scenarios tested (UAT-1,
UAT-2). This did not block or confuse the test, but is friction a first-time
real user might experience.

**Disposition:** **Acknowledged as a known limitation**, deferred — not fixed
in this round. Rationale: fixing this would mean either (a) auto-navigating
the student to the Submit Hours screen with the ID pre-filled, or (b)
replacing the manual ID field with a dropdown of the student's own
activities. Both are reasonable UI improvements but are a scope addition,
not a defect in the validated bounded workflow, and the decision to defer
rather than implement under time pressure is itself documented here rather
than silently fixed or silently ignored.

**Suggested future improvement:** Pre-fill or auto-navigate after activity
registration, or add an activity picker (dropdown) on the Submit Hours
screen populated from the student's own registered activities.

## Summary

All in-scope UAT scenarios across all 4 roles were accepted. The one
logged finding is a minor usability friction point, explicitly
acknowledged and deferred rather than silently dropped, consistent with
the module's requirement to document findings and dispositions rather than
only report successes.
