# Final QA Project Report

## 1. Executive Summary

This report documents the manual testing plan and the execution results recorded on 2 December 2026 for the CAPACITI Online Register application.

Testing focused on implemented authentication, account provisioning, role restrictions and work-from-home functionality. The report contains 15 test cases, execution records and the confirmed defect log.

**Current status**

| Item | Result |
|---|---|
| Test cases | 15 |
| Executed | 15 |
| Passed | 14 |
| Failed | 1 |
| Confirmed defects | 1 |
| Overall outcome | TC-001 through TC-013 and TC-015 passed; TC-014 failed; execution remains in progress |

## 8. Known Limitations

- Accounts are provisioned by administrators; there is no public registration workflow.
- There is no backend logout endpoint.
- Logout is implemented by clearing the frontend session.
- Candidate profile editing is demo-only outside mock mode.
- Existing account updates do not include email or password fields.
- Mock-mode behaviour must not be reported as backend functionality.

## 10. Final Testing Report

### 10.1 Executive Summary

Manual black-box execution was performed on 2 December 2026 against the deployed CAPACITI application. All 15 test cases were attempted: 14 passed and one failed. The failed WFH approval workflow returned HTTP `500`, left the request Pending and is recorded as `BUG-001`. The application is not ready for sign-off of the WFH approval workflow until the defect is fixed and retested. Unauthenticated API authorization and other documented requirements remain outside executed coverage.

### 10.2 Application Overview

CAPACITI Online Register & WFH Management is a role-based web application for Candidates, Tech Champions and Administrators. Its React/Vite frontend communicates with a Java 21/Spring Boot REST API and Supabase PostgreSQL. This execution covered role login, user provisioning and status, WFH submission and review, and Candidate route restrictions.

### 10.3 Testing Objectives

Completed: positive and negative login checks for all three roles, required-field and credential validation, account provisioning and status changes, WFH date validation/submission, a WFH approval attempt, and Candidate role-route restrictions. Not completed: unauthenticated API testing, attendance and scorecard coverage, WFH cancellation and WFH reason-length boundary testing.

### 10.4 Scope of Testing

Included the 15 cases documented in [test-cases.md](../03-Test-Cases/test-cases.md), executed manually through the deployed browser UI and observed API responses. Excluded penetration, load/stress, production infrastructure, mock-only profile features and direct database verification.

### 10.5 Testing Methodology

Tests used the application UI and browser DevTools Network panel to compare visible outcomes and HTTP responses against expected results. Techniques included equivalence classes, boundary analysis and state transitions. Screenshots are referenced by test ID in the execution sheet; credentials and tokens are not recorded.

### 10.6 Test Environment

| Component | Recorded environment |
|---|---|
| Operating system | Windows 11; exact build not recorded |
| Browser | Microsoft Edge; exact version not recorded |
| Frontend | `https://capaciti-online-register-and-wfh-ma-nine.vercel.app` |
| Backend | `https://capaciti-backend.onrender.com` |
| API base | `https://capaciti-backend.onrender.com/api/v1` |
| Database | Supabase PostgreSQL per project configuration; not directly inspected during this execution |
| Application version | Not recorded |
| Execution date | 2 December 2026 |

### 10.7 Test Case Summary

| Metric | Result |
|---|---|
| Total test cases | 15 |
| Executed | 15 |
| Passed | 14 |
| Failed | 1 |
| Blocked | 0 |
| Not run | 0 |
| Confirmed defects | 1 |
| Pass rate | 93.3% (14 of 15) |

Pass rate reflects test cases only; it does not imply all requirements are covered or that release criteria are met.

### 10.8 Test Execution Results

| Outcome | Test cases | Evidence |
|---|---|---|
| PASS | TC-001–TC-013 and TC-015 | See each case's evidence reference in [execution-results.md](../07-Test-Results/execution-results.md) |
| FAIL | TC-014 — approval did not transition request to APPROVED | [TC014-E1](../07-Test-Results/qa-evidence/TC14.png); BUG-001 |
| BLOCKED | None | — |
| NOT RUN | None | All 15 cases were attempted |

### 10.9 Defects Identified

`BUG-001` (High severity, High priority, New): Champion approval of a pending WFH request returned HTTP `500`; the UI displayed a temporary-unavailability message and the request remained Pending. Evidence: [TC014-E1](../07-Test-Results/qa-evidence/TC14.png). Retest is required after a fix.

### 10.10 Requirements Coverage

The RTM contains 23 confirmed requirements: 14 are linked to at least one test case and 9 have no test coverage. Of the linked requirements, 11 were verified by passing tests, 2 have partial coverage (REQ-WFH-001 valid submission only; REQ-WFH-004 pending creation passed but approval failed), and REQ-WFH-006 failed because the Champion review did not complete. REQ-AUTH-004 (unauthenticated API access), REQ-WFH-003 (1,000-character reason limit), REQ-WFH-005 (candidate cancellation), REQ-ATT-001 through REQ-ATT-004, and REQ-SCORE-001 through REQ-SCORE-002 remain untested. The final six requirements are approved for future test design, not execution.

### 10.11 Risks and Limitations

The WFH decision endpoint returned a server error during TC-014. Exact browser and operating-system versions were not captured, and the database was not inspected directly. Several requirements remain untested because the assessment is limited to 15 cases. Mock-only features, penetration testing and load testing were excluded.

### 10.12 Recommendations

1. Investigate and fix `BUG-001`, then rerun TC-014 and verify the WFH request reaches APPROVED.
2. Execute an unauthenticated request to a protected API endpoint to cover REQ-AUTH-004.
3. Design follow-up test coverage for REQ-ATT-001 through REQ-ATT-004 and REQ-SCORE-001 through REQ-SCORE-002, which the user approved for future test design.
4. Add focused tests for the WFH reason length boundary, candidate cancellation and the missing-field behaviour for WFH requests.
5. Capture exact browser, OS and application version details during any retest.

### 10.13 Conclusion

The assessment is complete for the 15 planned cases, but the result is not a full release sign-off. Fourteen tests passed and one failed. The WFH approval workflow requires correction and retesting before that workflow can be accepted; requirement gaps and environment limitations should also be considered.

### 10.14 Approval and Sign-off

| Approver | Name | Decision | Date |
|---|---|---|---|
| QA tester | | Reviewed; execution recorded above | 2 December 2026 |
| Application owner/Mentor | | Pending review | |
