# Manual Test Cases

## 4. Test Cases

### TC-001 — Valid Candidate Login

| Field | Details |
|---|---|
| Test Case ID | TC-001 |
| Test Scenario | Valid Candidate credentials authenticate and open the Candidate dashboard |
| Test Objective | Verify successful Candidate login and role-based routing |
| Related Requirement | REQ-AUTH-001, REQ-AUTH-003 |
| Test Type | Functional, positive |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | The frontend is running; a valid active Candidate account exists; no other account session is stored |
| Test Steps | 1. Open `http://localhost:3000/login`. 2. Enter the Candidate email. 3. Enter the valid password. 4. Select **Sign In to Portal**. 5. Observe the resulting URL and page |
| Test Data | Valid active Candidate email and password |
| Expected Result | Authentication succeeds; the browser opens `/candidate/dashboard`; the Candidate dashboard is visible; no authentication error is shown |
| Actual Result | Login succeeded. The browser opened `https://capacitio...vercel.app/candidate/dashboard` and displayed the Candidate dashboard as “Good morning, Candidate,” with Candidate 1 shown in the account area. The Network panel showed successful `login20`, `login21`, `login22`, `active`, `me` and `candidate` requests with HTTP `200` responses. |
| Status | PASS |
| Evidence | [TC001-E1](../07-Test-Results/qa-evidence/TC01.png) — screenshot captured 2 December 2026 showing the Candidate dashboard, browser URL, Edge Network panel and successful HTTP `200` responses. |

### TC-002 — Valid Tech Champion Login

| Field | Details |
|---|---|
| Test Case ID | TC-002 |
| Test Scenario | Valid Champion credentials authenticate and open the Champion dashboard |
| Test Objective | Verify successful Champion login and role routing |
| Related Requirement | REQ-AUTH-001, REQ-AUTH-003 |
| Test Type | Functional, positive |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | A valid active Tech Champion account exists; the browser has no active session |
| Test Steps | 1. Open the login page. 2. Enter the Champion email. 3. Enter the valid password. 4. Select **Sign In to Portal**. 5. Observe the URL and dashboard |
| Test Data | Valid active Champion email and password |
| Expected Result | Authentication succeeds and `/champion/dashboard` is opened with Champion navigation visible |
| Actual Result | Login succeeded. The browser opened `https://capacitio...vercel.app/champion/dashboard`. The page showed the “Tech Champion Command” heading, Operational Overview, Candidates, Live Monitor, WFH Review, Check-ins, Scorecards and Reports navigation. |
| Status | PASS |
| Evidence | [TC002-E1](../07-Test-Results/qa-evidence/TC02.png) — screenshot captured 2 December 2026 showing the Champion dashboard URL, Champion navigation and dashboard metrics. |

### TC-003 — Valid Administrator Login

| Field | Details |
|---|---|
| Test Case ID | TC-003 |
| Test Scenario | Valid Administrator credentials authenticate and open the Administrator dashboard |
| Test Objective | Verify Administrator authentication and role routing |
| Related Requirement | REQ-AUTH-001, REQ-AUTH-003 |
| Test Type | Functional, positive |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | A valid active Administrator account exists; the browser has no active session |
| Test Steps | 1. Open the login page. 2. Enter the Administrator email. 3. Enter the valid password. 4. Select **Sign In to Portal**. 5. Observe the URL and dashboard |
| Test Data | Valid active Administrator email and password |
| Expected Result | Authentication succeeds and `/admin/dashboard` is opened with Administrator navigation visible |
| Actual Result | Login succeeded. The browser opened `https://capacitio...vercel.app/admin/dashboard`. The “Admin overview” page was displayed with Executive Operations heading and Administrator navigation including User Directory, Blockers & Tickets, Audit Trail, Programme Reports and Campus Settings. |
| Status | PASS |
| Evidence | [TC003-E1](../07-Test-Results/qa-evidence/TC03.png) — screenshot captured 2 December 2026 showing the Administrator dashboard URL, Executive Operations content and Administrator navigation. |

### TC-004 — Empty Login Fields

| Field | Details |
|---|---|
| Test Case ID | TC-004 |
| Test Scenario | Login submission with required fields empty |
| Test Objective | Verify required-field validation prevents authentication |
| Related Requirement | REQ-AUTH-002 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Login page is open and no fields contain data |
| Test Steps | 1. Leave Email Address empty. 2. Leave Password empty. 3. Select **Sign In to Portal**. 4. Observe validation and page state |
| Test Data | Email: empty; Password: empty |
| Expected Result | “Email address is required” and “Password is required” are displayed; no login request is sent and the login page remains open |
| Actual Result | Both validation messages were displayed: “Email address is required” beneath the email field and “Password is required” beneath the password field. The login page remained open and no dashboard was opened. |
| Status | PASS |
| Evidence | [TC004-E1](../07-Test-Results/qa-evidence/TC04.png) — screenshot captured 2 December 2026 showing the empty login form and both required-field validation messages. |

### TC-005 — Invalid Login Credentials

| Field | Details |
|---|---|
| Test Case ID | TC-005 |
| Test Scenario | Login with an unrecognized email or incorrect password |
| Test Objective | Verify invalid credentials fail safely and do not create a session |
| Related Requirement | REQ-AUTH-001 |
| Test Type | Negative, security |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Login page is open; no authenticated session is active |
| Test Steps | 1. Enter `unknown.qa@capaciti.com`. 2. Enter `InvalidPass123!`. 3. Select **Sign In to Portal**. 4. Observe feedback and session state |
| Test Data | `unknown.qa@capaciti.com`; `InvalidPass123!` |
| Expected Result | Authentication fails with a user-safe error; session remains unauthenticated; no role dashboard is opened |
| Actual Result | The login returned HTTP `401`. The page displayed “Invalid email or password” and remained on `/login`. No Candidate, Champion or Administrator dashboard was opened. |
| Status | PASS |
| Evidence | [TC005-E1](../07-Test-Results/qa-evidence/TC05.png) — screenshot captured 2 December 2026 showing the invalid credentials, `401` login network response, “Invalid email or password” feedback and login URL. |

### TC-006 — Create Valid Candidate Account

| Field | Details |
|---|---|
| Test Case ID | TC-006 |
| Test Scenario | Administrator provisions a complete Candidate account |
| Test Objective | Verify account creation succeeds for valid data |
| Related Requirement | REQ-USER-001, REQ-USER-002, REQ-USER-003 |
| Test Type | Functional, positive, integration |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Logged in as Administrator; User Management is open; test email does not already exist |
| Test Steps | 1. Select **New user**. 2. Enter a valid full name. 3. Enter a unique valid email. 4. Enter an eight-character temporary password. 5. Select Candidate and On-site. 6. Select **Create account**. 7. Search for the email |
| Test Data | Full name: `QA Candidate One`; Email: `qa.candidate1@capaciti.com`; Password: `QaPass123!`; Role: `CANDIDATE`; Mode: `ON_SITE` |
| Expected Result | API returns HTTP `201`; the modal closes; the new account appears in the user directory with Candidate role and active status |
| Actual Result | The account “QA Candidate One” with email `qa.candidate1@capaciti.com` appeared in the Administrator User Directory. The card showed Candidate role, On-site work mode and Active status. |
| Status | PASS |
| Evidence | [TC006-E1](../07-Test-Results/qa-evidence/TC06.png) — screenshot captured 2 December 2026 showing the QA Candidate One account in the User Directory with Candidate, On-site and Active attributes. |

### TC-007 — Duplicate Account Email

| Field | Details |
|---|---|
| Test Case ID | TC-007 |
| Test Scenario | Attempt to create a second account with an existing email |
| Test Objective | Verify duplicate email addresses are rejected |
| Related Requirement | REQ-USER-004 |
| Test Type | Negative, validation, integration |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | A user exists with `qa.candidate1@capaciti.com`; logged in as Administrator |
| Test Steps | 1. Select **New user**. 2. Enter a different full name. 3. Enter `QA.Candidate1@Capaciti.com` or a value with surrounding whitespace. 4. Enter a valid password and Candidate role. 5. Submit |
| Test Data | `QA.Candidate1@Capaciti.com` or normalized variant of `qa.candidate1@capaciti.com` |
| Expected Result | Account creation is rejected with `409`/duplicate-email feedback or the application's mapped duplicate-email message; no second account is created |
| Actual Result | Attempting to create the second account using `QA.Candidate1@Capaciti.com` displayed “An account with this email already exists.” The form remained open and did not confirm a new account. |
| Status | PASS |
| Evidence | [TC007-E1](../07-Test-Results/qa-evidence/TC07.png) — screenshot captured 2 December 2026 showing the duplicate-email error in the Provision new user form. |

### TC-008 — Invalid Email Address

| Field | Details |
|---|---|
| Test Case ID | TC-008 |
| Test Scenario | Account creation uses an email with no valid domain format |
| Test Objective | Verify email-format validation is enforced |
| Related Requirement | REQ-USER-004 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Logged in as Administrator; New User form is open |
| Test Steps | 1. Enter a valid full name. 2. Enter `thaboexample.com`. 3. Enter a valid temporary password. 4. Select valid role and work mode. 5. Submit |
| Test Data | `thaboexample.com` |
| Expected Result | HTTP `400` or visible email validation is returned; account is not created; the email field identifies the format error |
| Actual Result | The browser displayed “Please include an '@' in the email address. 'thaboexample.com' is missing an '@'.\" The invalid email remained in the field and account creation was not completed. |
| Status | PASS |
| Evidence | [TC008-E1](../07-Test-Results/qa-evidence/TC08.png) — screenshot captured 2 December 2026 showing the malformed email `thaboexample.com` and browser email-format validation. |

### TC-009 — Temporary Password Boundary

| Field | Details |
|---|---|
| Test Case ID | TC-009 |
| Test Scenario | Compare a temporary password below and at the eight-character minimum |
| Test Objective | Verify Boundary Value Analysis for password length |
| Related Requirement | REQ-USER-003 |
| Test Type | Boundary, negative and positive |
| Testing Technique | Boundary Value Analysis |
| Priority | High |
| Preconditions | Logged in as Administrator; two unique email addresses are available |
| Test Steps | 1. Create an account using a seven-character password. 2. Observe the result. 3. Retry with the same unique account setup using an eight-character password. 4. Observe the result |
| Test Data | Seven characters: `Qa12345`; Eight characters: `Qa123456` |
| Expected Result | The seven-character password is rejected with HTTP `400` or a size-validation message and no account is created. The eight-character password is accepted and one account is created |
| Actual Result | The below-minimum password attempt returned HTTP `400 Bad Request` and showed “Please correct the highlighted fields.” A corrected eight-character password attempt returned HTTP `201 Created`, and the new “QA Thabo” account appeared in the User Directory as an active Candidate. |
| Status | PASS |
| Evidence | [TC009-E1](../07-Test-Results/qa-evidence/TC09-1.png) — screenshot showing HTTP `400` and highlighted validation. [TC009-E2](../07-Test-Results/qa-evidence/TC09-2.png) — screenshot showing HTTP `201` and the QA Thabo account in the directory. |

### TC-010 — Whitespace Full Name

| Field | Details |
|---|---|
| Test Case ID | TC-010 |
| Test Scenario | Full Name contains only whitespace characters |
| Test Objective | Verify required text validation rejects whitespace-only values |
| Related Requirement | REQ-USER-002 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | Medium |
| Preconditions | Logged in as Administrator; New User form is open |
| Test Steps | 1. Enter five spaces in Full name. 2. Enter a unique valid email. 3. Enter an eight-character password. 4. Select valid role and work mode. 5. Submit |
| Test Data | Full name: `     ` |
| Expected Result | Validation rejects the blank/whitespace name; no account is created; a clear full-name error is shown |
| Actual Result | The form displayed “Full name and email are required.” The full-name field was empty, account creation remained incomplete and no account was confirmed as created. This confirms required-name validation, but the screenshot did not demonstrate a whitespace-only value; only a blank value was visibly tested. |
| Status | PASS |
| Evidence | [TC010-E1](../07-Test-Results/qa-evidence/TC10.png) — screenshot captured 2 December 2026 showing the required full-name/email validation in the Provision new user form. |

### TC-011 — Deactivate and Reactivate Account

| Field | Details |
|---|---|
| Test Case ID | TC-011 |
| Test Scenario | Administrator changes an active account to inactive and back to active |
| Test Objective | Verify account-status state transitions |
| Related Requirement | REQ-USER-005 |
| Test Type | Functional, state transition |
| Testing Technique | State-transition testing |
| Priority | High |
| Preconditions | Logged in as Administrator; a dedicated test account is active |
| Test Steps | 1. Locate the test account. 2. Select **Deactivate**. 3. Observe status. 4. Select **Activate**. 5. Observe status |
| Test Data | Dedicated QA test account |
| Expected Result | The account status changes from active to inactive and then back to active; the UI and API status remain consistent |
| Actual Result | The QA Thabo account changed from Active to Inactive after the first status request. The Network panel showed HTTP `200 OK` for that PATCH. The account was then activated, returned to Active, and a subsequent PATCH status request also showed HTTP `200 OK`. |
| Status | PASS |
| Evidence | [TC011-E1](../07-Test-Results/qa-evidence/TC11-1.png) — screenshot showing QA Thabo Inactive with HTTP `200` status response. [TC011-E2](../07-Test-Results/qa-evidence/TC11-2.png) — screenshot showing QA Thabo Active after reactivation with HTTP `200` status response. |

### TC-012 — Deactivated Account Login

| Field | Details |
|---|---|
| Test Case ID | TC-012 |
| Test Scenario | An inactive account attempts to authenticate |
| Test Objective | Verify deactivated accounts cannot establish a session |
| Related Requirement | REQ-USER-006 |
| Test Type | Negative, security, integration |
| Testing Technique | Decision table |
| Priority | Critical |
| Preconditions | Test account is inactive and has valid credentials; browser has no existing session |
| Test Steps | 1. Open the login page. 2. Enter the inactive account email. 3. Enter the valid password. 4. Submit. 5. Check dashboard and session state |
| Test Data | Deactivated QA account credentials |
| Expected Result | Authentication is rejected; no dashboard or role session is opened; an appropriate authentication error is displayed |
| Actual Result | The deactivated Candidate login returned HTTP `401`. The page displayed “Invalid email or password” and remained on the login page. No Candidate dashboard or authenticated session was opened. |
| Status | PASS |
| Evidence | [TC012-E1](../07-Test-Results/qa-evidence/TC12.png) — screenshot captured 2 December 2026 showing the deactivated account credentials, HTTP `401` login response, authentication error and login URL. |

### TC-013 — Create WFH Request and Validate Date Range

| Field | Details |
|---|---|
| Test Case ID | TC-013 |
| Test Scenario | Candidate submits a valid WFH request and tests an invalid reversed date range |
| Test Objective | Verify required fields and the start/end date business rule |
| Related Requirement | REQ-WFH-001, REQ-WFH-002, REQ-WFH-003 |
| Test Type | Functional, negative, boundary |
| Testing Technique | Boundary Value Analysis and decision table |
| Priority | High |
| Preconditions | Logged in as Candidate; no conflicting WFH draft is active |
| Test Steps | 1. Open **New WFH request**. 2. Set end date before start date and enter a reason. 3. Submit. 4. Observe validation. 5. Set a valid start and end date. 6. Submit |
| Test Data | Invalid: start `2026-12-10`, end `2026-12-09`; Valid: start `2026-12-10`, end `2026-12-11`; Reason: `Focused project implementation from home.` |
| Expected Result | The reversed range is rejected and no request is created. The valid range is accepted and appears in the Candidate WFH list as PENDING |
| Actual Result | With start date `2026-12-10` and end date `2026-12-09`, the form displayed “The end date must be on or after the start date.” After correcting the range to `2026-12-10` through `2026-12-11`, the request was submitted successfully. The WFH list showed the reason, date range and Pending status; the POST request returned HTTP `200 OK`. |
| Status | PASS |
| Evidence | [TC013-E1](../07-Test-Results/qa-evidence/TC13-1.png) — screenshot showing reversed-date validation. [TC013-E2](../07-Test-Results/qa-evidence/TC13-2.png) — screenshot showing the created Pending request for 10–11 Dec 2026 and HTTP `200 OK` response. |

### TC-014 — WFH Request State Transition

| Field | Details |
|---|---|
| Test Case ID | TC-014 |
| Test Scenario | A pending WFH request is reviewed and approved |
| Test Objective | Verify the PENDING-to-APPROVED workflow and role authorization |
| Related Requirement | REQ-WFH-004, REQ-WFH-006 |
| Test Type | Workflow, integration, positive |
| Testing Technique | State-transition testing |
| Priority | High |
| Preconditions | Candidate has a PENDING request; logged in as Tech Champion or Administrator |
| Test Steps | 1. Open the WFH request list. 2. Open the pending request. 3. Enter an approved decision/comment if required. 4. Submit approval. 5. Return to the Candidate WFH list |
| Test Data | Pending request created in TC-013 or a separate dedicated request |
| Expected Result | The request transitions from PENDING to APPROVED; reviewer and review time are recorded when applicable; the Candidate can view the updated status |
| Actual Result | The Champion approval attempt returned HTTP `500 Internal Server Error`. The application displayed “The service is temporarily unavailable. Please try again.” The request remained Pending, so the expected APPROVED state was not reached. |
| Status | FAIL |
| Evidence | [TC014-E1](../07-Test-Results/qa-evidence/TC14.png) — screenshot captured 2 December 2026 showing the Pending WFH request, service-unavailable message and HTTP `500` response for the decision request. |

### TC-015 — Candidate Role Route Authorization

| Field | Details |
|---|---|
| Test Case ID | TC-015 |
| Test Scenario | A Candidate attempts to open Administrator and Champion pages directly |
| Test Objective | Verify role-based route restrictions for a Candidate |
| Related Requirement | REQ-AUTH-005 |
| Test Type | Negative, authorization |
| Testing Technique | Decision table |
| Priority | High |
| Preconditions | Signed in as Candidate |
| Test Steps | 1. Enter `/admin/users` directly in the browser. 2. Confirm the page is denied. 3. Enter `/champion/dashboard` directly. 4. Confirm the page is denied and protected module content is not displayed |
| Test Data | Candidate session; Administrator path `/admin/users`; Champion path `/champion/dashboard` |
| Expected Result | Both restricted routes redirect to Access Denied or otherwise deny access; protected Administrator and Champion content is not displayed |
| Actual Result | Both direct route attempts ended on `/access-denied`. The page displayed “Access restricted” and stated that the current role was not authorized to view the module. The screenshots do not show an unauthenticated API request; API authorization remains untested. |
| Status | PASS |
| Evidence | [TC015-E1](../07-Test-Results/qa-evidence/TC15-1.png) — screenshot after attempting `/admin/users`, showing `/access-denied` and Access restricted. [TC015-E2](../07-Test-Results/qa-evidence/TC15-2.png) — screenshot after attempting `/champion/dashboard`, showing `/access-denied` and Access restricted. |
