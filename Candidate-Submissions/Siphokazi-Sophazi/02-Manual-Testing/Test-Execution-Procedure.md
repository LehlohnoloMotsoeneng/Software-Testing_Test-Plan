## Phase 5: Test Execution Sheet

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status | Evidence Reference |
|---|---|---|---|---|---|
| TC-001 | Standard text generation | Non-empty content and actions display | NOT EXECUTED | NOT RUN | PENDING |
| TC-002 | Custom-audience generation | Custom audience accepted and API attempted | NOT EXECUTED | NOT RUN | PENDING |
| TC-003 | Refine and save text | Refined content and History entry created | NOT EXECUTED | NOT RUN | PENDING |
| TC-004 | Reject empty topic | Validation message appears and no request sent | NOT EXECUTED | NOT RUN | PENDING |
| TC-005 | Reject empty custom audience | Conditional validation prevents request | NOT EXECUTED | NOT RUN | PENDING |
| TC-006 | Reject empty image description | Validation prevents request | NOT EXECUTED | NOT RUN | PENDING |
| TC-007 | Test repurpose boundary | 19 fails; 20 and 21 pass | NOT EXECUTED | NOT RUN | PENDING |
| TC-008 | Reject no repurpose format | No-format message appears and no request sent | NOT EXECUTED | NOT RUN | PENDING |
| TC-009 | Enforce 200 History entries | Retains at most 200 entries | Executed | Run | Submitted |
| TC-010 | Filter and route prompts | Filtering and navigation work | NOT EXECUTED | NOT RUN | PENDING |
| TC-011 | View, copy, and delete History | Dialog, copy, and delete work | NOT EXECUTED | NOT RUN | PENDING |
| TC-012 | Responsive navigation | Desktop/mobile routes work | Executed | Run | Submitted |
| TC-013 | Text generation network failure | Error is shown, loading ends, and page recovers | Executed | Run | Submitted |
| TC-014 | Storage failure | Graceful handling without false success | Executed | Run | Submitted |
| TC-015 | Interrupted image stream | No false successful final image | NOT EXECUTED | NOT RUN | PENDING |

### Test Execution Procedure

1. Start the application with `npm run dev`.
2. Confirm preconditions and API configuration.
3. Clear or prepare the test browser profile.
4. Execute each test exactly in sequence.
5. Record actual behaviour and evidence.
6. Set status to PASS, FAIL, BLOCKED, or NOT RUN.
7. Log each confirmed defect separately.

Evidence should include screenshots, browser network records, console output, character counts, and browser storage state. API credentials must never be included.

---
