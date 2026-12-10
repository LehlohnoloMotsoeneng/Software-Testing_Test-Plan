# Phase 4: Exactly 15 Test Cases

## TC-001 — Generate Text with Standard Configuration

| Field | Description |
|---|---|
| Test Case ID | TC-001 |
| Test Scenario | Generate a caption using valid standard settings |
| Test Objective | Verify successful text generation and output actions |
| Related Requirement | REQ-003, REQ-004, REQ-006, REQ-007 |
| Test Type | Positive functional and integration |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | `/generate` is open and text API is available |
| Test Steps | 1. Open `/generate`.<br>2. Enter “Launching a free weekend coding bootcamp for students in Cape Town”.<br>3. Keep standard selections.<br>4. Select Generate Content.<br>5. Wait for loading to finish.<br>6. Inspect content and actions |
| Test Data | Social Media Caption, Instagram, Young Adults, Exciting, Short, English |
| Expected Result | Non-empty content appears with Copy, Regenerate, Improve, Shorten, Make Professional, Make More Engaging, and Save |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Screenshot and optional network response |

## TC-002 — Generate Text with Custom Audience

| Field | Description |
|---|---|
| Test Case ID | TC-002 |
| Test Scenario | Generate text using a custom audience |
| Test Objective | Verify conditional custom-audience behavior |
| Related Requirement | REQ-004, REQ-005, REQ-006 |
| Test Type | Positive functional and validation |
| Testing Technique | Decision table and ECP |
| Priority | High |
| Preconditions | `/generate` is open |
| Test Steps | 1. Enter a valid topic.<br>2. Select Custom.<br>3. Enter “First-year design students in South Africa”.<br>4. Generate |
| Test Data | Custom audience: “First-year design students in South Africa” |
| Expected Result | Custom audience is accepted and included in generation; the API is attempted or a verified API error is displayed |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Screenshot and browser payload if accessible |

## TC-003 — Refine and Save Generated Text

| Field | Description |
|---|---|
| Test Case ID | TC-003 |
| Test Scenario | Refine existing text and save it |
| Test Objective | Verify refinement and browser history persistence |
| Related Requirement | REQ-007, REQ-020, REQ-023 |
| Test Type | Positive functional and integration |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | A valid text result exists |
| Test Steps | 1. Select Make Professional.<br>2. Wait for completion.<br>3. Confirm non-empty refined content.<br>4. Select Save.<br>5. Open `/history` |
| Test Data | Existing generated text |
| Expected Result | Loading begins and finishes; refined content is displayed; a history entry is created and visible |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Refined result and History screenshots |

## TC-004 — Reject Empty Text Topic

| Field | Description |
|---|---|
| Test Case ID | TC-004 |
| Test Scenario | Submit generation with no topic |
| Test Objective | Verify required-topic validation |
| Related Requirement | REQ-003 |
| Test Type | Negative and validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | `/generate` is open |
| Test Steps | 1. Leave topic blank.<br>2. Select Generate Content |
| Test Data | Blank and whitespace-only topic |
| Expected Result | “Please enter a content topic or idea first.” appears; no API request or result is created |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Toast screenshot and network confirmation |

## TC-005 — Reject Empty Custom Audience

| Field | Description |
|---|---|
| Test Case ID | TC-005 |
| Test Scenario | Use Custom audience without a value |
| Test Objective | Verify conditional custom-audience validation |
| Related Requirement | REQ-005 |
| Test Type | Negative and validation |
| Testing Technique | Decision table |
| Priority | High |
| Preconditions | `/generate` is open |
| Test Steps | 1. Enter a valid topic.<br>2. Select Custom.<br>3. Leave the audience blank or whitespace-only.<br>4. Generate |
| Test Data | Topic “Local farmers market”; empty audience |
| Expected Result | “Please describe your custom audience.” appears; no API request or result is created |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Toast screenshot and network confirmation |

## TC-006 — Reject Empty Image Description

| Field | Description |
|---|---|
| Test Case ID | TC-006 |
| Test Scenario | Submit image generation with no description |
| Test Objective | Verify required image-description validation |
| Related Requirement | REQ-012 |
| Test Type | Negative and validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | `/image-generator` is open |
| Test Steps | 1. Leave description blank.<br>2. Select Generate Image |
| Test Data | Blank or whitespace-only description |
| Expected Result | “Please describe the image you want.” appears; no API request, preview, or error card is created |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Toast screenshot and network confirmation |

## TC-007 — Test Repurpose Minimum-Length Boundary

| Field | Description |
|---|---|
| Test Case ID | TC-007 |
| Test Scenario | Test 19, 20, and 21-character source values |
| Test Objective | Verify the 20-character boundary |
| Related Requirement | REQ-009 |
| Test Type | Boundary, negative, and positive |
| Testing Technique | Boundary Value Analysis |
| Priority | High |
| Preconditions | `/repurpose` is open and one format is selected |
| Test Steps | 1. Enter a 19-character string and submit.<br>2. Enter a 20-character string and submit.<br>3. Enter a 21-character string and submit |
| Test Data | 19-character, exact 20-character, and 21-character strings |
| Expected Result | 19 characters fail with the minimum-length toast and make no requests; 20 and 21 characters pass validation |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Character counts, screenshots, and network evidence |

## TC-008 — Reject Repurpose with No Format

| Field | Description |
|---|---|
| Test Case ID | TC-008 |
| Test Scenario | Submit valid source without a format |
| Test Objective | Verify output-format validation |
| Related Requirement | REQ-010 |
| Test Type | Negative and validation |
| Testing Technique | Decision table |
| Priority | High |
| Preconditions | `/repurpose` is open |
| Test Steps | 1. Enter valid source text.<br>2. Deselect all formats.<br>3. Submit |
| Test Data | “A practical workshop will teach participants how to use AI responsibly.” |
| Expected Result | “Select at least one output format.” appears; no request or output cards are created |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Toast screenshot and network confirmation |

## TC-009 — Enforce History Entry Limit

| Field | Description |
|---|---|
| Test Case ID | TC-009 |
| Test Scenario | Test the 200-entry history boundary |
| Test Objective | Verify the history size limit |
| Related Requirement | REQ-022 |
| Test Type | Boundary and functional |
| Testing Technique | Boundary Value Analysis |
| Priority | Medium |
| Preconditions | Browser developer tools are available |
| Test Steps | 1. Clear History.<br>2. Create or insert 200 valid entries.<br>3. Inspect the array size.<br>4. Add one more entry.<br>5. Inspect the size and oldest/newest entries |
| Test Data | 201 valid history entries |
| Expected Result | Array contains 200 items before and after the 201st entry; newest item is retained and oldest is removed |
| Actual Result | Executed |
| Status | Run |
| Evidence | Timestamped console or `localStorage` screenshots<br>![TC-009 History boundary evidence](<../../Testing Evidence/Testing9.png>)<br>![TC-009 History entries evidence](<../../Testing Evidence/Testing9..png>) |

## TC-010 — Filter and Route Prompt Library

| Field | Description |
|---|---|
| Test Case ID | TC-010 |
| Test Scenario | Filter prompts and route to Generate |
| Test Objective | Verify prompt filtering and navigation |
| Related Requirement | REQ-017, REQ-018, REQ-019 |
| Test Type | Functional and navigation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | Medium |
| Preconditions | `/prompt-library` is reachable |
| Test Steps | 1. Select Social Media.<br>2. Verify only matching content.<br>3. Select All.<br>4. Select Use Prompt on Social Media Caption.<br>5. Verify `/generate` |
| Test Data | Social Media category |
| Expected Result | Filter works, All restores the library, and Use Prompt opens `/generate` |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Filter and destination screenshots |

## TC-011 — View, Copy, and Delete History Entry

| Field | Description |
|---|---|
| Test Case ID | TC-011 |
| Test Scenario | Manage a text History entry |
| Test Objective | Verify view, copy, and delete behavior |
| Related Requirement | REQ-021, REQ-023 |
| Test Type | Functional and workflow |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | At least one text history entry exists |
| Test Steps | 1. Open `/history`.<br>2. Select View.<br>3. Inspect content and prompt.<br>4. Select Copy content.<br>5. Close dialog.<br>6. Select Delete |
| Test Data | Existing text entry |
| Expected Result | Dialog displays content/prompt; copy writes to clipboard and shows feedback; delete removes the entry |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Dialog, clipboard, toast, and after-delete screenshots |

## TC-012 — Desktop and Mobile Navigation

| Field | Description |
|---|---|
| Test Case ID | TC-012 |
| Test Scenario | Navigate all primary routes in two layouts |
| Test Objective | Verify routing and responsive menu behavior |
| Related Requirement | REQ-001, REQ-025 |
| Test Type | Usability, compatibility, and navigation |
| Testing Technique | State transition and exploratory |
| Priority | Medium |
| Preconditions | Desktop and mobile views are available |
| Test Steps | 1. Use desktop sidebar to open every primary route.<br>2. Switch to mobile view.<br>3. Open Menu and navigate to every primary route |
| Test Data | `/`, `/generate`, `/image-generator`, `/repurpose`, `/prompt-library`, `/history`, `/about` |
| Expected Result | Routes render, active desktop route is represented, mobile menu opens/closes, and navigation succeeds |
| Actual Result | Executed |
| Status | Run |
| Evidence | Desktop/mobile screenshots and route evidence<br>![TC-012 dashboard mobile view](<../../Testing Evidence/Testing12.png>)<br>![TC-012 generate mobile view](<../../Testing Evidence/Testing12.0.png>)<br>![TC-012 image generator mobile view](<../../Testing Evidence/Testing12.1.png>)<br>![TC-012 repurpose mobile view](<../../Testing Evidence/Testing12.2.png>)<br>![TC-012 prompt library mobile view](<../../Testing Evidence/Testing12.3.png>)<br>![TC-012 history mobile view](<../../Testing Evidence/Testing 12.4.png>)<br>![TC-012 about mobile view](<../../Testing Evidence/Testing 12.5.png>) |

## TC-013 — Handle Network Failure During Text Generation

| Field | Description |
|---|---|
| Test Case ID | TC-013 |
| Test Scenario | Generate text while the browser is offline |
| Test Objective | Verify that a failed generation request is reported and the page recovers without changing Lovable configuration |
| Related Requirement | REQ-006 |
| Test Type | Negative, integration, reliability |
| Testing Technique | Fault injection |
| Priority | High |
| Preconditions | `/generate` is open, the page is loaded, and browser developer tools are available |
| Test Steps | 1. Open the browser's Network panel.<br>2. Enable the Offline network condition without closing or reloading the page.<br>3. Enter a valid topic.<br>4. Select Generate Content.<br>5. Observe the error and loading state.<br>6. Disable Offline and verify the page remains usable |
| Test Data | Topic “Student study tips” |
| Expected Result | The request fails gracefully; “Something went wrong while generating. Please try again.” appears; loading ends; no generated result is shown; the page remains usable after reconnecting |
| Actual Result | Executed |
| Status | Run |
| Evidence | Screenshot of the error toast and network failure; screenshot after reconnecting<br>![TC-013 offline network condition](<../../Testing Evidence/Testing13.1.png>)<br>![TC-013 generation error toast](<../../Testing Evidence/Testing13.png>) |

## TC-014 — Simulate Browser Storage Failure

| Field | Description |
|---|---|
| Test Case ID | TC-014 |
| Test Scenario | Save History while storage fails |
| Test Objective | Verify graceful storage failure |
| Related Requirement | REQ-020, REQ-023 |
| Test Type | Negative, reliability, and integration |
| Testing Technique | Fault injection |
| Priority | Medium |
| Preconditions | Developer tools can safely simulate storage failure |
| Test Steps | 1. Generate valid text.<br>2. Disable or override `localStorage.setItem`.<br>3. Select Save.<br>4. Restore storage |
| Test Data | One valid generated text item |
| Expected Result | Application does not crash or show false success; failure is surfaced; normal operation resumes after restore |
| Actual Result | Executed |
| Status | Run |
| Evidence | Console, UI, and browser-state screenshots<br>![TC-014 browser storage failure](<../../Testing Evidence/Testing 14.png>) |

## TC-015 — Handle Interrupted Image Stream

| Field | Description |
|---|---|
| Test Case ID | TC-015 |
| Test Scenario | Generate an image with partial events but no completed event |
| Test Objective | Verify incomplete-stream handling |
| Related Requirement | REQ-015, REQ-016 |
| Test Type | Negative, integration, and reliability |
| Testing Technique | Fault injection and state transition |
| Priority | High |
| Preconditions | Controlled image response is available |
| Test Steps | 1. Enter a valid image description.<br>2. Select Generate Image.<br>3. Send partial event without completion.<br>4. Observe loading/error state |
| Test Data | “Big Maskandi festival with a South African outdoor stage and colourful lights” |
| Expected Result | Loading ends; partial or error state is clear; no false final/downloadable state is retained; optimised prompt remains copyable |
| Actual Result | NOT EXECUTED |
| Status | NOT RUN |
| Evidence | Network stream and UI screenshots |

---
