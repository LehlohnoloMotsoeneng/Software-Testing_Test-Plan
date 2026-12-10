# Week 1 QA Submission Summary — RoadReady

| Field | Details |
|---|---|
| Application under test | RoadReady Traffic Services Online |
| Test date | 2026-12-10 |
| Test target | `https://road-ready-traffic-services.vercel.app/` |
| Evidence status | Public-site Week 1 checks completed; authenticated workflows remain untested |

## Learning evidence

- **QA vs. QC:** QA focuses on preventing defects through the process; QC checks the product. Testing is part of QC.
- **SDLC vs. STLC:** SDLC covers the full product lifecycle; STLC is the structured testing work within it.
- **Functional testing:** Verified public navigation, page content, auth-mode switching, and form validation behavior.
- **Non-functional testing:** Checked keyboard focus and mobile layout; the landing page showed horizontal overflow at small widths.
- **Negative testing:** Verified that empty auth forms and a malformed email are blocked by browser validation without submitting account data.
- **Test documentation:** Recorded steps, expected and actual results, statuses, limitations, and a reproducible defect report.

## Results

- 18 test cases documented.
- 16 passed, 1 failed, and 1 was not run.
- **DEF-001:** The landing page overflows horizontally at 375 × 812 and 320 × 720; the Create account link extends beyond the layout viewport.
- No real personal, licence, vehicle, or transaction data was submitted.
- Google sign-in and authenticated or transaction workflows remain untested because no approved test account or safe test environment was provided.

## Submission files

- [Test plan](./roadready-week-1-test-plan.md)
- [Test cases](../03-test-cases/roadready-week-1-test-cases.md)
- [Execution log](../02-manual-testing/roadready-week-1-execution-log.md)
- [Defect log](../02-manual-testing/roadready-week-1-defect-log.md)
- Screenshot evidence is included in `02-manual-testing/roadready-evidence/` and in the submission ZIP.

## Reflection

This exercise showed me why expected results and actual results need to be recorded separately. I used negative tests for empty and malformed form inputs, and a responsive check found a reproducible layout issue. I left authentication and real traffic-service transactions untested rather than using personal data or making assumptions about their behavior.
