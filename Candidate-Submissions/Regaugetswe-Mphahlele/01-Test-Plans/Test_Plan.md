# Manual Test Plan

- **Project:** Regaugetswe Mphahlele Portfolio
- **Test build:** Local Vite server at `http://127.0.0.1:3000/`
- **Run date:** 4 December 2026
- **Status:** Executed; three cases blocked by browser-tool limitations

## Goal and scope

Check primary portfolio navigation, theme persistence, mobile menu, contact-form validation, and visible assets. Testing is limited to the local build; production behavior and third-party services are not verified.

## Approach

Manual functional checks cover positive and negative user actions. Responsive and visual checks use desktop and mobile viewports. QA prepares scope, acceptance criteria, and defect records; QC executes cases and records observed results. The workflow follows STLC activities within the development and pre-release parts of the SDLC.

## Environment

- Tested viewports: 1366 × 768, 768 × 1024, 390 × 844
- Additional narrow-width check: 311px
- Browser: Integrated Chromium
- Test data: Fictional; no valid contact form was sent

## Entry and completion

Start when the local site is reachable. Close this execution when each case has a recorded result and observed defects have reproducible steps. Retesting and regression checks remain follow-up work after fixes; no fixes were made during this run. A case not run is marked **Not Run**, not passed.

## Execution summary

| Total | Passed | Failed | Blocked | Not Run |
|---:|---:|---:|---:|---:|
| 18 | 11 | 4 | 3 | 0 |

The failed checks found unavailable local assets. A narrow-width overflow was also observed at 311px and logged separately. Contact-service success and failure were tested with mocked responses; no real message was sent. See [Defect_Log.md](../04-Bug-Reports/Defect_Log.md).
