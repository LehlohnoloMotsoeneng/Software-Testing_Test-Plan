# API Testing

## Scope and known interface

Quill is a full-stack React application with server-side AI generation through the Lovable OpenAI-compatible AI Gateway. The assessment identifies server validation for format, document type, purpose, tone, length, and field limits. It does not document a public REST endpoint, route contract, authentication model, or a separately executed API test suite; do not assume endpoint paths or request formats.

## Existing related test cases

The following cases exercise behavior that crosses the browser/server boundary:

| Case | API/server concern | Evidence to capture |
|---|---|---|
| TC-006 | Missing AI configuration and user-facing service error | Configuration state, request/response or server log, visible error |
| TC-007 | Maximum valid recipient length (200 characters) | Submitted length and observed acceptance |
| TC-008 | Recipient length over limit (201 characters) | Submitted length and validation response |
| TC-009 | Purpose/details boundary limits (2,000/2,001 and 4,000/4,001) | Submitted lengths and validation outcomes |

These are existing application test cases, not proof that a direct API contract suite has been run.

## Recommended API-focused checks

When the server function contract and a safe test environment are available:

- Confirm supported format and document-type values are accepted, and unsupported values are rejected.
- Confirm missing, empty, whitespace-only, and over-limit required/optional fields are handled server-side as specified.
- Check that optional fields omitted by the client are treated consistently with the documented empty-string behavior.
- Verify configured and unconfigured AI Gateway outcomes, including relevant HTTP 429/402/403 handling, without exposing credentials.
- Confirm errors are returned in a user-safe form and do not include secret configuration or raw sensitive diagnostics.
- Check repeated requests and network failures for stable, actionable outcomes.

For each check, record the actual request shape from the application, response/status, expected behavior, environment, and sanitized evidence. Derive cases from the implementation contract before adding endpoint-specific assertions.

## Execution status

The assessment documents browser-level/server-validation cases and a missing-configuration observation. No separate API-client suite or direct endpoint execution is claimed.
