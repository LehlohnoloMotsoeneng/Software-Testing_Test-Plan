# Manual Testing Guide

## Purpose

Use this guide to execute the cases in [Test-Cases.md](../03-Test-Cases/Test-Cases.md) consistently and record observed outcomes without inferring results from screenshots alone.

## Test environment

- Operating system: Windows
- Application: Quill – The Correspondence Studio
- Local URL: `http://localhost:8080/`
- Browser: record browser name and version for each execution
- Viewports: desktop and 375 × 844 mobile
- AI service: record whether the Lovable AI Gateway is configured and reachable

## Before execution

1. Confirm the application server is running and the Email, Social Post, and Blog Post routes load.
2. Record the date, browser/version, application revision if known, viewport, and AI configuration state.
3. Prepare the input values specified by each test case.
4. For service-dependent checks, distinguish unavailable configuration/network conditions from product failures.
5. Start from the precondition in the case; reset the form between cases where state could carry over.

## Execute and record

1. Follow the test steps in order using the specified data.
2. Compare the observed behavior with the measurable expected result.
3. Record the actual result in observable terms, not simply “executed.”
4. Set status to **PASS** only when all expected results match; set **FAIL** when they do not; use **BLOCKED** when an external dependency prevents a valid execution.
5. Capture relevant screenshots, browser/network observations, or server responses and reference the file in the results sheet.
6. For a failure, create a report using the [Defect Log](../04-Bug-Reports/Defect-Log.md) and link its ID to the case.

## Evidence handling

Store evidence in `07-Test-Results/Evidence/` and use descriptive filenames that include the test case ID and state. Preserve before/after screenshots as separate files. Avoid including secrets, API keys, or personal data in captures.

## Existing inspection notes

The original assessment records that the three routes and their stated defaults loaded, empty purpose displayed `Tell us the purpose first.`, missing AI configuration displayed `AI is not configured for this app.`, and a 375-pixel viewport had no observed horizontal overflow. These are inspection notes; use fresh execution records to determine current test outcomes.
