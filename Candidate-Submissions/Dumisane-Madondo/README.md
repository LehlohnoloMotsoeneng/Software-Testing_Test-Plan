# CAPACITI Software Testing & Quality Assurance

## Candidate and project

- **Candidate:** Dumisane Madondo
- **Programme:** CAPACITI Software Testing & Quality Assurance
- **Project:** CAPACITI Online Register & WFH Management System

## Introduction

This report documents a manual quality assurance assessment of the CAPACITI Online Register application. Testing focused on authentication, account management, role-based access and work-from-home request workflows. The submission separates test design, execution evidence, defects, requirements coverage and final findings.

## Tools and technologies

- Microsoft Edge on Windows 11
- Browser Developer Tools, including the Network panel, to observe application requests and responses
- GitHub for version control and submission
- React/Vite frontend, Spring Boot REST API and Supabase PostgreSQL application environment

API observations were collected during browser-based tests. A standalone Postman collection was not included. No Selenium/Cypress automation scripts or automation results were submitted.

## Completed activities

- Prepared a test plan and documented application requirements, testing scope, environment and risks.
- Designed and documented 15 manual test cases.
- Executed the 15 test cases and recorded results and screenshot evidence.
- Logged the confirmed WFH approval defect as `BUG-001`.
- Created a requirements traceability matrix and documented test coverage gaps.
- Prepared a final QA report with findings, recommendations and sign-off status.

## Submission files

- [Test plan](01-Test-Plans/test-plan.md)
- [Manual testing approach](02-Manual-Testing/manual-testing-approach.md)
- [Test cases](03-Test-Cases/test-cases.md)
- [Defect log](04-Bug-Reports/defect-log.md)
- [API testing status](05-API-Testing/api-testing-status.md)
- [Automation testing status](06-Automation-Testing/automation-status.md)
- [Execution results and evidence index](07-Test-Results/execution-results.md)
- [QA screenshots](07-Test-Results/qa-evidence/)
- [Final QA report](08-Final-QA-Project/final-qa-report.md)
- [Complete QA submission index](MANUAL_SOFTWARE_TESTING_QA.md)

## Final QA project summary

Of the 15 test cases attempted, 14 passed and one failed. WFH approval in TC-014 returned HTTP `500`, leaving the request Pending; this is tracked as `BUG-001` and requires a fix and retest. Unauthenticated API access and several other requirements remain untested, so the results do not constitute full release sign-off.
