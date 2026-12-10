# Defect Log

## 6. Defect Log

One defect has been confirmed during execution. Add subsequent confirmed defects as new rows; do not remove this record without resolution evidence.

| Defect ID | Related Test Case | Defect Title | Description | Preconditions | Steps to Reproduce | Expected Result | Actual Result | Severity | Priority | Environment | Evidence | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `BUG-001` | TC-014 | Champion approval of WFH request returns server error | Submitting approval for a pending WFH request results in HTTP `500`, preventing the request from transitioning to APPROVED. | Champion is authenticated; a Candidate has a PENDING WFH request. | 1. Open Champion WFH Review. 2. Select Approve on the pending request. 3. Observe the response and request status. | Approval succeeds and request status changes from PENDING to APPROVED. | HTTP `500 Internal Server Error`; UI displays “The service is temporarily unavailable. Please try again.” Request remains PENDING. | High | High | Microsoft Edge on Windows 11; deployed CAPACITI frontend and backend | [TC014-E1](../07-Test-Results/qa-evidence/TC14.png) | New |

| Field | Description |
|---|---|
| Defect ID | Unique defect reference beginning with `BUG-` |
| Related Test Case | Test case whose failed execution identified the defect |
| Defect Title | Short, measurable description of the problem |
| Description | Explanation of the incorrect behaviour and affected function |
| Preconditions | State and data required to reproduce the issue |
| Steps to Reproduce | Numbered and unambiguous instructions |
| Expected Result | Correct behaviour defined by the requirement or test case |
| Actual Result | Observed incorrect behaviour |
| Severity | Impact of the defect: Critical, High, Medium or Low |
| Priority | Urgency of resolution: High, Medium or Low |
| Environment | Browser, operating system, application version and backend configuration |
| Evidence | Screenshot, network response, log or database observation |
| Status | Defect lifecycle status |

**Severity** describes impact. **Priority** describes resolution urgency. For example, a login outage may have Critical severity and High priority, while a minor dashboard spelling mistake may have Low severity and Low priority.

### Severity

| Severity | Meaning |
|---|---|
| Critical | Blocks essential functionality or creates a security risk |
| High | Prevents an important function from working |
| Medium | Causes a functional issue with a reasonable workaround |
| Low | Minor usability or cosmetic issue |

### Defect Lifecycle and Retesting

The defect lifecycle is:

`New → Assigned → In Progress → Fixed → Retest → Closed`

- **New:** The defect is recorded and awaits triage.
- **Assigned:** A responsible developer or team member is identified.
- **In Progress:** The defect is being investigated or corrected.
- **Fixed:** A correction is deployed to the test environment.
- **Retest:** The original tester executes the failed test and relevant regression checks.
- **Closed:** The retest passes and evidence confirms the correction.

If a retest fails, move the defect back to **In Progress** or **Assigned** for correction and schedule another retest. Do not close a defect when the original issue remains or the evidence is incomplete.
