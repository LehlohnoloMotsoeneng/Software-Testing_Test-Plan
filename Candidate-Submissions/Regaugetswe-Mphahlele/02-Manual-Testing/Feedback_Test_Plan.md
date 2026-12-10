# Contact Form Test Plan

- **Project:** Regaugetswe Mphahlele Portfolio
- **Feature:** Contact form
- **Status:** Partial execution

## Coverage

- Required name, email, subject, and message fields
- Invalid email rejection
- Success and failure feedback from the form service
- Prevention of repeated submission while a request is in progress

## Test approach

Use browser validation for missing fields and malformed email. Use fictional data only. Do not send a valid submission to the portfolio owner during manual testing. Test success and service-failure states only with an approved test endpoint or controlled mock.

## Results

- Blank required fields: **Passed** — submission was blocked by browser validation.
- Invalid email: **Passed** — malformed email was blocked.
- Missing message: **Passed** — required-field validation blocked submission.
- Successful response: **Passed with mock** — success feedback displayed; no message was sent.
- Failed response: **Passed with mock** — error feedback displayed.

**Environment:** Integrated Chromium, local Vite build, 390 × 844 viewport. See [Test_Cases.md](../03-Test-Cases/Test_Cases.md) for case statuses.
