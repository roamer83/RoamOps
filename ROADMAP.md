# RoamOps — Development roadmap

Version 0.1 | 12 December 2026

Baseline: `PRODUCT_SPEC.md` v0.3, `ARCHITECTURE.md` v0.1. This is a dependency sequence, not a calendar estimate or blanket implementation authorization. Every increment requires an owner-approved work package and checkpoint. The late-January 2027 relocation/Death Valley trip is a possible shadow-mode test, not a release deadline.

| Increment | Outcome | Release/exit evidence |
|---|---|---|
| 0 — Feasibility | Prove data access, routing, time alignment, legal/risk core, staging, offline and deployability | F1–F7 evidence, blockers, proposed decisions, owner acceptance. See `SPRINT_0.md`. |
| 1 — Mode 1 Mac planner | Mission CRUD, vehicle profile, automatic/manual corridors, departure matrix, segment evidence, RRI/REH, passage charts, legal status, staging and GPX | Product A1, A2, A3, A8, A10; correct intended routes, explicit unknowns, approved rubric, repeatable tests. |
| 2 — Mode 2 iPhone operations | Offline package, GPS/manual check-in, ETA update, mission upgrades, staging contingencies, monitoring, notifications and Outrider; campsite journal on both clients | A4, A9, A11–A13 plus prior regression; real device permission/lifecycle testing, degraded-mode behavior and field shadow evaluation. |
| 3 — Expedition watch foundations (v1) | Persistent regional/authorized GPX library, weather history, preliminary screening, proactive opportunity alerts and handoff to relocation | Screening portions of A5–A7; valid/unknown coverage, authorized processing and no claim of terrain passability. |
| 4 — Full Mode 3 (later) | Validated terrain passability, trail alternatives, entry/egress, expedition camps and GPX handoff | Full A5–A7 plus independently validated suitability and legal access; operator-controlled vehicle risk tolerance. |
| 5 — COMMS (later) | Mission-specific agency contacts, repeaters, offline sheet, reviewed Yaesu model-specific export | A14, verified contact/repeater source and hardware format, backup and actual-device test. No automatic transmission. |

## Cross-cutting milestones

- Before Sprint 1: resolve or explicitly restrict the effect of missing DOT coverage; approve routing/map stack, rights, legal-rule method, risk rubric, and local development approach. If a feasibility gate is partial, owner must accept the limited scope; never treat blocked source as operational clearance.
- Before connected beta: owner authorizes Render staging, budget and identity configuration. Prove backups, restore, secrets, authentication, access isolation, monitoring and cost control. Do not expose unauthenticated APIs to the public internet.
- Before iPhone field trial: demonstrate package integrity, offline operation, stale status, location accuracy/permissions, app termination, alert duplication/latency, legal/override invariants and manual fallback. Native DOT alerts remain primary for official immediate restrictions.
- CarPlay: investigate compatible widgets/Live Activities and voice/entitlement in Sprint 0; implement as an optional Mode 2 extension after feasibility. Not a v1 release gate. Complex decisions parked/passenger only.
- Before broader EarthRoamer community: explicit IP/name clearance, licensing, multi-user privacy and security, support and qualified independent review. No mass-market scope; approximately 300 owners is a future possibility, not a capacity promise.

## Review rhythm

Owner + ChatGPT agree work package; Codex implements one increment, supplies reproducible evidence and a plain-English report; owner/ChatGPT review; owner accepts and authorizes commit/merge as applicable; update `STATUS.md` and `DECISIONS.md`. No silent scope creep. Record new ideas in the backlog below; changes to accepted requirements require explicit approval.

## Initial backlog (not authorized)

- Refined national DOT coverage and additional vehicle profiles.
- Local-only and authorized commercial camp/trail integrations; owner campsite export and optional future community reports.
- Regional terrain screening, advanced TPI and alternate off-road routes.
- Full CarPlay where approved; optional onboard telemetry and COMMS/Yaesu integration.
- Future shared EarthRoamer observations with opt-in privacy; no public signup/billing now.
