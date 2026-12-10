# Week 1 Execution Log — RoadReady

| Field | Details |
|---|---|
| Test date | 2026-12-10 |
| Environment | Public hosted deployment; integrated browser on Windows |
| Browser version | Not recorded |
| Viewports | 375 × 812, 320 × 720, and 1280 × 800 |
| Execution style | Exploratory public-page checks with browser/Playwright inspection |
| Data handling | No real account or transaction data entered; temporary synthetic inputs were cleared and never submitted |

## Summary

| Result | Count |
|---|---:|
| Pass | 16 |
| Fail | 1 |
| Blocked | 0 |
| Not Run | 1 |
| Total documented | 18 |

## Executed cases

| Case | Result | Actual result / evidence |
|---|---|---|
| RR-01 | Pass | Landing page title and primary heading were present. |
| RR-02 | Pass | Home, How it works, Sign in, and Create account navigation controls were visible. |
| RR-03 | Pass | Licence bookings, Vehicle records, and Traffic fines service cards were visible. |
| RR-04 | Pass | Selecting How it works loaded the information page; its title and section headings were present. |
| RR-05 | Pass | Selecting Get started opened the registration route. |
| RR-06 | Pass | Selecting I have an account opened the login route. |
| RR-07 | Pass | Registration page showed Full name, Email address, Password, Create account, and Google controls. |
| RR-08 | Pass | Registration password visibility toggled both ways using temporary dummy text; the field was cleared without submitting. |
| RR-09 | Pass | Empty registration submission was blocked by required-field validation; Full name was identified. |
| RR-10 | Pass | Login page showed Email address, Password, Sign in, and Google controls. |
| RR-11 | Pass | Login password visibility toggled both ways using temporary dummy text; the field was cleared without submitting. |
| RR-12 | Pass | Empty sign-in submission was blocked by required-field validation; Email address was identified. |
| RR-13 | Pass | Create an account on the login screen displayed the registration form. |
| RR-14 | Pass | Sign in on the registration screen displayed the login form. |
| RR-16 | Fail | At 375 × 812, the landing page had `scrollWidth` 389 px vs. `clientWidth` 360 px. At 320 × 720, it was 389 px vs. 305 px; the Create account link extended beyond the layout viewport. The auth page had no horizontal overflow at 375 × 812. See DEF-001. |
| RR-17 | Pass | Tab focus was visible through the first six landing-page links in logical order. |
| RR-18 | Pass | Browser rejected a synthetic malformed registration email before a request; temporary synthetic values were cleared. |

RR-15 remains **Not Run**. No account was created, no OAuth flow was completed, and no transaction workflow was submitted.

## Screenshot evidence

- [RR-01 — Desktop landing page](./roadready-evidence/RR-01-homepage-desktop.png)
- [RR-04 — How it works page](./roadready-evidence/RR-04-how-it-works.png)
- [RR-07 — Registration form](./roadready-evidence/RR-07-registration-form.png)
- [RR-10 — Sign-in form](./roadready-evidence/RR-10-sign-in-form.png)
- [RR-16 — Mobile landing-page overflow at 320 × 720](./roadready-evidence/RR-16-mobile-overflow-320.png)
- [RR-16 — Auth page mobile reference at 375 × 812](./roadready-evidence/RR-16-auth-mobile-reference.png)
- [RR-17 — Visible keyboard focus](./roadready-evidence/RR-17-keyboard-focus.png)

## Follow-up

- Record browser version on the next run.
- The mobile landing-page overflow is logged as DEF-001 and needs follow-up by the site owner.
- Only test account flows if the application owner provides an approved test account and non-production environment.
- Do not use real licence, vehicle, payment, or identity information.
