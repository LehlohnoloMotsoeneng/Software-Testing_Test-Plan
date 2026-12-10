# API Testing Status

This project has browser-driven manual test results that include observed HTTP responses; those are recorded in [the test execution results](../07-Test-Results/execution-results.md) and linked test-case evidence. These observations are not a standalone Postman collection or a complete API test suite.

## Recorded API observations

- TC-005 and TC-012: invalid/deactivated login returned HTTP `401`.
- TC-006: account creation succeeded and the account appeared in User Management.
- TC-009: the seven-character password attempt returned HTTP `400`; the eight-character attempt returned HTTP `201`.
- TC-011: activation/deactivation PATCH requests returned HTTP `200`.
- TC-013: valid WFH request creation returned HTTP `200` after reversed dates were rejected in the UI.
- TC-014: WFH approval returned HTTP `500`; tracked as `BUG-001` in [the defect log](../04-Bug-Reports/defect-log.md).

## Remaining API work

Unauthenticated access to a protected API endpoint was not executed. The current report does not include a Postman collection, standalone API request/response export, or complete API authorization coverage. Do not treat the browser observations above as a substitute for those deliverables.
