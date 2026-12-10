# Week 1 Defect Log — RoadReady

## DEF-001 — Landing page overflows on narrow mobile viewports

| Field | Details |
|---|---|
| Status | Open — reproduced at two viewport sizes |
| Severity / priority | To be assessed by the application owner |
| Related case | RR-16 |
| Environment | Public hosted deployment; integrated browser on Windows |

**Steps**

1. Open the RoadReady landing page.
2. Set the viewport to 375 × 812, then 320 × 720.
3. Inspect the document width and the header navigation.

**Expected:** The landing page fits the available width without horizontal overflow, and header actions remain within the viewport.  
**Actual:** At 375 × 812, the document `scrollWidth` was 389 px and `clientWidth` was 360 px. At 320 × 720, `scrollWidth` was 389 px and `clientWidth` was 305 px. At 320 × 720, the Create account link extended to x=389, 84 px beyond the layout viewport. The auth page did not show horizontal overflow at 375 × 812.  
**Impact:** Mobile users may need horizontal scrolling, and the Create account action is partly outside the visible layout.  
**Root cause:** Unknown; no implementation assumptions made.

**Evidence:** [Screenshot at 320 × 720](./roadready-evidence/RR-16-mobile-overflow-320.png); detailed measurements are recorded above.

## Coverage limitation

One responsive UI defect is recorded from the checks completed. Google sign-in, authenticated features, and all booking, vehicle, and fine-related transactions remain untested; this log does not establish that the rest of the application is defect-free.
