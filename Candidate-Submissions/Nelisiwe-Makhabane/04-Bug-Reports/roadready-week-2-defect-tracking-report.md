# Week 2 Defect Tracking Report — RoadReady

**Test date:** 2026-12-10  
**Source:** Week 1 public-page execution and responsive retest  
**Environment:** Public hosted deployment; integrated browser on Windows

## Defect summary

| ID | Classification | Severity | Priority | Reproducibility | Status |
|---|---|---|---|---|---|
| DEF-001 | Responsive UI / usability | Medium (provisional) | P2 (provisional) | Reproduced at 375 × 812 and 320 × 720 | New / Open |

Severity and priority are provisional because the application owner has not supplied a triage rubric. See the [full defect report](./roadready-defect-report-DEF-001.md).

## Bug classification

- **Impact area:** Mobile layout and navigation.
- **Severity rationale:** The Create account action extends beyond the layout viewport, but the observation does not establish that the wider site or its services are unavailable.
- **Priority rationale:** A primary entry point is affected on narrow screens; a normal-priority fix is suggested, subject to owner review.
- **Root cause:** Unknown; no source code for the RoadReady site was changed or inspected.
- **Data/security impact:** None observed. No personal or transaction data was used.

## Lifecycle tracking

| Lifecycle stage | Status |
|---|---|
| Identified | Complete — reproduced at two viewports |
| Documented | Complete — DEF-001 report created |
| Triaged / assigned | Pending application owner |
| Fixed | Pending |
| Retested after fix | Not run — no fix/build supplied |
| Closed | Pending successful retest and owner acceptance |

## Current QA counts

The associated 18-case suite records 16 Pass, 1 Fail (RR-16), and 1 Not Run (RR-15). The unrun case is Google sign-in; authenticated and transaction workflows were outside the safe test scope.
