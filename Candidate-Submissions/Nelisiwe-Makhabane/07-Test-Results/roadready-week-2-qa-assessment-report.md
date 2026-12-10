# Week 2 QA Assessment Report — RoadReady

| Field | Details |
|---|---|
| Application | RoadReady Traffic Services Online |
| Assessment date | 2026-12-10 |
| Scope | Public landing page, information page, navigation, and unauthenticated auth UI |
| Environment | Public hosted deployment; integrated browser on Windows |
| Overall assessment | Limited public-surface assessment; full-service readiness not determined |

## Executive summary

Eighteen browser test cases were documented and executed to the extent safe without a test account or service-owner approval. Sixteen passed, one failed, and one was not run. The failed case found reproducible horizontal overflow on the public landing page at narrow mobile widths. Google sign-in was not completed; authenticated and traffic-service workflows were not tested.

## Assessment by area

| Area | Assessment |
|---|---|
| Public landing content and navigation | Core content and selected routes behaved as expected in the tested browser. |
| Sign-in and registration UI | Forms, mode switching, password visibility, and client-side invalid/empty input checks behaved as observed. This does not verify successful authentication. |
| Responsive behavior | **Issue found:** DEF-001, horizontal overflow on the landing page at 375 × 812 and 320 × 720. |
| Keyboard focus | Visible focus was observed through the initial landing-page links in logical order. |
| Google authentication | Not run to completion; no approved test identity was available. |
| Bookings, vehicle records, and fines | Not tested; no test environment or synthetic service data was provided. |
| Unit/integration testing | Not performed; RoadReady source code and a test environment were not provided. |

## Defect classification and lifecycle

DEF-001 is classified as a responsive UI/usability issue. Suggested severity is Medium and priority P2, both provisional pending owner triage. It is currently New/Open. The root cause is unknown. The [defect tracking report](../04-Bug-Reports/roadready-week-2-defect-tracking-report.md) and [full bug report](../04-Bug-Reports/roadready-defect-report-DEF-001.md) contain reproduction steps and evidence.

## Regression status

No fix/build was available, so post-fix regression testing was not run. RR-16 was reproduced again before a fix; this confirms the current issue but is not a regression pass. A focused retest suite is in the [Week 2 regression results](./roadready-week-2-regression-results.md).

## QA recommendation

Do not treat this limited public-page assessment as sign-off for the full service. Ask the application owner to review DEF-001, then retest the landing page at narrow viewports after a fix. Before assessing production readiness, obtain an approved test account and safe environment for authentication and service workflows.

## Week 2 concepts applied

- **Test execution and validation:** Compared observed behavior with each case's expected result and recorded Pass, Fail, or Not Run.
- **Defect lifecycle:** Recorded DEF-001 as New/Open; fix, retest, and closure remain pending.
- **Severity vs. priority:** Severity describes user impact; priority describes urgency. Both values are explicitly provisional.
- **Regression testing:** Distinguished reproducing an unfixed issue from testing a new build after a fix.
- **Unit vs. integration testing:** Unit tests isolate a code unit; integration tests check interactions between components/services. Neither was run because no source or test environment was available.
