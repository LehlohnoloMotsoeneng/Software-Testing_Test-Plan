# Week 2 Execution Log — RoadReady

| Field | Details |
|---|---|
| Date | 2026-12-10 |
| Purpose | Recheck the previously reported responsive defect |
| Build under test | Current public deployment; no fix/build supplied |
| Environment | Integrated browser on Windows |
| Data handling | No credentials or transaction data used |

## Week 2 retest observations

| Observation | Viewport | Expected | Actual | Result |
|---|---|---|---|---|
| Recheck RR-16 | 375 × 812 | No horizontal overflow | `scrollWidth` 389 px; `clientWidth` 360 px; Create account link right edge at x=389 px | **Fail — reproduced** |
| Recheck RR-16 | 320 × 720 | No horizontal overflow | `scrollWidth` 389 px; `clientWidth` 305 px; Create account link right edge at x=389 px | **Fail — reproduced** |

The [mobile screenshot](../02-manual-testing/roadready-evidence/RR-16-mobile-overflow-320.png) is Week 1 visual baseline evidence; it is not a screenshot captured during the Week 2 recheck. These are Week 2 rechecks of DEF-001, not two new defects.

## Historical baseline

The 18-case results (16 Pass, 1 Fail, 1 Not Run) belong to the **Week 1 execution log**. The Week 1 log and test cases are included in the submission ZIP only as baseline context, not as Week 2 deliverables or execution totals.

## Regression status

No fix/build was available, so post-fix regression testing was **Not Run**. Reproducing RR-16 on the current deployment confirms that the defect remains; it does not count as a post-fix regression result.
