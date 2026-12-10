# Test Execution Results and Evidence

## 5. Test Execution Document

All 15 test cases have been executed. TC-014 failed and is awaiting defect resolution and retesting; the unauthenticated API check remains an explicitly documented coverage gap.

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status | Evidence Reference |
|---|---|---|---|---|---|
| TC-001 | Valid Candidate login | Candidate dashboard opens at `/candidate/dashboard` without an authentication error | Login succeeded; the Candidate dashboard and account for Candidate 1 were shown | PASS | [TC001-E1](./qa-evidence/TC01.png) |
| TC-002 | Valid Tech Champion login | Champion dashboard opens at `/champion/dashboard` with Champion navigation | Login succeeded; the Tech Champion Command dashboard and Champion navigation were shown | PASS | [TC002-E1](./qa-evidence/TC02.png) |
| TC-003 | Valid Administrator login | Administrator dashboard opens at `/admin/dashboard` with Administrator navigation | Login succeeded; the Executive Operations Administrator dashboard was shown | PASS | [TC003-E1](./qa-evidence/TC03.png) |
| TC-004 | Empty login fields | Required email and password messages are shown; no login request or session is created | Both required-field messages were shown and the login page remained open | PASS | [TC004-E1](./qa-evidence/TC04.png) |
| TC-005 | Invalid login credentials | Authentication fails safely; no role dashboard or authenticated session is created | Login returned HTTP `401`; the error was displayed and no dashboard was opened | PASS | [TC005-E1](./qa-evidence/TC05.png) |
| TC-006 | Create valid Candidate account | HTTP `201`; account is active and appears in User Management | QA Candidate One appeared with Candidate role, On-site mode and Active status | PASS | [TC006-E1](./qa-evidence/TC06.png) |
| TC-007 | Duplicate account email | Duplicate creation is rejected and no additional account is created | The duplicate-email error was displayed and no second account was confirmed | PASS | [TC007-E1](./qa-evidence/TC07.png) |
| TC-008 | Invalid account email | HTTP `400` or email field validation; account is not created | Browser email validation rejected `thaboexample.com` and account creation remained incomplete | PASS | [TC008-E1](./qa-evidence/TC08.png) |
| TC-009 | Password minimum boundary | Seven-character password is rejected; eight-character password is accepted | The seven-character attempt returned HTTP `400`; the eight-character attempt returned HTTP `201` and created the account | PASS | [TC009-E1](./qa-evidence/TC09-1.png), [TC009-E2](./qa-evidence/TC09-2.png) |
| TC-010 | Whitespace full name | Validation rejects the name and account creation is not completed | Required-name validation prevented account creation; the evidence shows a blank full name rather than a whitespace-only value | PASS | [TC010-E1](./qa-evidence/TC10.png) |
| TC-011 | Deactivate and reactivate account | Account status changes consistently in UI and API | QA Thabo changed Inactive then Active; both status PATCH requests returned HTTP `200` | PASS | [TC011-E1](./qa-evidence/TC11-1.png), [TC011-E2](./qa-evidence/TC11-2.png) |
| TC-012 | Deactivated account login | Authentication is rejected and no dashboard session is opened | Login returned HTTP `401`; the login page remained open and no dashboard was opened | PASS | [TC012-E1](./qa-evidence/TC12.png) |
| TC-013 | Valid and invalid WFH date range | Reversed range is rejected; valid range is saved as PENDING | Reversed dates showed validation; corrected request was created as Pending with HTTP `200` | PASS | [TC013-E1](./qa-evidence/TC13-1.png), [TC013-E2](./qa-evidence/TC13-2.png) |
| TC-014 | Approve pending WFH request | PENDING transitions to APPROVED and Candidate sees the updated status | Approval request returned HTTP `500`; UI showed service unavailable and request remained Pending | FAIL | [TC014-E1](./qa-evidence/TC14.png); BUG-001 |
| TC-015 | Candidate role route authorization | Candidate cannot access Administrator or Champion pages | Both direct route attempts ended at Access Denied; no protected module content was displayed | PASS | [TC015-E1](./qa-evidence/TC15-1.png), [TC015-E2](./qa-evidence/TC15-2.png) |

### Execution Status Rules

| Status | Meaning |
|---|---|
| PASS | The observed actual result matches the documented expected result |
| FAIL | The observed actual result does not match the documented expected result |
| BLOCKED | Execution cannot proceed because of an identified environment or data obstacle |
| NOT RUN | Execution has not started or no result has been recorded |

Record evidence for passed and failed tests. Failed tests must include a screenshot or log, exact observed behaviour, environment details and a defect reference. Sensitive values must be redacted.

## 7. Execution Evidence

Keep evidence for every executed test, including PASS, FAIL and BLOCKED results. Save the screenshot files in a project folder named `qa-evidence` beside this report, using the evidence IDs already listed in each test case.

The uploaded filenames are short IDs. Use this mapping between report evidence IDs and image files:

| Report evidence ID | Image file |
|---|---|
| TC001-E1 | `qa-evidence/TC01.png` |
| TC002-E1 | `qa-evidence/TC02.png` |
| TC003-E1 | `qa-evidence/TC03.png` |
| TC004-E1 | `qa-evidence/TC04.png` |
| TC005-E1 | `qa-evidence/TC05.png` |
| TC006-E1 | `qa-evidence/TC06.png` |
| TC007-E1 | `qa-evidence/TC07.png` |
| TC008-E1 | `qa-evidence/TC08.png` |
| TC009-E1 | `qa-evidence/TC09-1.png` |
| TC009-E2 | `qa-evidence/TC09-2.png` |
| TC010-E1 | `qa-evidence/TC10.png` |
| TC011-E1 | `qa-evidence/TC11-1.png` |
| TC011-E2 | `qa-evidence/TC11-2.png` |
| TC012-E1 | `qa-evidence/TC12.png` |
| TC013-E1 | `qa-evidence/TC13-1.png` |
| TC013-E2 | `qa-evidence/TC13-2.png` |
| TC014-E1 | `qa-evidence/TC14.png` |
| TC015-E1 | `qa-evidence/TC15-1.png` |
| TC015-E2 | `qa-evidence/TC15-2.png` |

For example, the evidence reference `TC014-E1` links to `qa-evidence/TC14.png` from this Markdown file:

```markdown
[TC014-E1](./qa-evidence/TC14.png)
```

For each test, capture enough context to identify the page or request and confirm the observed result. For failed tests, include the test case ID, date and time, browser/OS, reproduction steps, actual result and defect ID in the report or defect log. Keep screenshots readable and redact passwords, bearer tokens and environment secrets before sharing or committing them.

Evidence IDs below are linked to the uploaded images. For future tests, use the same ID-to-file convention and add each image to `qa-evidence` before referencing it.

## 9. Requirements Traceability Matrix

| Requirement ID | Requirement Description | Related Test Case IDs | Test Coverage | Result |
|---|---|---|---|---|
| REQ-AUTH-001 | Valid credentials authenticate active accounts | TC-001, TC-002, TC-003, TC-005, TC-012 | TC-001, TC-002, TC-003, TC-005 and TC-012 passed | TC-001 PASS, TC-002 PASS, TC-003 PASS, TC-005 PASS, TC-012 PASS |
| REQ-AUTH-002 | Email and password are required | TC-004 | TC-004 confirmed both required-field messages | TC-004 PASS |
| REQ-AUTH-003 | Users route to role-specific dashboards | TC-001, TC-002, TC-003 | TC-001 confirmed the Candidate route, TC-002 the Champion route and TC-003 the Administrator route | TC-001 PASS, TC-002 PASS, TC-003 PASS |
| REQ-AUTH-004 | Protected API endpoints require authentication |  | Confirmed requirement without unauthenticated API coverage; TC-015 covered browser route authorization only | NOT EXECUTED |
| REQ-AUTH-005 | Role routes enforce access restrictions | TC-015 | TC-015 confirmed Candidate access was denied for Administrator and Champion routes | TC-015 PASS |
| REQ-USER-001 | Administrator can create users | TC-006 | TC-006 confirmed the created account in the directory | TC-006 PASS |
| REQ-USER-002 | Full name and email are required | TC-006, TC-010 | TC-006 confirmed valid full name and email; TC-010 confirmed required-name validation, with an empty rather than visibly whitespace-only value | TC-006 PASS, TC-010 PASS |
| REQ-USER-003 | Temporary passwords require at least eight characters | TC-006, TC-009 | TC-009 confirmed HTTP `400` below the minimum and HTTP `201` at the eight-character boundary | TC-009 PASS |
| REQ-USER-004 | Email format and uniqueness are enforced | TC-007, TC-008 | TC-007 confirmed duplicate-email rejection and TC-008 confirmed malformed-email validation | TC-007 PASS, TC-008 PASS |
| REQ-USER-005 | Account activation status can change | TC-011 | TC-011 confirmed both inactive and active transitions through UI and HTTP `200` responses | TC-011 PASS |
| REQ-USER-006 | Deactivated accounts cannot authenticate | TC-012 | TC-012 confirmed HTTP `401` and no dashboard session for the inactive account | TC-012 PASS |
| REQ-WFH-001 | WFH requests require dates and reason | TC-013 | TC-013 submitted a request with dates and reason; missing-field validation was not directly exercised | TC-013 PASS (valid submission only) |
| REQ-WFH-002 | End date cannot precede start date | TC-013 | TC-013 confirmed reversed-date validation and successful corrected submission | TC-013 PASS |
| REQ-WFH-003 | WFH reason cannot exceed 1,000 characters |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-WFH-004 | WFH requests use defined status states | TC-013, TC-014 | PENDING creation passed in TC-013; approval transition failed in TC-014 and remains a coverage gap | TC-013 PASS, TC-014 FAIL |
| REQ-WFH-005 | Candidates can cancel their own WFH requests |  | Confirmed requirement without test coverage in the 15-case limit | NOT EXECUTED |
| REQ-WFH-006 | Champion/Admin can review WFH requests | TC-014 | Champion review was attempted, but decision failed with HTTP `500`; successful review is not confirmed | TC-014 FAIL |
| REQ-ATT-001 | Clock-in requires a valid work mode |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-ATT-002 | Clock-in supports ON_SITE and WFH work modes |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-ATT-003 | Candidates can read their own attendance history |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-ATT-004 | Champion/Admin can search attendance |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-SCORE-001 | Scorecard scores range from 1 to 5 |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-SCORE-002 | Overall percentage ranges from 0 to 100 |  | Confirmed requirement without test coverage | NOT EXECUTED |

**User approval:** The user approved the final six uncovered requirements for follow-up: REQ-ATT-001, REQ-ATT-002, REQ-ATT-003, REQ-ATT-004, REQ-SCORE-001 and REQ-SCORE-002. This approves the requirements for future test design only; it does not mean they have been tested or passed.

### Coverage Gaps

- WFH reason length is validated in the DTO, but no standalone 1,000-character boundary test is included because TC-013 is not sufficient evidence for that separate requirement.
- WFH cancellation and attendance functionality are implemented but excluded from the exactly 15-case allocation in Stage 3.
- Attendance clock-in, history and review workflows require additional clarification or test cases in a later assessment phase.
- Scorecard 1–5 and 0–100 boundaries require dedicated test cases and are not currently exercised.
- Unauthenticated API access remains untested; TC-015 verified browser route restrictions only.
- Test cases that cannot be linked to a requirement: none of the 15 cases was created as an orphan; every test links to at least one confirmed requirement.

## 11. Final Quality Review

- [ ] The application was inspected before test design.
- [ ] The application's real functionality is documented.
- [ ] Requirements are not invented.
- [ ] Testing scope is clearly defined.
- [ ] Testing methodology is explained.
- [ ] Exactly 15 test cases are included.
- [ ] All test cases have the required fields.
- [ ] Test cases are realistic and reproducible.
- [ ] Expected results are measurable.
- [ ] Actual results have not been fabricated.
- [ ] Unexecuted tests are marked NOT RUN and completed tests have evidence-based results.
- [ ] Defect reporting follows a recognised process.
- [ ] The RTM links requirements to test cases.
- [ ] The final report distinguishes planned testing from completed testing.
