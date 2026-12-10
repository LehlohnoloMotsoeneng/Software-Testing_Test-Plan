# CAPACITI Online Register – Manual Testing

**Practical Project 1: Manual Testing.** Manual testing of the CAPACITI Online Register / Management Portal, a web application that candidates and mentors use to manage daily logs, Work From Home (WFH) requests and dashboards.

## Deliverables

| # | Deliverable | Section |
|---|---|---|
| 1 | Test plan | [1. Test Plan](#1-test-plan) |
| 2 | Minimum of 15 test cases | [2. Test Cases](#2-test-cases) |
| 3 | Test execution records | [3. Test Execution Records](#3-test-execution-records) |
| 4 | Initial defect log | [4. Initial Defect Log](#4-initial-defect-log) |

Repository contents: `README.md`, `screenshots/` (Figures 1–20) and `CAPACITI_Manual_Testing_Deliverables.docx`.

---

## 1. Test Plan

### 1.1 Introduction

This test plan describes the manual testing activities performed on the CAPACITI Online Register web application. The purpose is to verify that the main features work as expected, identify defects and ensure users can complete their tasks. Testing focuses on login, Daily Logs, WFH requests, dashboards and navigation.

### 1.2 Objectives

- Verify that users can log in with valid credentials.
- Ensure that invalid login attempts are rejected.
- Test the creation and viewing of Daily Logs.
- Verify that users can attach files to Daily Logs.
- Test the submission of WFH requests.
- Verify that mentors can review and approve WFH requests.
- Check that the application displays appropriate validation messages.
- Verify that the candidate and mentor dashboards load correctly.
- Identify and document any defects found.

### 1.3 Scope

| Feature | Testing description |
|---|---|
| Login | Successful and unsuccessful login attempts |
| Login validation | Required fields cannot be left empty |
| Daily Logs | Create, save and view Daily Logs |
| File attachments | Attach files to Daily Logs |
| WFH requests | Submit Work From Home requests |
| Mentor approval | Mentors review and approve requests |
| WFH history | Previous requests and statuses are displayed |
| Form validation | Missing information and invalid dates |
| Dashboard | Candidate and mentor dashboards display correctly |
| Navigation | Navigation between application pages |

**Out of scope:** attendance functionality, performance and load testing, security penetration testing, third-party integration testing.

### 1.4 Testing Approach

Manual testing through the user interface, comparing actual results with expected results.

- **Positive testing:** valid input to confirm expected behaviour (e.g. valid login, saving a Daily Log, approving a WFH request).
- **Negative testing:** invalid or incomplete input to confirm errors are handled (e.g. wrong password, empty form, missing reason, past date).

### 1.5 Test Environment

| Item | Description |
|---|---|
| Application | CAPACITI Online Register / Management Portal |
| Method | Manual testing |
| Browser | Microsoft Edge |
| Environment | Local (`localhost:8443`) |
| User roles | Candidate and Mentor |
| Evidence | Screenshots captured during testing |

### 1.6 Entry Criteria

- The application is running and accessible.
- The tester has candidate and mentor accounts.
- The required features are available.
- Test data is available.

### 1.7 Exit Criteria

- At least 15 test cases executed.
- Test results documented.
- Screenshots captured as evidence.
- Defects recorded.
- Test execution summary prepared.

---

## 2. Test Cases

| ID | Test case | Type | Role | Preconditions | Test data | Steps | Expected result |
|---|---|---|---|---|---|---|---|
| TC-01 | Login with valid credentials | Positive | Candidate | Candidate account exists; login page open | Email: anda@capaciti.org.za; valid password | 1. Enter a valid email address and password.<br>2. Click **Sign in**. | User is logged in and the candidate dashboard is displayed. |
| TC-02 | Login with valid email and incorrect password | Negative | Candidate | Login page open | Email: anda@capaciti.org.za; password: 12345678 (incorrect) | 1. Enter a valid email and an incorrect password.<br>2. Click **Sign in**. | Login is rejected and an error message is displayed. |
| TC-03 | Login with an incorrect email address | Negative | Unknown user | Login page open | Email: Sibuso@capaciti.org.za; password: 12345678 | 1. Enter an incorrect email and a password.<br>2. Click **Sign in**. | Login is rejected and an error message is displayed. |
| TC-04 | Submit an empty login form | Negative | Any user | Login page open | Email and password empty | 1. Leave both fields empty.<br>2. Click **Sign in**. | Form is not submitted; a required-field message is displayed. |
| TC-05 | Login with the password left empty | Negative | Mentor | Login page open | Email: mahle@capaciti.org.za; password empty | 1. Enter an email address only.<br>2. Click **Sign in**. | Form is not submitted; a required-field message is shown on the password field. |
| TC-06 | Create and save a Daily Log | Positive | Candidate | Candidate logged in | Title: Software QA Quiz; description: Software QA fundamentals | 1. Open **Daily Logs**.<br>2. Click **New Log**.<br>3. Enter the log details and save. | Log is saved, a confirmation is shown and the log appears under today's logs. |
| TC-07 | View previous Daily Logs | Positive | Candidate | Candidate logged in; earlier logs exist | Logs dated 29 Oct and 05 Nov 2026 | 1. Open **Daily Logs**.<br>2. Click **View All Daily Logs**.<br>3. Scroll through the logs. | Earlier logs are listed by date with details and attachments. |
| TC-08 | Attach a file to a Daily Log | Positive | Candidate | Candidate logged in; a Daily Log exists | File: pic4.jfif | 1. Open **Daily Logs**.<br>2. Click **Add attachment** on a log.<br>3. Select a file and confirm. | File is attached and listed under the log's attachments. |
| TC-09 | Submit a WFH request and approve it as a mentor | Positive | Candidate and Mentor | Candidate and mentor accounts exist; candidate assigned to mentor | Date: 2026-12-02; reason: work from home day in advance | 1. As a candidate, open **WFH Requests** and submit a new request.<br>2. Log in as the mentor and open **WFH Requests**.<br>3. Open the pending request and click **Approve**. | Request is submitted as Pending; after approval its status is Approved. |
| TC-10 | View WFH request history and statuses | Positive | Candidate | Candidate logged in; earlier requests exist | Requests for 2026-10-28, 2026-10-29 and 2026-12-02 | 1. Open **WFH Requests**.<br>2. Expand **Previous Requests**.<br>3. Review the listed requests. | Current and previous requests are shown with their statuses. |
| TC-11 | Submit a WFH request without a reason | Negative | Candidate | Candidate logged in | Date: 2026/12/02; reason empty | 1. Open **WFH Requests** and click **New WFH Request**.<br>2. Leave **Reason** empty.<br>3. Click **Submit**. | Request is not submitted; a required-field message is displayed. |
| TC-12 | Submit a WFH request with an invalid (past) date | Negative | Candidate | Candidate logged in | Date: 2025/12/02; reason: not fit for the office | 1. Open the **New WFH Request** form.<br>2. Enter a past date and a reason.<br>3. Click **Submit**. | Request is not submitted; a date validation message is displayed. |
| TC-13 | Mentor dashboard loads correctly | Positive | Mentor | Mentor account exists | Mentor: Mahle | 1. Log in as the mentor.<br>2. Review the dashboard. | Dashboard loads and shows pending WFH requests and assigned cohorts. |
| TC-14 | Navigate between application pages | Positive | Candidate | Candidate logged in | Sidebar links: WFH Requests, Daily Logs, Dashboard | 1. Click **WFH Requests**.<br>2. Click **Daily Logs**.<br>3. Click **Dashboard**. | Each link opens the correct page and the active menu item is highlighted. |
| TC-15 | Log out and return to the landing page | Positive | Candidate | Candidate logged in | Logged-in session | 1. Click **Log out**. | Session ends and the portal landing page is displayed. |

**Coverage:** 15 test cases: 9 positive and 6 negative, across login, Daily Logs, WFH requests, mentor approval, dashboards and navigation.

---

## 3. Test Execution Records

**Executed:** 1 December 2026 · **Browser:** Microsoft Edge · **Environment:** local (`localhost:8443`)

### 3.1 Execution Summary

| ID | Test case | Result |
|---|---|---|
| TC-01 | Login with valid credentials | Pass |
| TC-02 | Login with valid email and incorrect password | Pass |
| TC-03 | Login with an incorrect email address | Pass |
| TC-04 | Submit an empty login form | Pass |
| TC-05 | Login with the password left empty | Pass |
| TC-06 | Create and save a Daily Log | Pass |
| TC-07 | View previous Daily Logs | Pass |
| TC-08 | Attach a file to a Daily Log | Pass |
| TC-09 | Submit a WFH request and approve it as a mentor | Pass |
| TC-10 | View WFH request history and statuses | Pass |
| TC-11 | Submit a WFH request without a reason | Pass |
| TC-12 | Submit a WFH request with an invalid (past) date | Pass |
| TC-13 | Mentor dashboard loads correctly | Pass |
| TC-14 | Navigate between application pages | Pass |
| TC-15 | Log out and return to the landing page | Pass |

**Totals:** 15 executed · 15 passed · 0 failed. Two observations were logged as defects (see section 4).

### 3.2 Execution Details and Evidence

#### TC-01: Login with valid credentials

- **Expected:** User is logged in and the candidate dashboard is displayed.
- **Actual:** Login succeeded; dashboard showed attendance, work location, ticket logs and reports.
- **Result:** Pass

![Figure 1: Login page with valid candidate credentials entered.](screenshots/fig01_tc01_login_valid_credentials.png)

*Figure 1: Login page with valid candidate credentials entered.*

![Figure 2: Candidate dashboard displayed after successful login.](screenshots/fig02_tc01_candidate_dashboard.png)

*Figure 2: Candidate dashboard displayed after successful login.*

#### TC-02: Login with valid email and incorrect password

- **Expected:** Login is rejected and an error message is displayed.
- **Actual:** "Authentication failed" was displayed; user stayed on the login page.
- **Result:** Pass

![Figure 3: "Authentication failed" shown for an incorrect password.](screenshots/fig03_tc02_login_wrong_password.png)

*Figure 3: "Authentication failed" shown for an incorrect password.*

#### TC-03: Login with an incorrect email address

- **Expected:** Login is rejected and an error message is displayed.
- **Actual:** "Authentication failed" was displayed; user stayed on the login page.
- **Result:** Pass

![Figure 4: "Authentication failed" shown for an incorrect email address.](screenshots/fig04_tc03_login_wrong_email.png)

*Figure 4: "Authentication failed" shown for an incorrect email address.*

#### TC-04: Submit an empty login form

- **Expected:** Form is not submitted; a required-field message is displayed.
- **Actual:** Form was not submitted; "Please fill out this field." appeared on the Password field (see DEF-01).
- **Result:** Pass

![Figure 5: Required-field message shown when the login form is submitted empty.](screenshots/fig05_tc04_login_empty_form.png)

*Figure 5: Required-field message shown when the login form is submitted empty.*

#### TC-05: Login with the password left empty

- **Expected:** Form is not submitted; a required-field message is shown on the password field.
- **Actual:** Form was not submitted; "Please fill out this field." appeared on the Password field.
- **Result:** Pass

![Figure 6: Required-field message shown when the password is left empty.](screenshots/fig06_tc05_login_empty_password.png)

*Figure 6: Required-field message shown when the password is left empty.*

#### TC-06: Create and save a Daily Log

- **Expected:** Log is saved, a confirmation is shown and the log appears under today's logs.
- **Actual:** "Your daily log has been saved." was displayed; log appeared under "Today — 1 log".
- **Result:** Pass

![Figure 7: Confirmation message after saving a Daily Log.](screenshots/fig07_tc06_dailylog_saved.png)

*Figure 7: Confirmation message after saving a Daily Log.*

#### TC-07: View previous Daily Logs

- **Expected:** Earlier logs are listed by date with details and attachments.
- **Actual:** Earlier logs were listed by date with start/end times, task progress and attachments.
- **Result:** Pass

![Figure 8: Previous Daily Logs listed under View All Daily Logs.](screenshots/fig08_tc07_dailylog_history.png)

*Figure 8: Previous Daily Logs listed under View All Daily Logs.*

#### TC-08: Attach a file to a Daily Log

- **Expected:** File is attached and listed under the log's attachments.
- **Actual:** "pic4.jfif was attached to the daily log." was displayed; file listed next to QUIZ 1.png.
- **Result:** Pass

![Figure 9: Confirmation that pic4.jfif was attached to the Daily Log.](screenshots/fig09_tc08_dailylog_attachment.png)

*Figure 9: Confirmation that pic4.jfif was attached to the Daily Log.*

#### TC-09: Submit a WFH request and approve it as a mentor

- **Expected:** Request is submitted as Pending; after approval its status is Approved.
- **Actual:** Candidate saw "WFH request submitted!" (Pending). Mentor approved it; status changed to Approved and the pending count dropped from 5 to 4.
- **Result:** Pass

![Figure 10: Candidate view after submitting a WFH request (status Pending).](screenshots/fig10_tc09_wfh_submitted.png)

*Figure 10: Candidate view after submitting a WFH request (status Pending).*

![Figure 11: Mentor view of the pending request with Approve and Decline options.](screenshots/fig11_tc09_wfh_mentor_review.png)

*Figure 11: Mentor view of the pending request with Approve and Decline options.*

![Figure 12: The request shown as Approved after mentor approval.](screenshots/fig12_tc09_wfh_approved.png)

*Figure 12: The request shown as Approved after mentor approval.*

#### TC-10: View WFH request history and statuses

- **Expected:** Current and previous requests are shown with their statuses.
- **Actual:** Pending request listed under Current / Upcoming; approved requests under Previous Requests, with dates, reasons and supporting documents.
- **Result:** Pass

![Figure 13: WFH history showing current and previous requests with their statuses.](screenshots/fig13_tc10_wfh_history.png)

*Figure 13: WFH history showing current and previous requests with their statuses.*

#### TC-11: Submit a WFH request without a reason

- **Expected:** Request is not submitted; a required-field message is displayed.
- **Actual:** Request was not submitted; "Please fill out this field." appeared on the Reason field.
- **Result:** Pass

![Figure 14: Required-field message shown when the reason is left empty.](screenshots/fig14_tc11_wfh_missing_reason.png)

*Figure 14: Required-field message shown when the reason is left empty.*

#### TC-12: Submit a WFH request with an invalid (past) date

- **Expected:** Request is not submitted; a date validation message is displayed.
- **Actual:** Request was not submitted; "Value must be 2026/12/01 or later." was displayed.
- **Result:** Pass

![Figure 15: Date validation message shown for a past request date.](screenshots/fig15_tc12_wfh_past_date.png)

*Figure 15: Date validation message shown for a past request date.*

#### TC-13: Mentor dashboard loads correctly

- **Expected:** Dashboard loads and shows pending WFH requests and assigned cohorts.
- **Actual:** Dashboard showed 4 pending WFH requests, 0 approved WFH today and cohort Demand 1 (DMD216, 6 candidates).
- **Result:** Pass

![Figure 16: Mentor dashboard.](screenshots/fig16_tc13_mentor_dashboard.png)

*Figure 16: Mentor dashboard.*

#### TC-14: Navigate between application pages

- **Expected:** Each link opens the correct page and the active menu item is highlighted.
- **Actual:** Each page loaded correctly and the active sidebar item was highlighted.
- **Result:** Pass

![Figure 17: WFH Requests page (a "Quick check-in" prompt is visible at the bottom right).](screenshots/fig17_tc14_nav_wfh_requests.png)

*Figure 17: WFH Requests page (a "Quick check-in" prompt is visible at the bottom right).*

![Figure 18: Daily Logs page.](screenshots/fig18_tc14_nav_daily_logs.png)

*Figure 18: Daily Logs page.*

![Figure 19: Candidate dashboard.](screenshots/fig19_tc14_nav_dashboard.png)

*Figure 19: Candidate dashboard.*

#### TC-15: Log out and return to the landing page

- **Expected:** Session ends and the portal landing page is displayed.
- **Actual:** CAPACITI Management Portal landing page displayed with Get Started buttons.
- **Result:** Pass

![Figure 20: Portal landing page after logging out.](screenshots/fig20_tc15_landing_page.png)

*Figure 20: Portal landing page after logging out.*

---

## 4. Initial Defect Log

| ID | Summary | Related test | Severity | Status | Evidence |
|---|---|---|---|---|---|
| DEF-01 | Empty Email field is not flagged when the login form is submitted empty | TC-04 | Low | Open (to be confirmed) | Figure 5 |
| DEF-02 | Past-dated WFH requests remain Pending and listed as current/upcoming | TC-09, TC-10 | Low | Open (to be confirmed) | Figures 10, 11, 13 |

### DEF-01: Empty Email field is not flagged on an empty login form

- **Related test:** TC-04
- **Steps to reproduce:** open the login page, leave Email and Password empty, click **Sign in**.
- **Expected:** the empty required field(s) are flagged, starting with Email.
- **Actual:** "Please fill out this field." appears on the Password field only; the Email field is not flagged. When Email is filled in and Password is empty (TC-05), the Password field is flagged as expected.
- **Severity:** Low (validation inconsistency; login is still blocked).
- **Evidence:** Figure 5.

### DEF-02: Past-dated WFH requests remain Pending and listed as current/upcoming

- **Related tests:** TC-09, TC-10
- **Steps to reproduce:** as a candidate, open **WFH Requests** and look at the request for 2026-10-29; as the mentor, open **WFH Requests** and look at the pending list.
- **Expected:** requests whose requested date has passed are expired, moved to previous requests, or clearly marked as expired.
- **Actual:** on 2026-12-01 the request for 2026-10-29 is still Pending and shown under "Current / Upcoming Requests" for the candidate, and several October/November requests are still in the mentor's pending list.
- **Severity:** Low (may be intended behaviour; confirm with the product owner).
- **Evidence:** Figures 10, 11 and 13.

---

## Deliverables Status

- [x] Test plan
- [x] Minimum of 15 test cases
- [x] Test execution records with screenshot evidence
- [x] Initial defect log
