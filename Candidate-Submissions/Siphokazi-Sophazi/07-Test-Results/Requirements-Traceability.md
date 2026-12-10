## Phase 7: Requirements Traceability Matrix

| Requirement ID | Requirement description | Related test cases | Coverage | Result |
|---|---|---|---|---|
| REQ-001 | Dashboard navigation | TC-012 | Route navigation | Submitted |
| REQ-002 | Dashboard activity counts | TC-009, TC-011 | Indirect History coverage | Pending |
| REQ-003 | Topic required | TC-001, TC-004 | Positive and negative | Pending |
| REQ-004 | Generation options | TC-001, TC-002 | Standard/custom settings | Pending |
| REQ-005 | Custom audience required | TC-002, TC-005 | Positive/negative | Pending |
| REQ-006 | Text API call | TC-001, TC-002, TC-013 | Success/network-failure handling | Pending |
| REQ-007 | Text output actions | TC-001, TC-003 | Action availability | Pending |
| REQ-008 | Refinement preserves language/meaning | TC-003 | Subjective AI quality | Pending |
| REQ-009 | Repurpose minimum 20 characters | TC-007 | Boundary | Pending |
| REQ-010 | At least one repurpose format | TC-008 | Negative validation | Pending |
| REQ-011 | Individual repurpose results | TC-007 | Valid-source attempt | Pending |
| REQ-012 | Image description required | TC-006 | Negative validation | Pending |
| REQ-013 | Image configuration settings | TC-015 | Prompt settings | Pending |
| REQ-014 | Typography guidance | TC-015 | Source/prompt review | Pending |
| REQ-015 | Preview/download/save | TC-015 | Stream behavior | Pending |
| REQ-016 | Image failure handling | TC-015 | Interrupted stream | Pending |
| REQ-017 | Prompt category filter | TC-010 | Category filter | Pending |
| REQ-018 | Prompt routing | TC-010 | Route to Generate | Pending |
| REQ-019 | Prompt Lab comparison | TC-010 | Static content review | Pending |
| REQ-020 | Save content/images | TC-003, TC-009, TC-014 | Save/storage | Pending |
| REQ-021 | History operations | TC-011 | View/copy/delete; download/clear need explicit observation | Pending |
| REQ-022 | 200-entry limit | TC-009 | Boundary | Submitted |
| REQ-023 | Browser-local History | TC-003, TC-011, TC-014 | Persistence/failure | Pending |
| REQ-024 | Server-side API key | No direct test case | Source inspection only; not functionally tested | Not covered by execution |
| REQ-025 | Mobile navigation | TC-012 | Responsive navigation | Submitted |

### Coverage Gaps

- Download and clear-all History operations need explicit execution evidence.
- A successful image download needs separate confirmation.
- Every fixed dropdown option is not sampled.
- White-box coverage is not measured.
- Browser compatibility is limited unless a second browser is tested.
- AI language correctness and creative quality are subjective and nondeterministic.
- REQ-024 (server-side API key protection) is not functionally tested by the 15 cases; confirming it requires source/bundle inspection or an authorised security test.

---
