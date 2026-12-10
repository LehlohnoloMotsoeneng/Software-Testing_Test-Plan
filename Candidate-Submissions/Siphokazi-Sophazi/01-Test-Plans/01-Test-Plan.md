# Software Quality Assurance and Testing Practical Assessment

## Project: ContentFlow AI

**Status:** Test plan and test assets prepared; TC-009 and TC-012 through TC-014 have been run and evidence submitted. Other tests have not been executed.

No test is marked PASS or FAIL. No defect or execution evidence is fabricated.

---

## Phase 1: Application Analysis

### 1.1 Application Overview

- **Application name:** ContentFlow AI
- **Purpose:** Generate, refine, repurpose, and save AI-generated text and images.
- **Intended users:** Students, content creators, marketers, professionals, and users of reusable prompt templates.
- **Main features:** Text generation and refinement, real AI image generation, content repurposing, prompt library, prompt optimisation, history, and responsive navigation.
- **Technology stack:** React 19, TanStack Start, TanStack Router, TanStack React Query, TypeScript, Vite, Tailwind CSS, Radix UI, Zod, and browser `localStorage`.
- **Database:** No database is implemented. Data is stored in browser `localStorage`.
- **Architecture:** React client routes communicate with TanStack server functions or server API handlers. AI credentials remain on the server.
- **External services:** Lovable AI Gateway text model `google/gemini-3.7-flash` and image model `openai/gpt-image-2`.

### 1.2 Main Modules

| Module | User actions | Inputs | Confirmed behaviour |
|---|---|---|---|
| Dashboard | Navigate and review activity | None | Displays primary routes and saved-content statistics |
| Generate Content | Configure and generate/refine text | Topic, type, platform, audience, custom audience, tone, length, language | Validates the topic and custom audience, calls the text API, displays/refines content, and can save it |
| Image Generator | Configure and generate an image | Description, image type, optional fields, style, ratio, mood | Builds an image prompt, streams a preview, supports download/save, and reports failures |
| Repurpose Content | Enter source content and select formats | Source content and output formats | Requires at least 20 characters and at least one format |
| Prompt Library | Filter prompts and open the relevant module | Category selection | Displays prompts and the Prompt Lab comparison |
| History | View, copy, download, delete, and clear entries | Existing history items | Uses browser `localStorage` and retains at most 200 entries |
| About Project | Read project information | None | Displays static project purpose and feature information |

### 1.3 Assumptions and Unclear Requirements

- No maximum length is implemented for text topics or repurposed source content.
- No character limit is implemented for image descriptions.
- Image sub-fields are optional.
- AI output wording and factual accuracy are not predetermined.
- No authentication or server-side history is implemented.
- Browser compatibility targets and accessibility conformance targets are not documented.
- Minimum performance targets are not documented.
- Valid external API credentials and internet access are required.

---

## Phase 2: Testing Strategy

### 2.1 Requirements Analysis

| Requirement ID | Requirement description | Module | Source/evidence | Testable? |
|---|---|---|---|---|
| REQ-001 | Dashboard shall provide navigation to all primary modules | Dashboard | `src/components/AppShell.tsx` | Yes |
| REQ-002 | Dashboard shall report saved-content counts | Dashboard | `src/routes/index.tsx`, `src/lib/history.ts` | Yes |
| REQ-003 | Generate Content shall require a topic | Generate | `src/routes/generate.tsx` | Yes |
| REQ-004 | Generate Content shall allow configuration selection | Generate | `src/routes/generate.tsx` | Yes |
| REQ-005 | Custom audience shall require a description | Generate | `src/routes/generate.tsx` | Yes |
| REQ-006 | Generate Content shall call the text AI service | Generate | `src/lib/ai.functions.ts` | Yes |
| REQ-007 | Generated text shall provide copy, regenerate, refinement, and save actions | Generate | `src/routes/generate.tsx` | Yes |
| REQ-008 | Refinement shall preserve the selected language and original meaning | Generate | `src/routes/generate.tsx` | Partially |
| REQ-009 | Repurpose source shall require at least 20 characters | Repurpose | `src/routes/repurpose.tsx` | Yes |
| REQ-010 | Repurpose shall require at least one output format | Repurpose | `src/routes/repurpose.tsx` | Yes |
| REQ-011 | Repurpose shall create individual successful results | Repurpose | `src/routes/repurpose.tsx` | Yes |
| REQ-012 | Image Generator shall require a description | Image | `src/routes/image-generator.tsx` | Yes |
| REQ-013 | Image Generator shall provide type, style, ratio, and mood settings | Image | `src/routes/image-generator.tsx` | Yes |
| REQ-014 | Poster and social prompts shall include typography guidance | Image | `buildPrompt()` in `src/routes/image-generator.tsx` | Yes |
| REQ-015 | Successful image generation shall support preview, download, and save | Image | `src/routes/image-generator.tsx` | Yes |
| REQ-016 | Image failure shall show an error and prompt-copy option | Image | `src/routes/image-generator.tsx` | Yes |
| REQ-017 | Prompt Library shall support category filtering | Prompt Library | `src/routes/prompt-library.tsx` | Yes |
| REQ-018 | Prompt Library shall route prompts to the relevant module | Prompt Library | `src/routes/prompt-library.tsx` | Yes |
| REQ-019 | Prompt Lab shall compare basic and optimised prompts | Prompt Library | `src/lib/prompts.ts` | Yes |
| REQ-020 | Content and images shall be saveable in History | History | `src/lib/history.ts` | Yes |
| REQ-021 | History shall support view, copy, download, delete, and clear | History | `src/routes/history.tsx` | Yes |
| REQ-022 | History shall retain at most 200 entries | History | `src/lib/history.ts` | Yes |
| REQ-023 | History shall be browser-local and require no account | History | Browser `localStorage` | Yes |
| REQ-024 | The AI key shall remain server-side | Integration | Server functions and API handler | Yes |
| REQ-025 | Mobile navigation shall be accessible | Navigation | `src/components/AppShell.tsx` | Yes |

### 2.2 Testing Approach

- **Black-box testing:** Validate navigation, generation, repurposing, history, validation, integration, and UI behaviour through the browser.
- **Positive testing:** Valid topics, custom audiences, source text, image descriptions, and history operations.
- **Negative testing:** Empty topics, empty custom audiences, blank image descriptions, no repurpose format, network failure during generation, and storage failure.
- **Equivalence Class Partitioning:** Repurpose input below 20 and at/above 20 characters; predefined versus custom audiences; success versus API failure.
- **Boundary Value Analysis:** 19, 20, and 21 repurpose characters; 200-history-entry boundary.
- **Decision tables:** Topic validity and custom-audience validity combinations.
- **State transitions:** Idle/loading/result/error, history empty/populated, and navigation states.
- **White-box testing:** Source inspection identifies validation, prompt construction, storage, text API, and image-stream branches. Statement, branch, CFG, and path coverage must not be claimed until executed and measured.

### 2.3 Testing Levels

| Level | Applicability |
|---|---|
| Unit | Prompt construction, validation, history storage, and stream parsing |
| Integration | Lovable text/image APIs and browser storage |
| System | Complete workflows through the browser |
| Acceptance | Implementation against documented project goals |
| Regression | Retest generation, repurpose, history, image, and navigation after fixes |

### 2.4 Non-Functional Testing

| Area | Planned opportunity |
|---|---|
| Usability | Clarity, feedback, loading, navigation, and mobile layout |
| Compatibility | Desktop/mobile browsers, clipboard, and downloads |
| Performance | Page and response behavior without undocumented numerical targets |
| Security | API-key exposure, browser storage, and response handling |
| Reliability | Missing API key, quota failure, interrupted streams, and storage failure |
| Accessibility | Labels, keyboard use, alternative text, and dialogs |

### 2.5 Scope

| Category | Description |
|---|---|
| In scope | Core modules, validation, API integrations, history, navigation, clipboard, downloads, responsive behavior, and error handling |
| Out of scope | Penetration testing, load testing, databases, authentication, billing, model training, and production deployment |
| Test environment | Windows, Chromium-based browser, local development server, internet, Lovable API configuration, and browser `localStorage` |
| Test data | Valid/invalid topics, 19/20/21-character strings, custom audience, image description, and history entries |
| Entry criteria | Application starts, routes load, API key is configured, test browser works, and evidence folders exist |
| Exit criteria | All 15 tests are executed or justified as blocked, evidence is recorded, and RTM is reviewed |
| Risks | External API instability, quota exhaustion, nondeterministic output, storage limitations, network interruption |
| Deliverables | Test plan, 15 test cases, execution sheet, defect log, RTM, final report, mentor guide |

---

## Phase 3: Test Plan

### 3.1 Test Plan Title

ContentFlow AI Software Testing Practical Assessment

### 3.2 Introduction

The plan evaluates the application without modifying source code or configuration. Testing covers core workflows, validation, integration, error handling, storage, and responsive behavior.

### 3.3 Objectives

- Confirm implemented requirements
- Detect defects in validation and workflows
- Verify text/image integrations
- Verify browser history operations
- Assess navigation and error feedback
- Produce reproducible evidence and traceability

### 3.4 Testing Types

Functional, negative, boundary, validation, integration, UI, compatibility, reliability, regression, and basic security-related functional testing.

### 3.5 Test Environment

| Item | Planned value |
|---|---|
| Operating system | Windows |
| Primary browser | Chromium-based current browser |
| Application mode | Local development server |
| Startup command | `npm run dev` |
| Network | Internet access |
| API | Lovable text and image configuration |
| Storage | Browser `localStorage` |

### 3.6 Entry and Exit Criteria

**Entry:** Dependencies are installed, routes are reachable, API configuration is confirmed, and evidence capture is ready.

**Exit:** All 15 tests are executed or marked BLOCKED with rationale, evidence is stored, defects are logged, and requirements coverage is reviewed.

### 3.7 Risks and Mitigation

Missing API configuration may block API tests. API quota exhaustion and network interruption may require repeat attempts. AI nondeterminism requires structural rather than exact-wording comparisons. Storage failure must be recorded in browser context. Clipboard restrictions must be noted.

### 3.8 Defect Management

Lifecycle: **New → Assigned → In Progress → Fixed → Retest → Closed**.

Failing retests return the defect to In Progress or reopen it. A defect is closed only after the original scenario passes with evidence.

### 3.9 Roles

- Tester: execute tests and collect evidence
- Mentor: review methodology and results
- Application owner: confirm environment and fix defects

### 3.10 Deliverables

Test plan, 15 test cases, execution sheet, defect log, RTM, final report, and mentor guide.

---
