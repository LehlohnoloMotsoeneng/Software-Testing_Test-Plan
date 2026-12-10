# Week 1 Test Plan — Mawethu Gym Access

**Programme:** CAPACITI — Software Testing & Quality Assurance (QA)  
**Candidate:** Kamva Maqinana  
**Application Under Test (AUT):** Mawethu Gym Access (http://localhost:5265 / deployed Render instance)  
**Date:** December 2026  

---

## 1. Objective & Scope
This test plan defines the manual testing approach for Mawethu Gym Access, covering core authentication, role-based workspaces (Admin and Front Desk / Staff), staff account creation, member registration and check-in, optional biometric face enrollment and consent handling, and public landing page navigation.

### In Scope
- Login page validation (blank username/member number/email, blank password, invalid/long credentials, error messaging, and theme toggle)
- Admin workspace (/overview) metrics display and staff account creation form validation (full name, username, recovery email, role selection, and minimum 12-character password rule)
- Front Desk / Staff workspace (/dashboard) overview metrics, check-in confirmation, and member registration form validation
- Biometric face check-in / enrollment flow (/scan?mode=enroll&memberId=5) including consent notice, camera activation, member selection, and consent withdrawal option
- Public landing page (/) layout, navigation links, and call-to-action visibility

### Out of Scope
- Automated regression suites (covered in later programme weeks)
- Load, stress, and performance benchmarking under high concurrent traffic
- Production payment gateway settlement internals

---

## 2. Testing Approach & Types
- **Functional Testing:** Verify expected user workflows, form submissions, role access, and state transitions.
- **Positive & Negative Testing:** Test valid inputs alongside blank fields, short passwords, and invalid credentials.
- **UI & Usability Testing:** Check labels, validation prompts, navigation states, layout alignment, and viewport clipping.
- **Privacy & Consent Flow Testing:** Confirm biometric consent notices, optional manual check-in fallback, and consent withdrawal controls are present and clear.

---

## 3. Test Environment & Tools
- **OS & Browser:** Windows desktop browser (Microsoft Edge)
- **Test Target:** Local development server (http://localhost:5265)
- **Tools:** Visual Studio Code, Windows PowerShell, Git & GitHub, browser screenshot capture

---

## 4. Entry & Exit Criteria
### Entry Criteria
- Application runs cleanly on localhost:5265 with login, admin, staff, enrollment, and landing routes reachable.
- Test accounts/data (such as demo admin, demo front desk, and sample member records) are available.

### Exit Criteria
- Core Week 1 test cases executed with results and screenshots recorded under 02-Manual-Testing/.
- Identified UI, validation, and layout observations logged with severity and clear reproduction steps.

---

## 5. Risks & Mitigations
- **Camera / Biometric Hardware Availability:** Use manual check-in and consent/state checks when camera framing or lighting varies.
- **Test Data State:** Reset or verify demo records between runs so counts and member selections remain predictable.
- **Sensitive Data Hygiene:** Never commit real passwords, API keys, tokens, or personal IDs to GitHub.

---

## 6. Deliverables & Traceability
- **Test Plan:** 01-Test-Plans/Week-1-Test-Plan.md
- **Manual Testing Evidence & Walkthrough:** 02-Manual-Testing/docs/Manual_Testing_Deliverables_Mawethu_Gym_Access.docx and 02-Manual-Testing/screenshots/FIG-01 through FIG-14
