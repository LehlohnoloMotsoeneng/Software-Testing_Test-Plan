## Phase 8: Final Testing Report Template

### 8.1 Executive Summary

Complete after execution with overall outcome, test totals, defects, main risks, and conclusion.

### 8.2 Application and Objectives

Summarise the application, tested modules, objectives, and external integrations.

### 8.3 Scope

Summarise in-scope and excluded areas.

### 8.4 Methodology

Summarise black-box, ECP, BVA, decision-table, state-transition, integration, and white-box inspection activities.

### 8.5 Test Environment

Record OS, browser, build, API configuration, network status, storage state, test date, and tester.

### 8.6 Results Summary

| Metric | Result |
|---|---|
| Total test cases | 15 |
| Passed | Pending execution |
| Failed | Pending execution |
| Blocked | Pending execution |
| Not run | 11 |
| Confirmed defects | Pending execution |

Do not calculate a pass rate until actual execution is complete.

### 8.7 Defects, Coverage, Risks, and Recommendations

Report only confirmed defects. Compare RTM coverage and identify limitations. Recommendations must be supported by evidence.

### 8.8 Conclusion and Sign-off

State what was tested, results, defects, blocked areas, limitations, and release conclusion.

| Role | Name | Decision | Date |
|---|---|---|---|
| Tester |  | Pending |  |
| Mentor |  | Pending |  |
| Application owner |  | Pending |  |

---

## Phase 9: Mentor Presentation Guide

### 1. What is software testing?

**Technical:** Evaluating a system against requirements and identifying defects and risks.

**Simple:** Checking whether the application behaves as intended.

**Example:** Verify that empty text topics are rejected.

**Short answer:** “Software testing checks whether an application behaves as intended and identifies defects.”

### 2. Why did you choose this application?

It provides testable UI, validation, API integration, navigation, and browser-storage workflows.

### 3. What is the purpose of a test plan?

It defines scope, approach, environment, criteria, risks, roles, and deliverables.

### 4. Why use black-box testing?

It validates observable behavior as a user would, without relying on implementation details.

### 5. What is white-box testing?

It inspects source code, branches, statements, and control flow. It differs from black-box testing because it uses implementation knowledge.

### 6. Test scenario versus test case

A scenario describes a functionality to test. A test case provides exact data, steps, preconditions, and expected results.

### 7. Why 15 test cases?

Exactly 15 are required, and the cases cover core functions and high-value negative/error scenarios.

### 8. What is Equivalence Class Partitioning?

It groups similar input values and tests representative values from each class.

**Example:** Fewer than 20 and at least 20 repurpose characters.

### 9. What is Boundary Value Analysis?

It tests immediately below, at, and above a limit.

**Example:** 19, 20, and 21 characters.

### 10. Positive versus negative testing

Positive testing verifies valid behavior; negative testing verifies correct rejection of invalid behavior.

### 11. Preconditions and postconditions

Preconditions are the required starting state. Postconditions are the system state after execution.

### 12. Expected versus actual result

Expected is the predetermined correct behavior. Actual is what was observed.

### 13. Severity versus priority

Severity describes impact. Priority describes fix urgency.

### 14. Defect lifecycle

New → Assigned → In Progress → Fixed → Retest → Closed.

### 15. Requirements Traceability Matrix

An RTM maps requirements to test cases and results.

### 16. Entry and exit criteria

Entry criteria determine whether testing may start. Exit criteria determine whether testing may finish.

### 17. Regression testing

Retesting existing behavior after a fix or change to detect unintended regressions.

### 18. How is PASS or FAIL decided?

Actual behavior is compared with the measurable expected result.

### 19. What evidence should be collected?

Screenshots, network records, console output, character counts, browser state, and test/environment details.

### 20. What should happen after finding a defect?

Reproduce it, collect evidence, assign severity and priority, log it, notify the responsible role, and retest the fix.

---

## Phase 10: Final Quality Review

- [x] Application inspected before test design
- [x] Real functionality documented
- [x] Requirements not invented
- [x] Testing scope clearly defined
- [x] Methodology explained
- [x] Exactly 15 test cases included
- [x] Required fields included
- [x] Test data and steps are reproducible
- [x] Expected results are measurable
- [x] Actual results are recorded as Executed for run tests; other tests remain NOT EXECUTED
- [x] Run tests are marked Run; other tests remain NOT RUN
- [x] Defect lifecycle follows a recognised process
- [x] RTM links requirements and tests
- [x] Final report distinguishes planned and completed testing
- [x] Mentor questions answered
