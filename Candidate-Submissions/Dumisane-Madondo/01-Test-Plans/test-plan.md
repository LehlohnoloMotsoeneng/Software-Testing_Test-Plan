# CAPACITI Online Register — Test Plan

### 2.1 Application Requirements Analysis

| Requirement ID | Requirement description | Module | Source/evidence | Testable? |
|---|---|---|---|---|
| REQ-AUTH-001 | Login must accept valid email and password credentials for an active account. | Authentication | `AuthController`, `AuthService`, login screen | Yes |
| REQ-AUTH-002 | Email and password are required fields when signing in. | Authentication | Login form validation | Yes |
| REQ-AUTH-003 | Authenticated users are routed to the dashboard for their assigned role. | Authentication/navigation | `App.jsx` role routing | Yes |
| REQ-AUTH-004 | Protected API endpoints require a valid authenticated session. | API security | `SecurityConfig`, JWT filter | Yes |
| REQ-AUTH-005 | Candidate, Champion and Administrator routes must enforce role restrictions. | Authorization/navigation | `RoleRoute` and protected routes | Yes |
| REQ-USER-001 | An Administrator can create a user account. | User management | `UserController`, `CreateUserRequest` | Yes |
| REQ-USER-002 | Account creation requires full name and email. | User management | `UserManagement.jsx`, DTO validation | Yes |
| REQ-USER-003 | Temporary passwords must contain at least eight characters. | User management | `CreateUserRequest @Size(min = 8)` | Yes |
| REQ-USER-004 | An account email must use an email format and be unique. | User management | `@Email`, users database constraint | Yes |
| REQ-USER-005 | Administrators can activate or deactivate accounts. | User management | Status endpoint and user-management UI | Yes |
| REQ-USER-006 | Deactivated accounts cannot authenticate. | Authentication/user management | Active-account login check | Yes |
| REQ-WFH-001 | WFH requests require a start date, end date and reason. | WFH requests | `CreateWfhRequest` validation | Yes |
| REQ-WFH-002 | The end date must be on or after the start date. | WFH requests | Frontend check and database constraint | Yes |
| REQ-WFH-003 | WFH reasons cannot exceed 1,000 characters. | WFH requests | `@Size(max = 1000)` | Yes |
| REQ-WFH-004 | WFH requests use PENDING, APPROVED, REJECTED or CANCELLED states. | WFH workflow | Database status constraint | Yes |
| REQ-WFH-005 | Candidates can cancel their own WFH requests where permitted by the workflow. | WFH workflow | `WfhRequestController.cancel` | Yes |
| REQ-WFH-006 | Champions and Administrators can view and decide WFH requests. | WFH workflow | Role annotations in `WfhRequestController` | Yes |
| REQ-ATT-001 | Clock-in requires a valid work mode. | Attendance | `ClockInRequest @NotNull WorkMode` | Yes |
| REQ-ATT-002 | Clock-in supports ON_SITE and WFH work modes. | Attendance | Database and enum constraints | Yes |
| REQ-ATT-003 | Candidates can read their own attendance history. | Attendance | `/attendance/me` endpoint | Yes |
| REQ-ATT-004 | Champions and Administrators can search and review attendance. | Attendance | Attendance role restrictions | Yes |
| REQ-SCORE-001 | Scorecard scores must be in the range 1 to 5. | Scorecards | Database constraint | Yes |
| REQ-SCORE-002 | Overall scorecard percentage must be between 0 and 100. | Scorecards | Database constraint | Yes |

### 2.2 Requirements Still to Be Clarified

| Item | Why clarification matters |
|---|---|
| Exact attendance lateness thresholds | Expected clock-in status cannot be measured until the rules are known. |
| Campus geofence radius and approved IP addresses | On-site clock-in verification requires known test coordinates and network values. |
| WFH cancellation rules | It is unclear whether every WFH state can be cancelled or only PENDING requests. |
| JWT expiration behaviour | The expected session timeout and redirect behaviour are not confirmed. |
| WFH minimum quality requirements | AI-quality feedback behaviour depends on optional configuration and may vary. |

### 2.6 Testing Scope Summary

| Category | Description |
|---|---|
| In scope | Authentication, role restrictions, account provisioning, account status, WFH request validation and workflow, protected API access, and key UI navigation |
| Out of scope | Public registration, mock-only profile features, penetration testing, formal load testing, production infrastructure testing and external AI/Teams behaviour |
| Test environment | Windows 11 and Microsoft Edge (exact versions not recorded); deployed React/Vite frontend on Vercel and Spring Boot backend on Render; Supabase PostgreSQL per project configuration |
| Test data | Separate active Candidate, Tech Champion and Administrator accounts; one inactive account; valid and invalid email values; passwords of 7 and 8 characters; and WFH dates and reasons |
| Entry criteria | Frontend and backend are running, health/API checks are reachable, database configuration is available and role accounts exist |
| Exit criteria | All 15 planned tests have been attempted or blocked, evidence is recorded, defects are linked to failed tests and outstanding risks are documented |
| Risks | Missing seeded accounts, unavailable Supabase connectivity, incomplete campus geofence configuration and ambiguity around business thresholds |
| Deliverables | Updated QA report, 15 test cases, execution sheet, defect log, RTM and final testing report |

## 3. Formal Test Plan

### 3.1 Test Plan Title

**CAPACITI Online Register & WFH Management System — Manual System, Integration and Security Test Plan**

### 3.2 Introduction

This plan defines how the implemented role-based web application will be tested manually. It covers the frontend workflow, backend REST API and Supabase-backed persistence. The assessment uses black-box testing supported by existing source-code and test evidence where available.

### 3.3 Testing Objectives

- Verify authentication and role-based navigation.
- Verify Administrator account provisioning and account status control.
- Verify WFH request validation and state transitions.
- Verify protected API behavior and unauthorized access handling.
- Record measurable evidence for every test result.
- Identify and document actual defects without inventing pre-execution failures.

### 3.4 Application Overview

The application is a React/Vite frontend for Candidates, Tech Champions and Administrators backed by a Java 21/Spring Boot REST API. PostgreSQL data is hosted through Supabase. The tested functionality is limited to implemented authentication, user management, WFH workflows and API authorization.

### 3.5 Testing Scope

Testing is in scope for login, role access, account creation, account activation/deactivation, WFH creation, WFH state transitions and basic API authorization. Public registration, mock-only profile features, penetration testing, load testing and production infrastructure are out of scope.

### 3.6 Testing Approach and Methodology

Manual UI testing will be combined with Swagger/API requests and database-result verification. Test design uses Equivalence Class Partitioning, Boundary Value Analysis, decision-table reasoning and state-transition analysis where applicable. Existing backend unit tests may support white-box understanding but do not replace user-facing execution.

### 3.7 Testing Types

- Functional and negative testing
- Input and boundary validation
- Role-based authorization
- Integration testing across UI, API and database
- Basic usability and responsive-behaviour checks
- State-transition and workflow testing

### 3.8 Test Environment

| Component | Configuration |
|---|---|
| Operating system | Windows 11; exact build not recorded |
| Browser | Microsoft Edge; exact version not recorded |
| Frontend | `https://capaciti-online-register-and-wfh-ma-nine.vercel.app` |
| Backend | `https://capaciti-backend.onrender.com` |
| API base | `https://capaciti-backend.onrender.com/api/v1` |
| Database | Supabase PostgreSQL per project configuration; not directly inspected during execution |

### 3.9 Test Data Requirements

- One active Candidate account
- One active Tech Champion account
- One active Administrator account
- One account available for activation/deactivation
- Valid, invalid and duplicate email addresses
- Temporary passwords of seven and eight characters
- Valid WFH dates and a date range with an end date before the start date
- WFH reasons below, at and above relevant documented limits

### 3.10 Entry Criteria

- Frontend and backend start successfully.
- Database connection and health endpoint are available.
- Required role accounts exist.
- Test data and API documentation are accessible.
- Recording tools are available.

### 3.11 Exit Criteria

- All applicable test cases are attempted.
- Each test has an execution result and evidence reference.
- Failed tests are linked to defect records.
- Blocked tests identify their obstacle.
- Planned testing versus actual execution is clearly reported.

### 3.12 Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Missing seeded credentials | Check seed configuration and create test accounts only through supported application/API workflows. |
| Supabase unavailable | Test the health endpoint and confirm database connectivity before execution. |
| Ambiguous attendance thresholds | Keep attendance-specific testing limited until thresholds are confirmed. |
| Stale frontend session | Clear session storage and sign in again before authentication checks. |
| Sensitive evidence | Redact passwords, bearer tokens and environment secrets from screenshots and logs. |

### 3.13 Defect Management Process

Defects will be assigned IDs beginning with `BUG-`, reproduce the steps and expected/actual results, include severity and priority, reference the failed test and follow `New → Assigned → In Progress → Fixed → Retest → Closed`. A failed retest returns to `In Progress` or `Assigned` for correction and reassignment.

### 3.14 Roles and Responsibilities

| Role | Responsibility |
|---|---|
| QA tester | Prepare data, execute tests, collect evidence and report defects |
| Application owner | Clarify requirements and approve scope |
| Developer | Diagnose, fix and document confirmed defects |
| Mentor/reviewer | Review test design and final report |

### 3.15 Testing Schedule

Execution will occur in the following order: authentication, account provisioning, account status, WFH workflow, role restrictions and API authorization. No execution dates are claimed until testing begins.

### 3.16 Expected Deliverables

- Requirements traceability matrix
- Execution sheet
- Defect log
- Evidence index
- Final testing report
- Mentor presentation guide

### 3.17 Approval and Sign-off

| Approver | Name | Decision | Date |
|---|---|---|---|
| QA tester | | | |
| Application owner/Mentor | | | |
