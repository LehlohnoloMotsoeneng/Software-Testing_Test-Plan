# Test Results

> The source assessment marks all 15 cases EXECUTED/RUN but does not state pass/fail results. RUN is not equivalent to PASS. Record observable actual results and compare them with expected results before assigning a final status.

## Initial Execution Sheet

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status | Evidence Reference |
|---|---|---|---|---|---|
| TC-001 | Email default state | Correct route and defaults | EXECUTED | RUN | SUBMITTED |
| TC-002 | Social default state | Correct route and defaults | EXECUTED | RUN | SUBMITTED |
| TC-003 | Blog default state | Correct route and defaults | EXECUTED | RUN | SUBMITTED |
| TC-004 | Empty purpose | Validation toast, no generation | EXECUTED | RUN | SUBMITTED |
| TC-005 | Whitespace-only purpose | Validation toast, no generation | EXECUTED | RUN | SUBMITTED |
| TC-006 | Missing AI configuration | Configuration error displayed | EXECUTED | RUN | SUBMITTED |
| TC-007 | Recipient at 200 characters | Accepted | EXECUTED | RUN | SUBMITTED |
| TC-008 | Recipient at 201 characters | Rejected | EXECUTED | RUN | SUBMITTED |
| TC-009 | Purpose/details boundaries | Limits pass; one-over values fail | EXECUTED | RUN | SUBMITTED |
| TC-010 | Apply prompt | Form populated and library closes | EXECUTED | RUN | SUBMITTED |
| TC-011 | Filter library | Correct prompt counts | EXECUTED | RUN | SUBMITTED |
| TC-012 | Clear | Form and draft reset | EXECUTED | RUN | SUBMITTED |
| TC-013 | Copy | Clipboard matches draft | EXECUTED | RUN | SUBMITTED |
| TC-014 | Regenerate | Loading and replacement state | EXECUTED | RUN | SUBMITTED |
| TC-015 | Navigation and mobile layout | Routes work, no horizontal overflow | EXECUTED | RUN | SUBMITTED |

## Requirements Traceability Matrix

| Requirement ID | Requirement | Related Test Cases | Test Coverage | Result |
|---|---|---|---|---|
| R-001 | Email route | TC-001, TC-015 | Default and navigation | RUN |
| R-002 | Social route | TC-002, TC-015 | Default and navigation | RUN |
| R-003 | Blog route | TC-003, TC-015 | Default and navigation | RUN |
| R-004 | Email types | TC-001, TC-010 | Default and prompt selection | RUN |
| R-005 | Social types | TC-002 | Default type | RUN |
| R-006 | Blog types | TC-003 | Default type | RUN |
| R-007 | Tone options | TC-001, TC-002, TC-003, TC-010 | Defaults and applied tone | RUN |
| R-008 | Length options | TC-001, TC-002, TC-003, TC-010 | Defaults and applied length | RUN |
| R-009 | Mandatory purpose | TC-004, TC-005 | Empty and whitespace-only purpose | RUN |
| R-010 | Prompt library | TC-010, TC-011 | Apply and filter | RUN |
| R-011 | Copy draft | TC-013 | Clipboard | RUN |
| R-012 | Regenerate draft | TC-014 | Repeat generation | RUN |
| R-013 | Clear draft | TC-012 | Reset state | RUN |
| R-014 | Service errors | TC-006 | Missing API key | RUN |
| R-015 | Optional fields | TC-004, TC-006 | Missing optional values | RUN |
| R-016 | Field limits | TC-007, TC-008, TC-009 | Boundary limits | RUN |
| R-017 | Email output | TC-013, TC-014 | Generation output | RUN |
| R-018 | Social output structure | No dedicated case | Gap | NOT COVERED |
| R-019 | Blog output structure | No dedicated case | Gap | NOT COVERED |
| R-020 | No invented facts/placeholders | No dedicated case | Gap requiring live AI review | NOT COVERED |
