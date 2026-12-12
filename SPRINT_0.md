# RoamOps — Sprint 0: Technical feasibility

Version 0.1 | 12 December 2026 | Work packages for Codex

**Purpose:** Retire technical and data risks before building the application. Produce small runnable experiments, evidence and recommendations; no production deployment, purchases, or broad UI construction. Read `AGENTS.md` and the product/architecture baselines. The owner authorizes each WP individually. WP0 is the only initial assignment. Subsequent work can be prioritized by evidence; dependencies below are minimums, not permission to execute them automatically.

## Common deliverable contract

For each authorized WP, create `docs/feasibility/WPxx.md` with scope, date, environment, exact reproduction commands, evidence provenance/rights, samples or links where permitted, tests and results, coverage gaps, risks, proposed decisions, gate status and owner action. Put experimental code in a clearly isolated `spikes/` subdirectory and synthetic/permitted test fixtures in `tests/fixtures/`. No personal data or restricted provider payloads in Git. Use stable fixtures, dependency versions and repeatable tests. A failed or blocked experiment is useful evidence, not an excuse to invent data. Record each gate in `STATUS.md`, proposed decisions in `DECISIONS.md`. Owner reviews before next WP.

## WP0 — Repository and development environment (first task)

**Objective:** Confirm the Mac/Codex workspace is ready and documents are coherent. No app code.

1. Inspect repository root, current branch, working tree and remote URL read-only (`pwd`, `git status --short --branch`, `git remote -v`, `git log -1 --oneline` or equivalents). Redact credentials if any. Confirm `roamer83/RoamOps`; do not fetch/push or change remote without approval.
2. Verify the seven baseline files exist: PRODUCT_SPEC, ARCHITECTURE, AGENTS, ROADMAP, SPRINT_0, DECISIONS, STATUS (all .md). Verify product v0.3 and architecture v0.1, read all, flag conflicts. Owner's initial prompt authorizes WP0, not a production implementation.
3. Check Mac OS/architecture, Git, Python, Docker/Compose, Xcode/command-line tools, Swift, available simulators as appropriate, disk space and current local permissions. Use read-only version checks; if a command triggers an installation prompt, stop and report. No installs, global settings changes, API calls, or secrets. Don't assume Xcode is available or a simulator equals a real iPhone.
4. Propose reproducible environment setup, smallest next experimental scope, and any owner actions. If necessary identify tools to install with official links, but do not install. No `sudo`, no new accounts. Do not modify the approved baselines.
5. Write only `docs/feasibility/WP00.md` and a checkpoint in `STATUS.md` if workspace is clean and correct; if dirty, preserve existing work and report before editing. Do not commit/push. Stop after report.

**Exit:** Owner receives plain-English readiness checklist, document verification, actual version outputs, blockers, and recommended next work package. WP0 is not an F1–F7 pass. Owner approves any prerequisite installation and WP1 separately.

## WP1 — Weather and official road source access (F1)

**Depends on:** WP0 acceptance, authorized read-only network access, approved credentials/terms if required.

- NWS: fetch representative hourly/point forecast, alert and observation or record unavailable; include issued/valid/retrieved times, grid and units. Test parsing, missing values, forecasts outside validity and backoff. Investigate WPC snow exceedance, NBM, GFS/ECMWF, historical precipitation/snowpack; establish what is actually accessible and permitted. Do not require all model feeds for first experiment.
- DOT: inventory COtrip, WYDOT, UDOT, NMRoads, AZ511. For each, identify official entry point, authentication, costs/terms, update cadence, coverage by road/direction/milepost, weather observations, restrictions, closure and camera capabilities. Retrieve a permitted sample where possible; compare current sample with official display and note timestamp difference. If key/permission unavailable, mark BLOCKED, propose owner steps; no scraping or invented API. Preserve exact restriction wording/threshold/time and raw or allowed normalized provenance.
- Demonstrate normalized evidence distinguishing forecast, observation, advisory and legal restriction; negative cases for null/empty restriction fields and stale/contradictory records. Record official versus derived values and unknown geography.

**Pass evidence:** Dated real sample of weather and each claimed DOT coverage category, verified against official records, plus parser/health tests and rights matrix. Missing coverage remains PARTIAL/BLOCKED; no general legal-clearance claim. Deliver an explicit minimal-source and fallback proposal for owner decision. References: DAT-01–03, F1.

## WP2 — Highway routing and mapping (F2)

**Depends on:** WP0; authorized map/routing source, permitted offline data and toolchain. Can run independently of WP1 when owner approves.

- Evaluate Valhalla and practical alternatives without buying services. Route between public town-level Johnstown CO and St. George UT, enforcing these ordered corridors:
  - NORTH: I-25 Cheyenne; I-80 Laramie, Rawlins, Rock Springs, Evanston; I-15 via Salt Lake City, Beaver, Cedar City.
  - CENTRAL: I-70 Golden/Georgetown, Eisenhower Tunnel, Silverthorne/Frisco, Vail Pass, Glenwood Canyon, Grand Junction, Green River, Richfield/Cove Fort; I-15 Beaver/Cedar City.
  - SOUTH: I-25 Trinidad/Raton, Las Vegas NM/Santa Fe, Albuquerque; I-40 Gallup/Winslow/Flagstaff; US-89 Page/Kanab; Fredonia AZ-389/UT-59 Hurricane to St. George. Preserve any small required backtrack rather than silently optimize it away.
- Validate actual route geometry, highway identifiers, direction, distance, leg continuity and intended waypoints against independent map/official road references. Catch inconsistent router distances or unexpected detours. No present road legal/fit claims from routing alone. Vehicle profile loaded GVW ≈18,000 lb; GVWR/dimensions unknown until owner supplies them. Test exclusion, forced waypoint and imported geometry.
- Test small map-rendering spikes on actual Mac and iOS simulator or device where available; identify MapLibre macOS support limits, offline tile provider rights, attribution and cache integrity. Demonstrate lawful offline map package on supported client; no bulk download from OSM public tiles. Record real-hardware test pending if necessary. Export a synthetic GPX 1.1 with waypoints; validate XML and owner test import into Gaia/onX later.

**Pass evidence:** Three verified corridor artifacts and route checks, mapping/rights comparison, offline rendering proof on claimed platforms, fit/coverage unknown behavior, GPX validation. Propose chosen renderer/router or narrowed scope. References PLN-01, UX, F2.

## WP3 — Space-time passage and weather chart (F3)

**Depends on:** WP1/WP2 evidence or explicitly approved labeled fixture substitute. Use deterministic prototype, not LLM arithmetic.

- Split route into segments by road/direction, terrain, forecast boundaries and gates; sample every 5–10 highway miles plus high-risk points as architecture suggests. Do not claim finer data resolution than sources. Assign passage start/end, nominal and plausible bounds with realistic speed/delay/stop allowances; preserve local zone. Include driver meeting constraint, 65 mph nominal cap subject to limits, no water, one late fuel stop only if known reserves permit. Compare Monday noon and Tuesday 1000 MST departure scenarios using historical data only if actually available/authorized, otherwise clearly synthetic fixture dates.
- Plot Vail Pass probability vs time, threshold 50%, nominal entry/exit and uncertain passage interval; compute conservative weather margin from last below/first above threshold interval (e.g., 1600–1700 crossing). Delay recomputes entry/exit and margin. Test already above, overlap, multiple crossings, missing data, expired horizon, local/UTC and DST. Do not label precipitation threshold as accident or road safety probability. Test forecast versus current observation distinction, model issue/valid/retrieval time.
- Output small JSON assessment and readable chart/brief (static acceptable for spike), with evidence references and unknown inputs.

**Pass evidence:** Reproducible A8 scenario and expected outputs, time-zone/missing-data tests, accurate segment/time alignment and comparison. No unavailable December weather reconstruction asserted as real. References PLN-02–04, UX-06–07, F3.

## WP4 — Risk and legal/override invariants (F4)

**Depends on:** WP1/3 or approved synthetic fixtures; official legal sources reviewed separately, no assumed current legal rules.

- Implement pure functions for ordinal 0–5 factor inputs, normalized default 40/30/15/15, peak and REH, uncertainty and coverage. Example T=4,V=3,W=2,I=2 yields 3.10; for a 2-hour segment REH=6.20. A second 1-hour segment with RRI=1 yields cumulative 7.20; peak still 3.10. Test adjustable weights, invalid/zero weights, missing factors, unknown duration and severe independent HOLD. Do not invent live scoring rubrics; propose owner-reviewable rubric and evidence requirements.
- Synthetic WYDOT case: 18,000 lb high-profile RV and restriction below 35,000 lb yields FAIL/R-L and HOLD even on dry road. Advisory alone is not L; lack of record or incomplete coverage is UNVERIFIED. Test direction/time boundaries and expiry, full closure X, crash C/CX, current vs future distinction and a verified legal PASS with independent RED safety result.
- Effective-dated Colorado carry versus activated chain-law examples: document source, class, rated/actual weight basis, location, dates, applicability, unresolved interpretations. Unknown rated GVWR or unclear applicability is UNVERIFIED. No unverified rule hardcoded as authoritative. Review real sources separately; synthetic rules labeled.
- Test A9: operator records decision to proceed despite FAIL and optional emergency reason; legal finding/recommendation unchanged, alerts continue, assistance workflow available, separate authority instruction record. No unlawful bypass. Test forecast-only possibility never X/L, no silent rerouting, and severe traction overrides numerical ranking.

**Pass evidence:** Unit tests with exact inputs/expected outputs, legal source and rubric proposals requiring owner/qualified review. Synthetic pass proves logic only, not live legal correctness. References A3/A9, RSK-01–07, F4.

## WP5 — Staging discovery and data rights (F5)

**Depends on:** WP2 for detour distances; authorized public/manual data sources. No purchase or subscription login by Codex without approval.

- Build a source/rights matrix: OSM/public agency/Recreation.gov baseline, iOverlander/Campendium/Harvest Hosts (high priority), The Dyrt, Trails Offroad, Revere/Mapkind, Overland Trail Guides, BDR. Identify allowed retrieval, caching, local processing, cloud/AI, sync and export; default deny unknown rights. Record terms/source date and manual links/fallbacks. Do not scrape or transmit restricted GPX.
- Test synthetic 0.5, 2, 6 road-mile dispersed sites and eligible Harvest Hosts, retail, truck stop, rest area, RV park. Prefer eligible 2-mile site, deprioritize 0.5, exclude 6 by default; adjustable radius. Reject inaccessible/closed/unsuitable sites; unknown permission or plowing needs confirmation, not recommendation as verified. Include before/after closure, hold duration, vehicle fit, actual access distance, food/fuel and source timestamp.
- Show primary/early contingency/extended opportunity and explicit accept/retain for Rawlins vs Rock Springs example. Preserve original plan and critical alerts. Sketch journal schema, offline edit/export of personal records only and deduplication without conflating conflicting reports.

**Pass evidence:** Staging fixture results, public/manual baseline feasibility and rights matrix, explicit provider gaps. Relevant A10–A13 foundations; CAMP-01–07/DAT-04–05, F5.

## WP6 — Offline, monitoring and driver interface (F6)

**Depends on:** WP2–4 contracts or approved fixtures and owner-approved device setup. No live trip tracking/push until owner authorizes.

- Demonstrate small versioned mission package manifest/checksums, allowed map/cache content, SQLite offline read, GPS simulation/manual gate input, recalculated ETA/weather margin and stale/unknown legal state; preserve known restrictions and previous package when corrupted. Queue local decisions; test reconnect idempotency, expected revision conflicts, no silent accept.
- Prototype persisted scheduler/outbox with synthetic clock: future watch check, active route periodic check, material event, restart/retry, missed checks, duplicate/out-of-order events, cancellation/arrival, location age. Proposed active DOT polls 5–15 min subject to terms; routine ~30 min. Data publication and push delivery not guaranteed. Test source/notification outage and no network all-clear.
- Evaluate Core Location background permission, app termination, APNs credentials and compatible device/CarPlay widgets/Live Activities and entitlement path; document tests actual vs simulator vs not run. Provide conceptual glanceable/voice design only if entitlement unavailable. No complex decisions while driving.

**Pass evidence:** Offline/reconnect and restart tests, timing/coverage metrics, device feasibility report, explicit gaps. References OPS-01–07, MON-01, NFR-01, F6.

## WP7 — Deployability and security (F7)

**Depends on:** WP0 and findings from prior experiments. No actual Render deployment unless separately authorized.

- Propose reproducible local Docker Compose layout (API, worker, PostGIS), versioned dependencies and CI commands. Demonstrate minimal local build and test if authorized; Linux CI cannot substitute for Apple builds. Design Render blueprint, service sizing, actual current pricing/plan verification, secret injection, identity and owner allowlist, private DB, job restart/backups. No actual provider secrets or spending.
- Validate data isolation and rights enforcement boundaries; threat-model stale/spoofed feeds, LLM prompt injection, bad GPX, corrupted packages, leaked credentials and unauthorized access. Specify retention/export/delete, notification payload privacy and restore/runbook. Demonstrate local backup/restore with synthetic data where possible; record production tests pending.
- Create an owner-readable consolidated F1–F7 report with source coverage, costs, candidate stack decision proposals, blockers and proposed Sprint 1 scope. Include commands and artifacts for reviewers.

**Pass evidence:** Reproducible local proof and security/deployment plan, actual limitations visible. Render service creation, production credentials, APNs delivery and production recovery not claimed unless separately validated. References NFR-02–04, architecture §10–11, F7.

## Sprint exit review

Owner and reviewer inspect all F1–F7 evidence and accept, defer, or request remediation for each gate. PARTIAL or BLOCKED may support a deliberately limited prototype, never hidden legal/safety clearance. Record approved rubric, source coverage/fallbacks, map/router/license choice, data rights, deployment budget and scope reductions as decisions. No transition to Sprint 1 until owner approves its specific work package. No full Mode 3, COMMS or production release in Sprint 0.
