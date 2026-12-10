# Week 2 Regression Test Results — RoadReady

| Field | Details |
|---|---|
| Date | 2026-12-10 |
| Test target | Public RoadReady deployment |
| Build/fix under test | None provided |
| Status | Post-fix regression not run |

## Result

Regression testing checks that previously working behavior remains correct after a change. No RoadReady code change or fixed build was provided, so a post-fix regression run cannot be claimed.

RR-16 was checked again at narrow viewports during this QA exercise and the overflow was still observable. This is a reproduction/retest of the existing issue, **not** a post-fix regression test.

## Retest suite for after DEF-001 is fixed

| Case | Baseline result | Post-fix regression result |
|---|---|---|
| RR-01 — Landing page loads | Pass | Not Run — awaiting a fixed build |
| RR-05 — Get started opens registration | Pass | Not Run — awaiting a fixed build |
| RR-06 — I have an account opens login | Pass | Not Run — awaiting a fixed build |
| RR-09 — Empty registration is blocked | Pass | Not Run — awaiting a fixed build |
| RR-12 — Empty sign-in is blocked | Pass | Not Run — awaiting a fixed build |
| RR-16 — Mobile layout fits without horizontal overflow | Fail | Not Run after fix; issue reproduced before a fix |
| RR-17 — Landing links receive visible keyboard focus | Pass | Not Run — awaiting a fixed build |

## Entry criteria for the future regression run

- The owner identifies a deployed fix/build.
- Retest uses the same public routes and viewports, especially 375 × 812 and 320 × 720.
- Record new actual results and attach screenshots; close DEF-001 only after the overflow is resolved and related navigation still works.
