# Defect Report — DEF-001

| Field | Details |
|---|---|
| Title | Landing page header overflows on narrow mobile viewports |
| Application | RoadReady Traffic Services Online |
| Status | New / Open |
| Type | Responsive UI / usability |
| Reproducibility | Reproduced at two viewport sizes |
| Severity | Medium — provisional |
| Priority | P2 — provisional |
| Detected | 2026-12-10 |
| Related test case | RR-16 |

Severity describes the impact on users; priority describes how soon the owner should address the issue. The Medium/P2 classification is a suggestion because no project-specific rubric or triage owner was provided.

## Preconditions

- Open the public RoadReady landing page.
- Use a narrow viewport.

## Steps to reproduce

1. Set the viewport to 375 × 812.
2. Observe the page width and header navigation.
3. Repeat at 320 × 720.

## Expected result

The page fits the viewport without horizontal overflow, and header actions remain within the visible layout.

## Actual result

- At 375 × 812, document `scrollWidth` was 389 px and `clientWidth` was 360 px.
- At 320 × 720, document `scrollWidth` was 389 px and `clientWidth` was 305 px.
- At 320 × 720, the Create account link extended to x=389, 84 px beyond the layout viewport.
- The authentication page did not show horizontal overflow at 375 × 812.

## User impact

Mobile users may need to scroll horizontally to reach the Create account action. The issue is limited to the public landing page in the tested viewports; signed-in workflows were not assessed.

## Evidence

- [Screenshot: landing page at 320 × 720](../02-manual-testing/roadready-evidence/RR-16-mobile-overflow-320.png)
- [Execution log](../02-manual-testing/roadready-week-1-execution-log.md)

## Defect lifecycle

Current state: **New / Open**, awaiting owner triage.

Suggested lifecycle: New → Triaged → In Progress → Fixed → Retest → Closed. If the issue cannot be reproduced after a proposed fix, record the retest evidence before closing; reopen if it persists.

## Root cause

Unknown. This report records browser-observed behavior only; it does not identify a code or CSS cause.
