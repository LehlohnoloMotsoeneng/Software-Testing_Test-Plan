# Test Cases

## Exactly 15 Test Cases

### TC-001 – Email Route and Default State

| Field | Description |
|---|---|
| Test Case ID | TC-001 |
| Test Scenario | Verify the Email page loads with the correct default state |
| Test Objective | Confirm the primary workflow is available |
| Related Requirement | R-001, R-004, R-007, R-008 |
| Test Type | Functional, positive |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Application is running at `/` |
| Test Steps | 1. Open `/`.<br>2. Observe the title and controls.<br>3. Confirm the email type, tone, and length |
| Test Data | No custom input |
| Expected Result | Quill Email is visible, Meeting Request/Formal/Medium are selected, and Compose and Draft sections are visible |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Full-page screenshot ![TC-001 email default](../07-Test-Results/Evidence/TC-001.png) |

### TC-002 – Social Route and Default State

| Field | Description |
|---|---|
| Test Case ID | TC-002 |
| Test Scenario | Verify Social Post route and defaults |
| Test Objective | Confirm social-specific controls load |
| Related Requirement | R-002, R-005, R-007, R-008 |
| Test Type | Functional, navigation |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Application is running |
| Test Steps | 1. Open `/social`.<br>2. Observe the heading and fields.<br>3. Confirm default type, tone, and length |
| Test Data | No custom input |
| Expected Result | Quill · Social Post is visible; Announcement/Friendly/Short are selected; Platform, Audience, and Author/brand are visible |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot of `/social` ![TC-002 social default](../07-Test-Results/Evidence/TC-002.png) |

### TC-003 – Blog Route and Default State

| Field | Description |
|---|---|
| Test Case ID | TC-003 |
| Test Scenario | Verify Blog Post route and defaults |
| Test Objective | Confirm article-specific controls load |
| Related Requirement | R-003, R-006, R-007, R-008 |
| Test Type | Functional, navigation |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Application is running |
| Test Steps | 1. Open `/blog`.<br>2. Observe the heading and fields.<br>3. Confirm default type, tone, and length |
| Test Data | No custom input |
| Expected Result | Quill · Blog Post is visible; How-To Guide/Friendly/Long are selected; Publication/blog, Audience, and Author byline are visible |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot of `/blog` ![TC-003 blog default](../07-Test-Results/Evidence/TC-003.png) |

### TC-004 – Mandatory Purpose Validation

| Field | Description |
|---|---|
| Test Case ID | TC-004 |
| Test Scenario | Generate with an empty purpose |
| Test Objective | Verify purpose is mandatory |
| Related Requirement | R-009 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Partitioning |
| Priority | High |
| Preconditions | Email page open and Purpose empty |
| Test Steps | 1. Leave Purpose empty.<br>2. Select Generate Email |
| Test Data | Purpose = empty string |
| Expected Result | No AI request is sent; `Tell us the purpose first.` is displayed; no draft is created |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot and network history ![TC-004 empty purpose](../07-Test-Results/Evidence/TC-004.png) |

### TC-005 – Whitespace-Only Purpose

| Field | Description |
|---|---|
| Test Case ID | TC-005 |
| Test Scenario | Generate with whitespace-only purpose |
| Test Objective | Verify whitespace is not accepted |
| Related Requirement | R-009 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence and boundary testing |
| Priority | High |
| Preconditions | Email page open |
| Test Steps | 1. Enter spaces or tabs in Purpose.<br>2. Select Generate Email |
| Test Data | `   ` or `\t\t` |
| Expected Result | `Tell us the purpose first.` is displayed and no draft is generated |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot of field and toast ![TC-005 whitespace purpose](../07-Test-Results/Evidence/TC-005.png) |

### TC-006 – Missing AI Configuration

| Field | Description |
|---|---|
| Test Case ID | TC-006 |
| Test Scenario | Generate without an API key |
| Test Objective | Verify user-facing AI configuration error |
| Related Requirement | R-014 |
| Test Type | Negative, integration |
| Testing Technique | Error handling |
| Priority | High |
| Preconditions | `LOVABLE_API_KEY` is absent |
| Test Steps | 1. Open `/`.<br>2. Enter `Request a meeting` in Purpose.<br>3. Select Generate Email |
| Test Data | Purpose = `Request a meeting` |
| Expected Result | `AI is not configured for this app.` is displayed and the draft remains empty or unchanged |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot and server log ![TC-006 missing AI configuration](../07-Test-Results/Evidence/TC-006.png) |

### TC-007 – Recipient Boundary at 200 Characters

| Field | Description |
|---|---|
| Test Case ID | TC-007 |
| Test Scenario | Verify 200-character recipient |
| Test Objective | Confirm the maximum valid recipient length |
| Related Requirement | R-015, R-016 |
| Test Type | Validation, integration |
| Testing Technique | Boundary Value Analysis |
| Priority | Medium |
| Preconditions | Valid purpose and available AI service |
| Test Steps | 1. Enter 200 characters in Recipient name.<br>2. Enter a valid purpose.<br>3. Select Generate Email |
| Test Data | `A` repeated 200 times |
| Expected Result | Recipient passes server validation and generation proceeds |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot and request payload ![TC-007 recipient 200 characters](../07-Test-Results/Evidence/TC-007.png) |

### TC-008 – Recipient Boundary at 201 Characters

| Field | Description |
|---|---|
| Test Case ID | TC-008 |
| Test Scenario | Verify rejection of 201-character recipient |
| Test Objective | Confirm server limit enforcement |
| Related Requirement | R-016 |
| Test Type | Negative, validation |
| Testing Technique | Boundary Value Analysis |
| Priority | High |
| Preconditions | Valid purpose entered |
| Test Steps | 1. Enter 201 characters in Recipient name.<br>2. Enter `Request a meeting` in Purpose.<br>3. Select Generate Email |
| Test Data | `A` repeated 201 times |
| Expected Result | Server rejects the input and no AI draft is returned |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Request response and application feedback ![TC-008 recipient 201 characters](../07-Test-Results/Evidence/TC-008.png) |

### TC-009 – Purpose and Details Boundaries

| Field | Description |
|---|---|
| Test Case ID | TC-009 |
| Test Scenario | Verify purpose and details boundaries |
| Test Objective | Confirm 2,000-purpose and 4,000-details limits |
| Related Requirement | R-016 |
| Test Type | Validation |
| Testing Technique | Boundary Value Analysis |
| Priority | High |
| Preconditions | Server validation observable |
| Test Steps | 1. Enter exactly 2,000 purpose characters and 4,000 details characters.<br>2. Submit.<br>3. Repeat with 2,001 purpose characters and 4,001 details characters |
| Test Data | `P` × 2,000/2,001 and `D` × 4,000/4,001 |
| Expected Result | Values at the limits pass validation; one-character-over values are rejected |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Valid and invalid request captures ![TC-009 valid boundary](../07-Test-Results/Evidence/TC-009%20Valid.png) ![TC-009 invalid boundary](../07-Test-Results/Evidence/TC-009%20Invalid.png) |

### TC-010 – Apply a Meeting Request Prompt

| Field | Description |
|---|---|
| Test Case ID | TC-010 |
| Test Scenario | Apply an email library prompt |
| Test Objective | Verify form population and library closure |
| Related Requirement | R-010 |
| Test Type | Functional, positive |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Email page open |
| Test Steps | 1. Open Prompt Library.<br>2. Select `Intro call with a prospect` |
| Test Data | Prompt `mr-1` |
| Expected Result | Library closes; Meeting Request, purpose, details, Direct, and Short are populated; success toast names the prompt |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Before-and-after screenshots ![TC-010 meeting request prompt](../07-Test-Results/Evidence/TC-010.png) |

### TC-011 – Filter the Prompt Library

| Field | Description |
|---|---|
| Test Case ID | TC-011 |
| Test Scenario | Filter email prompts by category |
| Test Objective | Confirm filter results |
| Related Requirement | R-010 |
| Test Type | Functional |
| Testing Technique | Decision table |
| Priority | Medium |
| Preconditions | Email Prompt Library open |
| Test Steps | 1. Select All.<br>2. Select Meeting Request.<br>3. Select Thank You.<br>4. Select Business Inquiry |
| Test Data | All and three email categories |
| Expected Result | All shows six prompts; each category shows two prompts |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot of each filter ![TC-011 all prompts](../07-Test-Results/Evidence/TC-011%20All.png) ![TC-011 meeting request filter](../07-Test-Results/Evidence/TC-011Meeting%20request.png) ![TC-011 thank you filter](../07-Test-Results/Evidence/TC-011%20Thank%20you.png) ![TC-011 business library filter](../07-Test-Results/Evidence/TC-011%20Business%20Library.png) |

### TC-012 – Clear Form and Draft

| Field | Description |
|---|---|
| Test Case ID | TC-012 |
| Test Scenario | Clear form and generated draft |
| Test Objective | Verify complete reset behavior |
| Related Requirement | R-013 |
| Test Type | Functional |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Form has values and a draft is visible |
| Test Steps | 1. Populate the form and create a draft.<br>2. Select Clear |
| Test Data | Completed email form |
| Expected Result | Email defaults return, Purpose and Details clear, draft is removed, and draft actions disappear |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Before-and-after screenshots ![TC-012 clear before](../07-Test-Results/Evidence/TC-012%20Before.png) ![TC-012 clear after](../07-Test-Results/Evidence/TC-012%20After.png) |

### TC-013 – Copy Generated Draft

| Field | Description |
|---|---|
| Test Case ID | TC-013 |
| Test Scenario | Copy an AI-generated draft |
| Test Objective | Verify clipboard integration and feedback |
| Related Requirement | R-011 |
| Test Type | Functional, integration |
| Testing Technique | Error handling |
| Priority | High |
| Preconditions | AI configured and draft exists |
| Test Steps | 1. Generate an email.<br>2. Select Copy.<br>3. Paste clipboard content into plain text |
| Test Data | Purpose = `Thank the interviewer and restate my interest` |
| Expected Result | `Draft copied to clipboard.` appears and pasted text matches the displayed draft |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Screenshot and clipboard paste ![TC-013 copy message](../07-Test-Results/Evidence/TC-013-copy-message.png) ![TC-013 clipboard paste](../07-Test-Results/Evidence/TC-013-paste.png) |

### TC-014 – Regenerate Current Draft

| Field | Description |
|---|---|
| Test Case ID | TC-014 |
| Test Scenario | Regenerate using current form values |
| Test Objective | Verify repeat generation and loading feedback |
| Related Requirement | R-012 |
| Test Type | Functional, integration |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Existing draft and valid AI configuration |
| Test Steps | 1. Generate an email.<br>2. Select Regenerate.<br>3. Observe loading and completion |
| Test Data | Existing valid form values |
| Expected Result | Loading is visible, Regenerate is disabled while pending, a complete draft replaces the old draft, and controls return to normal |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Loading/completion screenshots and response ![TC-014 original draft](../07-Test-Results/Evidence/TC-014-original-draft.png) ![TC-014 loading state](../07-Test-Results/Evidence/TC-014-loading.png) |

### TC-015 – Navigation and Mobile Layout

| Field | Description |
|---|---|
| Test Case ID | TC-015 |
| Test Scenario | Navigate routes and verify mobile layout |
| Test Objective | Confirm navigation and responsive presentation |
| Related Requirement | R-001, R-002, R-003 |
| Test Type | Navigation, usability |
| Testing Technique | State transition |
| Priority | High |
| Preconditions | Application running in desktop browser |
| Test Steps | 1. Open `/`.<br>2. Navigate to Social, Blog, and Email.<br>3. Set viewport to 375 × 844.<br>4. Scroll through the page |
| Test Data | `/`, `/social`, `/blog` |
| Expected Result | Correct format-specific route loads, panels stack vertically, and no horizontal overflow occurs |
| Actual Result | EXECUTED |
| Status | RUN |
| Evidence | Desktop/mobile screenshots and viewport measurement ![TC-015 desktop email](../07-Test-Results/Evidence/TC-015-desktop-email.png) ![TC-015 desktop social](../07-Test-Results/Evidence/TC-015-desktop-social.png) ![TC-015 desktop blog](../07-Test-Results/Evidence/TC-015-desktop-blog.png) ![TC-015 mobile email](../07-Test-Results/Evidence/TC-015-mobile-email.png) ![TC-015 mobile social](../07-Test-Results/Evidence/TC-015-mobile-social.png) ![TC-015 mobile blog](../07-Test-Results/Evidence/TC-015-mobile-blog.png) |
