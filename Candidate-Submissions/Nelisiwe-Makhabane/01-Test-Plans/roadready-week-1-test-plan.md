# Week 1 Test Plan — RoadReady

| Field | Details |
|---|---|
| Application | RoadReady Traffic Services Online |
| Test target | `https://road-ready-traffic-services.vercel.app/` |
| Date started | 2026-12-10 |
| Status | In progress |
| Approach | Public-page exploratory testing with browser/Playwright inspection |

## Objective

Practice foundational manual testing by checking RoadReady's public landing page, information page, navigation, and unauthenticated sign-in and registration screens.

## Scope

- Landing page title, primary content, navigation, and service overview.
- “How it works” page navigation and visible section headings.
- Sign-in and registration routes and their visible controls.
- Safe client-side validation and basic responsive/keyboard checks, when run without personal data.

## Out of scope

- Creating or accessing an account, OAuth completion, or use of real personal information.
- Licence bookings, vehicle registration, fines lookup/payment, or any government-service transaction.
- Backend, security, performance, and broad cross-browser testing.

## Test approach

1. Use only public pages and record observed behavior.
2. Do not enter or submit personal, financial, licence, vehicle, or account information.
3. Use empty-form checks only if the browser blocks submission before any request; otherwise do not submit.
4. Do not complete Google sign-in or test a transaction.
5. Mark unverified behavior `Not Run`; do not infer a pass from a link or button being present.
6. Record defects only when actual behavior differs from an expected result, and avoid guessing at root cause.

## Environment and limitations

- Environment: public hosted deployment, accessed in the integrated browser on Windows.
- Browser version and viewport: not recorded.
- No test account, staging environment, or approved transaction test data was provided.
- Current checks are limited to public UI and route behavior; no authenticated service behavior has been verified.

## Entry criteria

- Public landing page is reachable.
- Testing can proceed without supplying or submitting real identity or transaction data.

## Exit criteria

- At least 15 test cases are documented and each is marked Pass, Fail, Blocked, or Not Run.
- Executed cases include actual results; any observed defects have a corresponding defect-log entry.
- Risks and untested account/transaction flows are clearly stated.

## Known risks

- The application describes services involving licences, vehicles, and fines; these may involve sensitive data or real-world transactions.
- Authentication and all signed-in workflows remain unverified.
- This single-browser walkthrough does not establish that the site is defect-free.
