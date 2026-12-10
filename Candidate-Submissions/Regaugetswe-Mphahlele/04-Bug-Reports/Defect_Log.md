# Defect Log

**Environment:** Local Vite build at `http://127.0.0.1:3000/`
**Run date:** 4 December 2026

| ID | Summary | Severity | Priority | Reproduction | Status |
|---|---|---|---|---|---|
| DEF-001 | Referenced `/manus-storage/` assets return HTTP 500 in the local build. Logo, portrait, CV, and certificate links are affected. | Major | High | Open the home page, request the CV resource, or open a certificate link. | Open — observed locally |
| DEF-002 | Page overflows horizontally by 9px at a 311px viewport. | Minor | Low | Set viewport to 311px. Document width measures 320px. No overflow was observed at 320px or wider. | Open — narrow-width observation |
| HYP-001 | A project link may fail to open in a new tab. | Minor | Medium | Select a project link and verify the destination tab. | Hypothetical — browser popup was not observable |
| HYP-002 | Keyboard focus may not be visible on a primary control. | Minor | Medium | Navigate primary controls using Tab and inspect the focus indicator. | Hypothetical — keyboard interaction blocked |
| HYP-003 | Long contact messages may be rejected or truncated. | Minor | Low | Submit a long message using an approved test endpoint. | Hypothetical — not tested |

Only DEF-001 and DEF-002 are observed findings. HYP records are examples, not confirmed defects.
