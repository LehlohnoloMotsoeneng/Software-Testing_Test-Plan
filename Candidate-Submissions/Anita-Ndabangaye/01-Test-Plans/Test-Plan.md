# Test Plan

## Application Analysis

## 1.1 Application Overview

| Item | Finding |
|---|---|
| Application name | Quill – The Correspondence Studio |
| Purpose | Generate email, social media, and blog drafts using AI |
| Intended users | Professionals, businesses, job seekers, marketers, bloggers, and content authors |
| Main functionality | Configure a document, enter context, apply prompts, generate a draft, copy, regenerate, or clear |
| Frontend | React 19 with TypeScript and Tailwind CSS |
| Framework | TanStack Start and TanStack Router |
| UI libraries | Radix UI, Lucide icons, React Query, Zod |
| Database | None identified |
| Architecture | Full-stack React application with browser UI and server-side AI generation |
| External service | Lovable OpenAI-compatible AI Gateway |
| AI model | `google/gemini-2.5-flash` |
| External assets | Google Fonts for Fraunces and Inter |

Evidence: [README.md](../../README.md), [src/routes/index.tsx](../../src/routes/index.tsx), [src/routes/social.tsx](../../src/routes/social.tsx), [src/routes/blog.tsx](../../src/routes/blog.tsx), [src/lib/email.functions.ts](../../src/lib/email.functions.ts), and [src/lib/prompt-library.ts](../../src/lib/prompt-library.ts).

## 1.2 Application Functionality

### Email Generator

- **Types:** Meeting Request, Thank You, and Business Inquiry
- **Inputs:** Recipient name, recipient role/company, sender name, purpose, key details, tone, and length
- **Output:** Subject, greeting, email body, and sign-off
- **Defaults:** Meeting Request, Formal, and Medium
- **Mandatory rule:** Purpose cannot be empty or whitespace-only

### Social Post Generator

- **Types:** Announcement, Product Launch, Milestone, Insight, and Engagement Question
- **Inputs:** Platform, audience, author/brand, purpose, key details, tone, and length
- **Output:** A social post with a strong hook, call to action, and 3–5 hashtags
- **Defaults:** Announcement, Friendly, and Short

### Blog Post Generator

- **Types:** How-To Guide, Listicle, Opinion Piece, Case Study, and Announcement
- **Inputs:** Publication/blog, audience, author byline, purpose, key details, tone, and length
- **Output:** Title, introduction, structured headings, body, and closing takeaway
- **Defaults:** How-To Guide, Friendly, and Long

### Prompt Library

The library filters prompts by format and document type. Applying a prompt fills the type, purpose, details, tone, and length.

### Draft Actions

- **Copy:** Writes draft text to the browser clipboard.
- **Regenerate:** Calls the generation operation with the current form state.
- **Clear:** Restores empty form defaults and removes the draft.

### AI Server

The server validates supported format, document type, purpose, tone, length, and field limits. Missing configuration returns `AI is not configured for this app.`.

## 1.3 Confirmed Input Limits

| Field | Maximum |
|---|---:|
| Recipient, platform, or publication | 200 characters |
| Recipient role or audience | 200 characters |
| Sender or author name | 200 characters |
| Purpose | 2,000 characters |
| Key details | 4,000 characters |

## 1.4 Confirmed Requirements

| Requirement ID | Description | Module | Source/Evidence | Testable? |
|---|---|---|---|---|
| R-001 | Email Generator route | Email | `/` route | Yes |
| R-002 | Social Post Generator route | Social | `/social` route | Yes |
| R-003 | Blog Post Generator route | Blog | `/blog` route | Yes |
| R-004 | Email types: Meeting Request, Thank You, Business Inquiry | Email | prompt library | Yes |
| R-005 | Social types: Announcement, Product Launch, Milestone, Insight, Engagement Question | Social | prompt library | Yes |
| R-006 | Blog types: How-To, Listicle, Opinion, Case Study, Announcement | Blog | prompt library | Yes |
| R-007 | Tones: Formal, Friendly, Direct, Warm, Persuasive | Shared | prompt library | Yes |
| R-008 | Lengths: Short, Medium, Long | Shared | prompt library | Yes |
| R-009 | Purpose is mandatory and whitespace-only input is invalid | Shared | [src/components/ComposerPage.tsx](../../src/components/ComposerPage.tsx) | Yes |
| R-010 | Prompt Library filters and applies prompts | Shared | PromptLibraryDialog | Yes |
| R-011 | Generated drafts can be copied | Shared | ComposerPage | Yes |
| R-012 | Generated drafts can be regenerated | Shared | ComposerPage | Yes |
| R-013 | Form and draft can be cleared | Shared | ComposerPage | Yes |
| R-014 | AI and server errors are displayed as toasts | Shared | email server function | Yes |
| R-015 | Optional fields submit as empty strings when omitted | Shared | Zod input schema | Yes |
| R-016 | Server field lengths are enforced | Shared | Zod input schema | Yes |
| R-017 | Email output starts with a subject and includes a greeting and sign-off | Email | AI system prompt | Yes |
| R-018 | Social output uses a hook, call to action, and 3–5 hashtags | Social | AI system prompt | Yes |
| R-019 | Blog output uses a title, introduction, headings, and closing takeaway | Blog | AI system prompt | Yes |
| R-020 | AI output must not invent facts and must use placeholders | Shared | AI system prompts | Requires live execution |

## 1.5 Unclear Requirements and Assumptions

- Exact AI wording is non-deterministic.
- Word-count ranges are instructions to the model, not guaranteed limits.
- Clipboard behavior depends on browser permissions and secure-context support.
- AI availability could not be confirmed because a local API key was unavailable.
- No formal browser support, accessibility, security, performance, or response-time requirement was identified.
- No database or authentication implementation was identified.

## 1.6 Runtime Inspection Findings

The application was opened locally at `http://localhost:8080/`.

Confirmed observations:

- Email, Social Post, and Blog Post routes loaded.
- Email defaults were Meeting Request, Formal, and Medium.
- Social defaults were Announcement, Friendly, and Short.
- Blog defaults were How-To Guide, Friendly, and Long.
- The Email library displayed six prompts.
- Applying a prompt populated the corresponding fields.
- An empty purpose displayed `Tell us the purpose first.`
- A valid purpose with no API key displayed `AI is not configured for this app.`
- The 375-pixel viewport had no observed horizontal overflow.

## Testing Scope and Strategy

## 2.1 Black-Box Testing

Black-box testing is the primary approach because it validates user-visible behavior without depending on implementation details.

| Technique | Application |
|---|---|
| Functional testing | Generation, navigation, prompts, and draft actions |
| Positive testing | Valid form submissions |
| Negative testing | Empty purpose and oversized fields |
| Equivalence Partitioning | Valid, invalid, and whitespace-only purpose values |
| Boundary Analysis | 200/201-character, 2,000/2,001-character, and 4,000/4,001-character boundaries |
| Decision table | Mandatory and optional input combinations |
| State transition | Empty form to generation pending to draft available to cleared |

## 2.2 White-Box Testing

The source code was inspected, but statement, branch, and path coverage has not been measured. Possible areas include purpose validation, API key handling, HTTP 429/402/403 handling, clipboard success/failure, and mutation loading states.

## 2.3 Testing Levels

- **Unit:** Zod validation and UI actions
- **Integration:** Browser, server function, and AI Gateway
- **System:** Complete workflows
- **Acceptance:** README behavior and user workflows
- **Regression:** Retesting after fixes or changes

## 2.4 Non-Functional Opportunities

Usability, compatibility, performance, security, reliability, and accessibility testing are relevant, but none is claimed as completed until executed.

## 2.5 Scope

| Category | Description |
|---|---|
| In scope | Routes, form controls, prompts, generation, copy, regenerate, clear, errors, and responsive layout |
| Out of scope | Database, authentication, formal penetration testing, load testing, accessibility certification, source changes |
| Test environment | Windows, modern browser, local Vite/TanStack server, desktop and mobile viewports |
| Test data | Valid and invalid purposes, boundary lengths, names, roles, platforms, audiences, and prompts |
| Entry criteria | Server running, routes accessible, test data prepared, AI configuration status known |
| Exit criteria | All 15 tests executed or blocked, evidence recorded, defects logged |
| Risks | Missing API key, non-deterministic AI output, clipboard permissions, network failure |
| Deliverables | Test plan, cases, execution sheet, defect log, RTM, final report |

## Formal Test Plan

## 3.1 Test Plan

**Title:** Quill Software Testing Practical Assessment Test Plan

**Introduction:** This plan defines testing for the Quill AI writing application across Email, Social Post, and Blog Post workflows.

**Testing objectives:**

- Verify navigation and default states.
- Verify purpose and character-limit validation.
- Verify Prompt Library behavior.
- Verify copy, regenerate, and clear actions.
- Verify user-facing AI errors.
- Verify basic responsive behavior.
- Record reproducible evidence.

**Test environment:** Windows, local Vite/TanStack server, `http://localhost:8080/`, modern browser, and Lovable AI Gateway where configured.

**Entry criteria:** Application accessible, test data prepared, and service state known.

**Exit criteria:** Exactly 15 tests executed or blocked, with evidence and defects recorded.

**Defect lifecycle:** New → Assigned → In Progress → Fixed → Retest → Closed

A defect failing retest returns to In Progress or New and is not closed.
