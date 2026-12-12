# RoamOps — Decision register

Version 0.1 | 12 December 2026

This is the record of owner decisions and unresolved design questions. Initial entries summarize the product discussions and architecture; the owner may revise them. Status values: ACCEPTED (owner agreed), PROPOSED (awaiting approval), OPEN (requires evidence/decision), SUPERSEDED. No implementation agent may promote a proposal to ACCEPTED without explicit owner approval. Record date, rationale, alternatives, impacts and approval reference for future ADRs. Do not erase older decisions; supersede them.

## Agreed direction

| ID | Status | Decision / rationale |
|---|---|---|
| D-001 | ACCEPTED | RoamOps mission-centric, personal-first LTi-083; eventual boutique EarthRoamer community, not mass-market. Maximize usable adventure time via informed risk, preserve human authority. |
| D-002 | ACCEPTED | Modes 1/2 first; expedition library and watches in v1, full Mode 3/COMMS later. Integrate Gaia/onX through GPX instead of replacing navigation. |
| D-003 | ACCEPTED | Automatic and manual/hybrid routing; hard constraints distinct from soft preferences. Recommend upgrades with explicit accept or stick-to-plan, no silent reroute. |
| D-004 | ACCEPTED | Default T/V/W/I weights 40/30/15/15. Show peak, cumulative, factor profile and confidence; owner assesses tradeoffs. No universal peak/cumulative preference. Separate legal findings, operational assessment and operator override. |
| D-005 | ACCEPTED | Weather passage-window plots with entry/exit, ETA and configurable thresholds; expose weather margin and uncertainty. Monitor future missions while clients closed, subject to data rights and service availability. |
| D-006 | ACCEPTED | Camp hierarchy per product §5.1, >1 to 5 road miles preferred for dispersed sites; private campsite journal; modular authorized commercial integrations. |
| D-007 | ACCEPTED | Hybrid cloud + offline-capable native Mac/iPhone; do not assume Starlink. Plan CarPlay extension. |
| D-008 | ACCEPTED | Render initial hosting; portable Docker deployment. No account provisioning or spending authorized by this decision. |
| D-009 | ACCEPTED | Outrider working advisor name; trademark/name clearance before distribution. |
| D-010 | ACCEPTED | Repository `roamer83/RoamOps`, private, dedicated. Product owner controls scope; Codex implements; ChatGPT reviews supplied evidence. |

## Baselines and proposed technical defaults

| ID | Status | Decision / validation |
|---|---|---|
| D-011 | ACCEPTED (working product baseline) | PRODUCT_SPEC v0.3, as committed by owner. Amend through review. |
| D-012 | PROPOSED / confirmation pending | ARCHITECTURE v0.1; owner requested preparation of development package. Confirm the exact architecture baseline in repository and authorize WP0 before implementation. Individual candidate technologies remain provisional. |
| D-013 | PROPOSED | Modular monolith, Python/FastAPI/Pydantic/SQLAlchemy/Alembic, Postgres/PostGIS, shared SwiftUI/Swift Charts/SQLite, REST/OpenAPI. Validate local setup and version compatibility. |
| D-014 | PROPOSED | OSM-derived geography; MapLibre renderer and Valhalla routing candidates. Verify native Mac support, offline rights, actual intended corridors and vehicle restrictions before adoption. |
| D-015 | PROPOSED | OpenAI API advisor adapter; deterministic risk/legal engine independent of AI. Identity OIDC + PKCE; vendor and data processing terms still open. |

## Open decisions / questions for feasibility

| ID | Owner decision or evidence needed | Gate |
|---|---|---|
| O-001 | Actual vehicle rated GVWR, dimensions, axle loads, tire tread, carried chain gear and fuel model; loaded GVW ≈18,000 lb is not GVWR. Do not guess. | F2/F4/F5 |
| O-002 | Effective-dated CO carry/activated chain rules and other jurisdiction applicability, authoritative coverage and review. No inferred RV exemption. | F1/F4 |
| O-003 | Official DOT access and completeness (CO/WY/UT/NM/AZ), weather products and historical availability, credentials and terms. | F1 |
| O-004 | Mac/iPhone OS/hardware, Xcode/toolchain, native renderer, licensed offline tiles, routing provider and map/data budget. | F2 |
| O-005 | Ordinal risk rubrics, independent HOLD triggers, confidence/coverage criteria, forecast threshold defaults and source freshness rules. | F3/F4 |
| O-006 | Staging permission/fit evidence, commercial camp/trail provider rights, including local-only GPX. | F5 |
| O-007 | APNs, CarPlay category/entitlement, actual-device behavior, alert timing/frequency and location retention. | F6 |
| O-008 | Render plan/region, identity vendor, backups/retention, AI model/privacy/cost, spending approvals and account setup. | F7 |
| O-009 | IP ownership, trademark clearance, legal/security review and eventual distribution strategy. | Before expansion |
| O-010 | Exact Yaesu model/firmware, programming media and export support. | Later COMMS |

## ADR template (new entries)

### ADR-XXX — Title
- Status / date / author / approval reference:
- Context and affected requirements:
- Options considered and evidence:
- Proposed decision and rationale:
- Costs, risks, tradeoffs and rollback:
- Tests or follow-up needed:
