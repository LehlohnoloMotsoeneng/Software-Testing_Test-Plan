# Week 1 Test Cases — RoadReady

**Target:** `https://road-ready-traffic-services.vercel.app/`  
**Status key:** Pass = observed behavior met the expected result; Fail = observed behavior did not meet it; Blocked = safe or reliable execution was not possible; Not Run = not yet executed.

Do not use real identity, licence, vehicle, payment, or account data. Positive authentication and transaction cases must remain unrun unless the owner supplies a safe test environment and test data.

| ID | Scenario and steps | Expected result | Initial result |
|---|---|---|---|
| RR-01 | Open `/` and inspect the page title and main heading. | RoadReady landing page loads with its product title and primary heading. | **Pass** — title and heading observed. |
| RR-02 | Inspect the header navigation. | RoadReady home, How it works, Sign in, and Create account controls are visible. | **Pass** — all four observed. |
| RR-03 | Inspect the service overview. | Licence bookings, Vehicle records, and Traffic fines are presented. | **Pass** — all three cards observed. |
| RR-04 | Select **How it works** and inspect the destination. | The information page loads with its title and overview content. | **Pass** — route and headings observed. |
| RR-05 | Return home and select **Get started**. | Registration route opens in register mode. | **Pass** — `/auth?mode=register` opened. |
| RR-06 | Return home and select **I have an account**. | Authentication route opens in login mode. | **Pass** — `/auth?mode=login` opened. |
| RR-07 | Open `/auth?mode=register` and inspect the form. | Full name, email address, password, Create account, and Google controls are visible. | **Pass** — controls observed. |
| RR-08 | On registration, enter temporary dummy text, activate **Show password**, then hide it and clear the field. | Password visibility toggles, the control label updates, and the field is cleared without submitting. | **Pass** — both input types and the hide label changed as expected; field cleared. |
| RR-09 | On registration, leave fields empty and submit. | Required fields are identified and no account request is sent. | **Pass** — native required validation focused Full name and blocked submission. |
| RR-10 | Open `/auth?mode=login` and inspect the form. | Email address, password, Sign in, and Google controls are visible. | **Pass** — controls observed. |
| RR-11 | On sign-in, enter temporary dummy text, activate **Show password**, then hide it and clear the field. | Password visibility toggles, the control label updates, and the field is cleared without submitting. | **Pass** — both input types and the hide label changed as expected; field cleared. |
| RR-12 | On sign-in, leave fields empty and submit. | Required fields are identified and no sign-in request is sent. | **Pass** — native required validation focused Email address and blocked submission. |
| RR-13 | From login, select **Create an account**. | Registration mode opens and shows the registration form. | **Pass** — registration heading and three fields appeared. |
| RR-14 | From registration, select **Sign in**. | Login mode opens and shows the sign-in form. | **Pass** — sign-in heading and two fields appeared. |
| RR-15 | Select **Continue with Google**. | Do not complete authentication; verify only the expected handoff if an approved test identity is available. | **Not Run** |
| RR-16 | View the public landing page and auth pages at 375 × 812, then the landing page at 320 × 720. | Content remains readable and controls usable without horizontal overflow. | **Fail** — landing page `scrollWidth` exceeded `clientWidth` at both sizes; Create account extended beyond the layout viewport. Auth had no overflow at 375 × 812. See DEF-001. |
| RR-17 | From the landing page, press Tab through the header and hero links. | Links receive visible keyboard focus in a logical order. | **Pass** — first six links received visible focus in page order. |
| RR-18 | On registration, enter a synthetic malformed email and submit with a synthetic name. | Browser rejects the email before sending an authentication request. | **Pass** — email type validation focused the invalid field; synthetic values were cleared. |

## Notes

- Passes cover public-page content, route navigation, tab switching, safe client-side validation, and keyboard focus.
- No real credentials were entered, no account was created, and no transaction was attempted. Temporary synthetic inputs were cleared.
- Google sign-in and authenticated workflows remain untested. The mobile landing-page overflow is tracked as DEF-001.
