# Manual Testing Approach

### 2.3 Testing Approach

**Black-box testing**

- **Functional testing:** Verify login, account provisioning, role restrictions, WFH requests and protected API access through the user interface and Swagger.
- **Positive testing:** Confirm valid credentials and valid application workflows succeed.
- **Negative testing:** Confirm invalid credentials, missing fields and unauthorized requests are rejected.
- **Equivalence Class Partitioning:** Divide email inputs into valid and invalid classes, and password lengths into below-minimum and valid classes.
- **Boundary Value Analysis:** Test temporary passwords with seven and eight characters and WFH reasons at the 1,000-character boundary. The application limit must not be extended with a guessed value.
- **Decision table testing:** Apply a decision table to login outcomes based on active status, credentials and assigned role.
- **State transition testing:** Apply state transitions to WFH requests, such as PENDING to APPROVED, PENDING to REJECTED and PENDING to CANCELLED.

**White-box testing**

The backend source contains unit tests for attendance, WFH, authentication support, location verification and other services. White-box coverage is not claimed until the tests are executed and coverage evidence is available. Where possible, the assessment will map:

- Statement coverage
- Branch coverage
- Control-flow decisions
- Boundary and validation paths

No source code will be modified for this assessment.

### 2.4 Testing Levels

| Level | Relevance |
|---|---|
| Unit testing | Relevant for existing backend validation and service logic; execution status must be recorded separately. |
| Integration testing | Relevant to frontend/API/database interactions and role-protected endpoints. |
| System testing | Relevant to complete role-based workflows in the running application. |
| Acceptance testing | Relevant to demonstrating that key user scenarios meet the documented business outcomes. |
| Regression testing | Relevant after fixes or configuration changes, but no change has occurred yet. |

### 2.5 Non-Functional Testing Opportunities

| Area | Planned opportunity |
|---|---|
| Usability | Clear validation messages, navigation, readable layouts and responsive behaviour |
| Compatibility | Chrome on Windows 11, plus responsive mobile and tablet layouts where practical |
| Performance | Basic response and page-load observation; formal load testing is out of scope |
| Security | Unauthenticated API access, role restrictions and session handling |
| Reliability | Retry behaviour, database availability and session stability |

These activities are planned only. They must not be reported as performed until evidence has been collected.

### In scope

- Candidate, Champion and Administrator login
- Logout and session expiry
- Administrator account creation
- Email, password and required-field validation
- Duplicate account prevention
- Role-based access
- Attendance clock-in and clock-out
- WFH request creation and validation
- WFH approval, rejection and cancellation
- Basic API authorization
- Usability and responsive behaviour

### Out of scope

- Public account registration: it is not implemented
- Candidate profile editing: it is demo-only outside mock mode
- Penetration testing
- Load and stress testing
- Production infrastructure testing
- Mock-only functionality
- External AI or Teams services
