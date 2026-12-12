# RoamOps — Technical Architecture

**Version 0.1 | Architecture review | 12 December 2026**

**Product baseline:** RoamOps PRODUCT_SPEC.md v0.3. **Status:** Proposed architecture, subject to owner approval and Sprint 0 validation. Not authorization for production deployment.

## 1. Architecture intent and decisions

RoamOps is a mission-centric expedition decision-support system for EarthRoamer owners. Outrider is its conversational and proactive advisor. The system must preserve the operator's authority, expose material evidence and uncertainty, and maximize usable adventure time within chosen risk tolerances and hard constraints. It is not certified navigation, an emergency dispatch service or an automated driving authority.

Modes 1 (planning) and 2 (execution) share the same mission, routing, evidence and assessment services. Mode 3 foundations are included in v1; validated off-road routing and terrain passability, and the COMMS module, follow later. The initial deployment is private and single-owner; a boutique community of approximately 300 EarthRoamer owners is a possible later target.

| Area | Architecture decision | Status |
|---|---|---|
| Hosting | Render; portable Docker deployment | Owner selected |
| Operating model | Hybrid cloud + offline-capable native Mac/iPhone | Owner approved |
| Advisor | Outrider; working name | Owner selected; clearance deferred |
| Client | SwiftUI, Swift Charts, shared Swift packages | Proposed |
| API and worker | Python, FastAPI, Pydantic, SQLAlchemy/Alembic | Proposed |
| Storage | Managed PostgreSQL/PostGIS; local SQLite | Proposed |
| Geography | OSM-derived map data; MapLibre rendering candidate; Valhalla first routing candidate | Validate in Sprint 0 |
| Identity | Managed OIDC with PKCE and allowlisted owner account | Provider selection open |
| AI | OpenAI API behind a provider-neutral advisor interface | Proposed; model/cost/privacy review |
| Driver interface | iPhone first; CarPlay extension and hands-free experience | Owner requested; platform approval open |

Favor a modular monolith (one backend codebase, API and worker processes), not microservices. Isolate provider adapters, legal evaluation, risk, routing and advisory logic behind typed interfaces. This makes local development, testing, migration and eventual scale manageable. A single repository at `roamer83/RoamOps` is the source of truth. Git history, not a chat transcript or AI memory, controls approved implementation decisions.

**Non-negotiable:** Legal access and operational safety are independent; operator decisions are separately recorded. Offline or stale data is never an all-clear. Personal safety cannot be traded for a higher adventure score. Unknown essential inputs must remain unknown. No production safety claims until validated.

## 2. System topology and trust boundaries

```text
Official/authorized sources -> provider adapters -> normalized evidence
                                          |              |
Mac (planner) ---- HTTPS API ---- Render API ---- PostgreSQL/PostGIS
  local cache             |                  |           |
iPhone (execution) -------+            Render worker <---+
  GPS, local cache                    scheduler, evaluation,
  notifications                       alert outbox, Outrider
       ^                                    |
       +----------- Apple APNs -------------+
  CarPlay (iPhone presentation extension, subject to approval)
```

Both clients communicate with an authenticated, versioned HTTPS API, never directly with the cloud database. They maintain independent local stores and can read a downloaded mission without connectivity. The worker continues eligible future-mission watches and active-route monitoring without either client open; its knowledge of vehicle position is limited to the latest authorized fix or manual check-in. A client that has stopped reporting cannot be assumed to be at an ETA-derived location.

**Data flow:** Ingest raw official records; normalize units, time and geometry; correlate evidence to candidate route segments and passage intervals; compute legal and operational assessments; compare alternatives; publish an immutable assessment snapshot; deliver notifications and a structured briefing. Outrider explains this snapshot. It does not replace it.

All services are versioned and independently observable. Use structured logs with correlation IDs (mission, job, assessment, alert). Redact credentials, precise positions and subscription contents from routine logs. A system status view reports last successful ingestion by source, evaluator health, outstanding jobs, last device contact and delivery state. Server time and data validity are distinct from client display time.

### 2.1 Deployment on Render

- Paid web service for API; paid continuous background worker from the same Docker image with a different command. Managed Postgres with PostGIS, private connectivity where supported. Use a paid plan that does not sleep. No permanent state on ephemeral service disks.
- Initial persistent job queue in PostgreSQL, with transactional leasing, idempotency keys, bounded retries, dead-letter handling and restart recovery. Worker schedules due checks using persisted UTC deadlines. Cron is optional for coarse housekeeping, not the active-trip scheduler. Add a dedicated queue only if measurements justify it.
- `render.yaml` blueprint for reproducibility; secrets injected via environment/secrets management, not Git. Select one US region after checking availability of services; colocate DB and worker. Separate local/dev, staging and production data and credentials. Do not auto-deploy unreviewed safety-rule changes to production.
- Store authorized photos and larger artifacts in private S3-compatible object storage if required; short-lived signed URLs, scoped access and retention. Choose provider only after assessing price, export and deletion. Avoid running a map tile or national routing graph service on the small API instance.

Initial infrastructure budget target: **$35–70/month**, excluding commercial data, maps/routing, object storage, AI usage and Apple membership. Not a quote or procurement approval; verify current plans, backup support and actual resource needs before creating paid services. Set cost alerts/limits; never silently reduce critical monitoring to save cost. Export database and authorized objects; test restoration in staging. Target a daily recovery point and a four-hour recovery time initially (not a safety or uptime guarantee). Live service outages require explicit degraded status and official-source fallback.

## 3. Application structure and operator experience

### 3.1 Native clients

One Xcode project/workspace, separate macOS and iOS app targets, common Swift packages for domain DTOs, API client, local persistence, sync, passage-time calculations, chart view models and formatting. Share view components where useful, not entire platform-specific screens. Proposed SwiftUI plus Swift Charts. Pin minimum supported OS versions after testing actual owner devices; no assumptions about Mac hardware or Xcode availability. Mac prioritizes multi-corridor map, matrix, evidence inspection and mission editing; iPhone prioritizes next gate, current data age, position, alert and safely parked interaction.

Use Core Location for authorized active-trip tracking, with accuracy, timestamp, heading/speed when available. Start/stop tracking explicitly. iOS background location requires permissions and platform configuration; the OS may suspend or terminate the app, the user may revoke permission and uploads may fail. Test real hardware, battery drain, termination and manual waypoint fallback. No promise of continuous GPS or push delivery. An owner may have the phone while the vehicle is in storage; vehicle association is explicit per mission.

CarPlay: design a separate presentation adapter from day one; expose only concise next gate, hazard, data age, weather margin and next action, with accessible spoken alerts. First investigate compatible widgets/Live Activities; full native CarPlay app depends on category/entitlement approval. Voice/App Intents feasibility and vehicle hardware compatibility are test items. No arbitrary UI, no assumed custom always-listening wake word, no complex review or override while driving. Full CarPlay is not a v1 release gate. Retain independent DOT notifications and external navigation apps.

### 3.2 Local-first mission operation

The server builds a versioned mission package containing selected and alternate routes, gates, legal evidence, forecast series, thresholds, hazard scores, staging sites, contact links, vehicle/risk configuration, ETA assumptions and applicable map resource references. Include creation/expiry times, content rights, schema version, checksums, coverage extent and a download completeness manifest. Download before departure, show size and storage status; atomically activate only after validation. Keep previous valid package for rollback. A package is a snapshot, never permanent legal permission.

| Function | Connected | Disconnected |
|---|---|---|
| GPS, cached map, route and gate distance | Live | Local, if GPS/map available |
| ETA, threshold charts | Refresh from new evidence | Recalculate against cached series; show issue/validity |
| Current legal status | Evaluate fresh matching evidence | UNVERIFIED where required live evidence cannot be established; known applicable restrictions remain visible |
| Camps, notes, decisions | Sync | Read cached data; journal local changes |
| New routes / AI advice | Server services | Saved alternatives and deterministic local guidance only; no invented advice |

SQLite stores mission data, a local decision/event queue and personal notes. Map tile cache separate. Protect local data with OS protections, Keychain credentials and app-specific storage; avoid sync via general iCloud Documents. No offline routing engine or local LLM required for v1. If no GPS, use manual gate/check-in and display the age/accuracy of last fix. Forecasts outside valid time return UNKNOWN. If offline plan changes cannot be safely assessed, preserve the original and show what needs verification.

## 4. Data model and synchronization

Use stable UUIDs, ownership scope and explicit schema versions. UTC instants in storage and IANA time zones for local display; store operator-entered wall-clock constraints with zone. Distances in meters, speeds in m/s, temperatures in a canonical unit and weights in kg internally; display miles, mph, °F, inches and lb in UI. Preserve original units/wording. WGS84 coordinates with longitude/latitude order at GeoJSON boundaries; geodesic calculations or appropriate projected CRS for distance. Spatial GiST indexes for segment, incident, region and camp searches. Distinguish actual loaded GVW from rated GVWR; both required where relevant.

| Entity / aggregate | Important fields and relations |
|---|---|
| Owner / device / vehicle / risk profile | Owner ID; device permissions and vehicle association; vehicle specs, tire ratings, equipment, fuel model; versioned weights and tolerances |
| Mission / leg / watch | Type, lifecycle, origin/destination/region, earliest departure/latest arrival, local zone, constraints, preferences, watches and dependencies |
| Route / scenario / segment / gate | Geometry and route version, road IDs, direction, measures, elevation, distance, gate IDs, passage bounds, stage/fuel alternatives; scenario settings and selected plan revision |
| Source / rights / evidence | Provider, license class, record ID, raw/reference, content hash, issue/observed/valid/retrieved times, geometry, units, uncertainty and status |
| Legal rule / restriction / finding | Jurisdiction, class, effective dates, exact text, weight basis, direction, mileposts; matched rule and evidence IDs; PASS/FAIL/UNVERIFIED |
| Assessment / forecast series | Snapshot ID, input references, rubric and profile versions, per-factor scores, hazards, peak/REH, confidence and explanation; values with actual valid intervals |
| Camp / source report / visit | Site coordinates, access geometry, permission, suitability, evidence age, personal notes, photos and visit-specific observations |
| Position / decision / proposal / alert | Timestamp, accuracy, operator action, before/after plan revision, assessment link, override/authority evidence, alert delivery and acknowledgment |
| Import asset / expedition / comms (future) | Source, rights, file hash, original geometry, authorized derived records; planned watches and later contacts/channels |

**Sync protocol:** server authoritative for published evidence, assessment snapshots and committed plan revisions; local is authoritative for unsynced personal input and local decision records. Client fetches incremental changes using a cursor; sends UUID-keyed commands with base revision and idempotency key. Server rejects stale plan edits with an explicit conflict; user reviews competing revisions, never auto-merges active route selection. Deduplicate retry uploads and out-of-order position samples; keep event and observation times. Append decisions and acknowledgments; correction events rather than destructive edits. Deletion of personal content propagates via tombstones subject to retention policy. Do not sync restricted GPX, derived locations, notes or photos across devices unless allowed. Test reconnect, partial upload, clock skew, conflicting edits, corrupt packages and cancellation while disconnected.

**Privacy:** Owner-controlled tracking retention, export and deletion. Start with raw GPS kept for 30 days (proposed default, subject to review); archive only operator-approved trip summaries/track history; deletion also accounts for backup expiry. Rights metadata must follow copies and derived products. No community sharing by default. Owner scoping from inception avoids later schema rewrite; defer multi-user UI/billing and public access, but test unauthorized cross-owner access from day one.

## 5. Mapping, routing and passage prediction

Separate four concerns: OSM-derived geodata, rendered basemap, route engine and authoritative road restriction data. A map renderer does not calculate a route, and a router is not proof of legal or vehicle access.

- Evaluate MapLibre iOS rendering and offline packs; native macOS support is principally development-oriented per upstream docs. Prototype on actual Mac/iPhone; fallback to MapLibre GL JS in a Mac WKWebView with a local tile handler or another licensed SDK, retaining shared GeoJSON overlays. Validate offline styles, fonts, icons, tiles and attribution. Use authorized offline vector tiles or self-hosted extracts; never bulk download OSM's public tile server. Select provider and budget after measured download sizes and licensing review.
- Valhalla first routing candidate. Its truck costing supports dimensions and weight checks, but private RV access differs from commercial trucking; validate use of options and alternative paths with actual vehicle dimensions and jurisdiction rules. Evaluate managed routing vs local regional graph. No hard-coded assumption that public demo endpoints support production volume or vehicle safety. Compare a commercial heavy-vehicle provider if results inadequate. Preserve original road IDs/geometry and routing provenance.
- Normalize routes into a linear reference (cumulative distance), split at road/direction, elevation/grade changes, restriction boundaries, forecast grid transitions, gates and staging access. Initial weather samples every 5–10 highway miles plus critical terrain points; refine near hazards or different forecast grids. Deduplicate by weather grid/time; never imply sample density improves native forecast resolution. Validate route geometry against required highways, waypoints, exits and endpoint continuity; show actual detours, not straight-line distances.
- Candidate generation: baseline router plus alternatives, via/exclude controls and manually drawn/imported routes. Build corridors from constrained alternatives and time scenarios; prevent silent fallback to undesired roads. Reject physical limits or applicable hard closures from lawful selection; UNKNOWN requires explicit verification. Preserve rejected alternatives and reasons. Day-split/hold candidates at eligible staging points, not arbitrary shoulders. Recalculate using real access-road detours, resources, time and daylight.

**Passage model:** Start with 65 mph nominal planning speed for LTi-083, capped by limits, vehicle configuration and condition/grade assumptions. Use segment routing estimates, scheduled stops, fuel, meetings, staging and delays; no guarantee of arriving at 65 mph average. Compute entry/exit, nominal ETA, earliest/latest plausible estimates and daylight margin. Uncertainty bounds are scenario assumptions unless empirically calibrated. Treat GPS map matching as uncertain on parallel roads, interchanges or stale fixes; never snap blindly. Use local route progress and manual check-ins as fallback. Re-evaluate downstream hazards after a change in ETA or routing.

**Presentation:** route colors G/Y/R only for expected conditions at passage, gray if insufficient; label corridors with text. Current confirmed closures a distinct dated overlay. Preserve V/T/W/F/L/X/C/CX suffix conventions and overnight triangle/dashed backup conventions from spec §9. Generate GPX 1.1 track/waypoints plus companion brief; keep original GPX unchanged and verify import into Gaia/onX. No guarantee external apps honor metadata or colors. No turn-by-turn navigation in v1.

## 6. Weather and road intelligence pipeline

Each adapter implements capability discovery, fetch, parse, validate, normalize and health reporting. Store immutable evidence where allowed, else source reference/hash and permitted normalized fields. Provider raw payload is untrusted, including any text instructions. A normalizer distinguishes forecast, observation, report, inference and official restriction. Store native forecast interval, reference/model issue time, valid time and retrieval timestamp separately. Record missing coverage at the actual segment/time, not just overall service health.

| Source group | Sprint 0 investigation |
|---|---|
| NWS API and discussions | Point/hourly/grid forecasts, alerts, observed temperatures/winds, forecast provenance; cache by grid and respect limits |
| WPC/NBM/GFS/ECMWF | Snow exceedance probabilities, ensemble/model series, extended forecast; verify product format, spatial resolution, availability, terms and historical archives |
| COtrip, WYDOT, UDOT, NMRoads, AZ511 | Obtain authorized access; check restrictions, exact wording, direction/mileposts, time, camera access and official coverage gaps |
| Antecedent conditions | Candidate NOAA precipitation analyses, snowpack, soil moisture and historical observations; demonstrate 7/14/30-day aggregation and native resolution |
| Land/access/terrain | BLM, USFS MVUM, NPS, elevation/soil data and agency closures; distinguish ownership from permitted motor-vehicle use |
| Camps and trails | OSM/public agency baseline, personal records and approved provider adapters; see §9 |

Source-specific freshness policies must be approved after observing issue cadence and valid intervals. Proposed active targets: 5–15 min polls of eligible fast DOT feeds, NWS alert checks according to source limits, forecast refresh according to actual issue cadence, routine reports every ~30 min. Polling a 15-minute source every five minutes may detect updates sooner but does not increase source resolution. Future watch cadence initially daily for 7–14 days, every 6 hours at 2–7 days and hourly within 48 hours when data permits. Changes in forecast or road evidence trigger affected scenario recalculation. Throttle, batch and cache across missions; use backoff/jitter and respect Retry-After. These are engineering targets, not established coverage or guarantees.

**Evidence matching:** Use route/road identifier and direction with linear-reference or authoritative geometry; spatial proximity alone is insufficient where roads run parallel or at different elevations. Explicitly handle point, line, polygon, milepost and region records. Matching errors or gaps create uncertainty, not a clear segment. Validate samples against official displays. Conflicting or superseded reports are retained with provenance; prefer applicable current authority records; unresolved conflicts become UNVERIFIED. No automatic legal clearance from camera imagery, absent restriction fields or a successful HTTP response. A future scenario may show forecast risk of restriction without assigning confirmed L/X. State present closures independently of future passage forecasts.

### 6.1 Passage-window charts

Store weather series with actual time intervals and measurement semantics (instantaneous, cumulative, probability over interval, exceedance threshold). For segment, plot forecast variables in local time, ETA marker, nominal entry–exit band and plausible passage bounds. Thresholds configurable per variable and operator. Compute first relevant exceedance interval within analysis horizon, compare expected and latest plausible exit with crossing bounds. Example: if a threshold is below 50% at 1600 and above at 1700, crossing is bracketed by 1600–1700 unless native data supports finer timing; do not fabricate minute-level prediction. Show overlap, conservative margin, positive/negative margin or UNKNOWN; handle already-exceeded thresholds, multiple crossings, missing intervals and valid-period end. No interpolation of probability as a claim of precision. Recompute on ETA/forecast change locally when cached series suffice, otherwise request server. Test A8 using synthetic Vail Pass timeline, UTC/local time conversion, DST, missing data and delay.

## 7. Decision services: deterministic core and Outrider

### 7.1 Operational risk and candidate selection

The evaluator consumes an immutable evidence snapshot, segment passage intervals, vehicle/profile version and versioned rubric. Implement pure functions with fixtures. Four ordinal factors T/V/W/I (0–5), LTi-083 initial weights 40/30/15/15; normalized user adjustments. RRI = weighted sum; REH = sum of segment RRI × segment hours. Report peak RRI and individual peaks, exposure hours/miles, missing inputs and confidence. Do not calculate a precise composite across unknown essential inputs. Report known-only partial metrics with coverage, never compare as complete. Time during holds is separate from driving exposure; hold feasibility and duration still affect mission outcomes. Avoid double-counting disruption without evidence. Floods, crashes and other hazards remain explicit; severe individual hazards trigger independent HOLD.

Detailed numeric scoring rubrics and thresholds are open. Sprint 0 prototypes only labeled ordinal rules; product owner reviews factor evidence and rubric before operational use. No trained or calibrated accident probability claims. Confidence derived from coverage, freshness, geographic match and forecast spread where supported, not AI self-confidence. Use per-factor evidence references and reasons. Compare alternatives with peak, cumulative, trip duration, usable adventure time, fuel/reserves, preferred staging and legal status. A Pareto-style view makes tradeoffs visible rather than silently forcing peak vs cumulative weights. Recommend a reasoned option from eligible candidates; retain other alternatives and explicit preference deviations. If no feasible route, recommend HOLD/replan and show why. Soft preferences may be traded with user consent; deadlines never justify unsafe/legal-ineligible routes.

### 7.2 Legal engine and override invariants

Effective-dated jurisdiction rule records include vehicle class, loaded GVW or rated GVWR basis, axle/tire/equipment prerequisites, seasonal corridor, activation state, direction, source, reviewer and review date. A separate evaluation produces PASS/FAIL/UNVERIFIED with applicability reasons. PASS only when required inputs and relevant authoritative coverage are established; current PASS is not guaranteed at future passage. A verified mandatory restriction matching LTi-083 or full closure blocks automatic lawful routing; advisories are separate. Exact official wording and times always accessible. No invented legal exemptions. Rules need independently verified legal review before live reliance; uncertain CO seasonal carry applicability must stay unresolved, not default to exemption.

Persist three distinct fields: legal finding, system operational assessment/recommendation and operator decision. Explicit override records the affected segment, evidence, time, scope and optional reason; never changes FAIL/UNVERIFIED or suppresses critical warnings. Emergency workflow shows 911 option, coordinates/time, lawful assistance options and authority-directed rendezvous where known. Authority instructions separately scoped and verified; no bypass instructions for a prohibited segment. Continue monitoring when operator deviates. No lengthy interactions while moving or delaying emergency assistance. Test A3/A9 independently of AI.

### 7.3 Outrider advisor boundary

Outrider is a presentation and inquiry layer, not an authoritative legal or numerical engine. Use provider-neutral adapter and OpenAI API candidate with structured schema output; validate references and business rules after model response. Tools read approved mission/evidence/assessment snapshots; model has no database write or unrestricted network access. Suggestions become typed proposals for explicit operator acceptance, never commands directly applied by model. No provider content sent to AI unless rights permit; minimize GPS/personal details. Choose model and token budget after evaluating quality, cost, retention and API terms. Codex development access is distinct from runtime API access/billing.

Outrider may summarize NWS discussions, compare scenarios, explain a score, find evidence gaps, propose an upgrade or draft a brief. If unsupported or conflicting, return UNKNOWN/source links. Deterministic brief/alert templates function without an LLM. Log model/version, prompt-template version, evidence IDs, validation outcome and output (within privacy/rights rules). Reject hallucinated source IDs/numbers, instruction injection and any response inconsistent with legal/safety gates. Offline: cached brief plus local deterministic ETA/chart/status; no cloud conversation promise. Optional future on-device model is not required.

## 8. Active operations, monitoring and notifications

Worker schedules provider checks and mission reevaluation independently from clients. A state machine uses Concept/Watch/Plan/Ready/Active/Hold/Arrived/Cancelled/Archived; only operator selection commits a new active plan. Jobs reference a specific mission revision and evidence cursor; stale jobs cannot overwrite newer plans. Transactional outbox writes alerts with assessment snapshot. Dedupe by mission, segment, event type, restriction/forecast revision and material change. Escalate when severity, distance or time margin changes. Keep sent, provider-accepted, delivered where observable and acknowledged distinct. An APNs response is not proof a driver saw the alert.

| Alert | Trigger / behavior |
|---|---|
| Critical | Verified applicable restriction, severe hazard, loss of required evidence before gate; immediate evaluation after detection; persistent banner and official link |
| Advisory | Deterioration, approaching gate, loss of weather margin, potential favorable window; actionable reason and confidence |
| Upgrade | Optional longer/shorter day or alternate overnight; show risk/time/fuel/daylight/permission differences; Accept or Stick to plan, no silent route change |
| Routine | ~30-min active report with position age, next gate, weather/legal status, staging and source age; daily planning summary as appropriate |

APNs sends notifications with mission and alert IDs, expiration tied to actionability, no sensitive coordinates in lock-screen payload by default; client fetches current alert on reconnect. Keep an in-app alert inbox with cursor, local notices for cached thresholds and data staleness while app can execute, and visible service heartbeat. No use of Apple restricted critical-alert entitlement without approval; native emergency/DOT channels independent. Silence nonmaterial repeat advisories, not changed critical hazards. Driver-facing text is concise and glanceable. Require safe parked/passenger review for complex decisions. Tests cover lost network, delayed/out-of-order notifications, duplicates, device token rotation, permission denied, OS termination and missed worker checks.

**Operational SLO proposals (validate):** source poll start on schedule under healthy conditions; alert evaluation/queue within 60 seconds after ingestion for the initial workload; visible stale state when freshness exceeded. Actual source publication, connectivity and APNs delivery are outside control. Instrument p95 job lag, fetch success, source age, evaluation latency, queue lag, notification acceptance and app last-contact. Alert on monitoring degradation even if no new hazard. Design for active missions first; throttle nonurgent future watch jobs within provider limits. On explicit pause/cancel/arrival, stop associated jobs and routine notifications; maintain history and revoke active tracking association.

## 9. Campsite intelligence and future expedition features

Staging is a core routing capability. Discover legal access candidates from public data and personal records plus authorized commercial sources. Link each candidate to actual highway exit and access-road geometry; calculate driving detour, surface/grade and turnaround evidence. Default preference: dispersed >1 and ≤5 road miles (within 1 eligible but lower; radius adjustable), Harvest Hosts, permitted retail, truck stops, permitted rest areas, RV parks. This hierarchy is soft; eligibility requires credible permission/access/vehicle fit, with unknown flagged and alternate suggested. No POI or public land ownership equals overnight permission. Rank based on time before hazard, ability to hold, fuel/communications and tomorrow's weather. Keep primary, early stop and extended-drive opportunity; only accepted proposal changes plan. Use dated source evidence and exact conditions where known.

| Provider | Integration path / priority |
|---|---|
| OSM, agency data, operator sites, Recreation.gov | v1 baseline; verify terms, access data, overnight permission and attribution |
| iOverlander, Campendium, Harvest Hosts | High priority feasibility; seek authorized integration/partnership, links or manual fallback |
| The Dyrt | Medium-high; authorized access or manual link |
| Trails Offroad | Authorized local GPX, descriptions only where licensed; no unapproved cloud/AI processing |
| Revere Overland/Mapkind, Overland Trail Guides, BDR | Authorized GPX and waypoint imports; confirm software processing rights separately |

Provider registry records allowed read, cache, local storage, cloud processing, AI processing, derived geometry, sync, export, retention and redistribution; default deny unestablished rights. Prevent leaks through logs, backups, map overlays and exports. No subscription scraping, credential sharing or unapproved bulk access. Rights enforcement at import, storage and API boundaries. Local-only track watches can run on an authorized open client; continuous cloud watch for such tracks requires separately permitted geography or a user-defined region independent of restricted content. Show this limitation rather than claiming always-on coverage. Deduplicate nearby sites without merging contradictory evidence; keep visit history distinct from provider reports. Private journal records photos, date, perceived security, solitude, size/turnaround fit, Starlink sky view, access, permission, weather, would-return and notes. Export owner records CSV/GPX with companion notes; never export restricted provider records.

**Mode 3 foundations:** save region or route watch, date window, expected duration and tolerance; monitor antecedent precipitation/snowpack and forecast, generate potential regional opportunities and handoff to Mode 1 relocation. Long-range ~14-day notice is qualified. Entry, transit, delay and egress assessments remain distinct. Detailed off-road terrain modeling, route bypasses, verified technical suitability and full TPI are later. Avoid interpreting a dry forecast as passability. Off-road vehicle-risk tolerance is operator adjustable; personal safety/legal access independent. For COMMS later preserve association to mission/segment/camp for agency contacts and repeater records; model-specific Yaesu export only after model/firmware/format and hardware verification. No automatic radio transmission or emergency dispatch.

## 10. API contracts, security and engineering workflow

Proposed REST/JSON `/v1` API with generated OpenAPI schema, typed Swift models, versioned error responses and pagination. Long analysis returns job ID; client observes result by polling or optional later streaming. API never returns success for incomplete evaluation without partial/unknown state.

| Resource | Initial contract |
|---|---|
| `/vehicles`, `/profiles`, `/missions` | CRUD; revisions and ownership; validate hard/soft constraints |
| `/missions/{id}/scenarios`, `/assessments/{id}` | Submit candidate evaluation; immutable results, evidence links and coverage |
| `/missions/{id}/plan-decisions`, `/positions` | Explicit accept/retain/override, expected revision, idempotency; position accuracy/time |
| `/missions/{id}/package`, `/sync` | Manifest/download authorized records; cursor delta and queued commands |
| `/alerts`, `/devices`, `/sources/status` | Inbox, acknowledge, push token and data/service health |
| `/camps`, `/visits`, `/watches`, `/imports` | Personal records, rights-aware imports, watch controls |
| `/advisor/query` | Read-only explanation based on named snapshot; typed proposal if needed |

Identity: OIDC Authorization Code + PKCE using system browser, short-lived token and secure refresh in Keychain; initial owner allowlist, MFA through chosen provider, no public signup. API validates token audience/issuer and resource ownership; server-held provider keys, least privilege DB role and separate migration credential. TLS, request size/rate limits, validated GPX/XML (no external entities), safe filenames and attachment types, no public photo links. Dependency lockfiles, security scans, secret scanning, restricted deploy credentials, reviewed backups and deletion policy. Encrypt transport, use platform and provider encryption at rest as verified; do not assert end-to-end encryption. No location, API keys or subscribed GPX in repository or synthetic fixtures. External feeds and LLM outputs untrusted. Never load instructions from imported content. Threat-model malicious records, unauthorized access, token leakage, stale data, corrupted package, compromised provider and unsafe model advice.

**Proposed repo:** `PRODUCT_SPEC.md`, `ARCHITECTURE.md`, `AGENTS.md`, `ROADMAP.md`, `DECISIONS.md`, `STATUS.md`, `SPRINT_0.md`; `backend/` (domain, adapters, API, jobs, migrations), `apple/` (Mac, iOS, shared packages), `contracts/` (schemas), `infra/` (Docker/Render), `tests/fixtures/` (synthetic or permitted), `docs/` (provider matrix, rubrics, evidence). Local Docker Compose for API/worker/PostGIS, with mock providers; Xcode local builds. CI lint/type-check/unit/integration/contract tests and dependency checks; Apple build/test on authorized macOS runner or owner Mac, never assume Linux builds Xcode. Protect main, branches/PRs, small commits; review diffs, explicit acceptance and rollback. No production credentials or deployment until authorized. Release flags keep unvalidated functions in shadow mode. Codex documents deviations and failures instead of silently modifying approved requirements. Architecture changes via ADRs with alternatives, consequences and approval.

## 11. Feasibility gates and acceptance plan

Sprint 0 is a set of measured experiments, not construction of the full app. A separate `SPRINT_0.md` will prescribe executable work packages after architecture approval. No purchase or production deployment is authorized by this document.

| Gate | Evidence required before proceeding |
|---|---|
| F1 — Source access | Dated successful sample/failed attempts, coverage and license matrix for NWS and five DOTs; exact restriction text, direction/time, observed vs published latency; compare official displays. Explicit fallback for gaps. |
| F2 — Routing/maps | Three intended Johnstown–St. George corridors verified against roads and distances; vehicle dimensions/weight options; actual Mac/iPhone map and offline pack prototype; confirm tile/routing rights. |
| F3 — Space-time evaluation | Segment sample at actual passage intervals; compare multiple departures; reproduce Vail threshold/uncertainty plot; verify time zone and missing data. |
| F4 — Legal/risk | Synthetic WY weight restriction and CO carry/activation cases, advisory/unknown distinctions, independent gate/override; review source rules and propose rubric for owner approval. |
| F5 — Staging/rights | Public/manual camp baseline, 1–5 road-mile test and eligible alternatives; permission/fit unknown, provider triage including local-only GPX. |
| F6 — Offline/monitoring | Local package, disconnected GPS/ETA or manual check-in, stale status; scheduler restart, notification outbox, real-device iOS permission/CarPlay feasibility spike when available. |
| F7 — Deployability | Reproducible local install, CI tests, Render deployment design/cost and secret handling; backup/restore and operational runbook plan. Actual deploy only after approval. |

Traceability: F1–F4 cover DAT-01–03, PLN-01–04, RSK-01–07 and UX-06–07; F5 covers CAMP-01–07/DAT-04–05 foundations; F6 covers OPS-01–07/MON-01 and NFR-01; F7 supports NFR-02–04 and governance. Later controlled release tests implement product A1–A4, A8–A13 for Modes 1/2, screening portions A5–A7 for expedition watch foundations, and A14 later for COMMS. No need to recreate unavailable December 2026 historical forecasts: use documented archived records when actually available and labeled synthetic fixtures otherwise. Compare replay outcomes to approved expected behavior; no claim of calibrated accident probability.

**Release sequence:** feasibility → Mac planning increment → iPhone operations and staging journal → expedition watches → validated Mode 3 and COMMS later. January relocation may be a shadow-mode field trial only if ready; never depend on unfinished software. Qualified independent legal/security/engineering review before commercial sharing or safety-critical reliance. Owner tests usability and field behavior; ChatGPT reviews supplied evidence; Codex implements and tests.

### Open decisions requiring approval or validation

- Vehicle rated GVWR, dimensions/axle weights, chain gear and fuel model; legal rules and scoring thresholds; fresh source coverage and alert acceptance targets.
- Mac/iPhone minimum OS and hardware; map renderer, offline tile source and route provider; OSM-derived data licensing, paid provider permissions and data budgets.
- Authentication provider, cloud region/plan and backup/retention policy; AI model and terms; APNs credentials and CarPlay entitlement; ownership/IP and trademark clearance of Outrider/RoamOps before distribution.
- Sprint 0 exit may be conditional with documented gaps; owner explicitly approves scope reductions. No unknown source or legal rule silently treated as a passed test.

## 12. Technical reference notes

Documentation reviewed 12 December 2026; links describe platform capabilities, not tested integrations or confirmed subscriptions. Product requirements are from PRODUCT_SPEC.md v0.3 and subsequent owner decisions. Proposed technologies remain subject to the gates above.

- Render: [Background workers](https://render.com/docs/background-workers), [Cron jobs](https://render.com/docs/cronjobs), [Blueprint](https://render.com/docs/blueprint-spec), [Postgres extensions](https://render.com/docs/postgresql-extensions), [Persistent disks](https://render.com/docs/disks). Worker, PostGIS and blueprint support documented; sizing/backups to verify.
- Apple: [Background location](https://developer.apple.com/documentation/corelocation/handling-location-updates-in-the-background), [APNs delivery](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns), [CarPlay](https://developer.apple.com/carplay/), [CarPlay entitlements](https://developer.apple.com/documentation/carplay/preparing-your-ios-app-for-carplay-development). Delivery and background execution are conditional; full CarPlay approval not assumed.
- Mapping: [MapLibre Native platforms](https://maplibre.org/maplibre-native/docs/book/platforms/index.html), [macOS support](https://maplibre.org/maplibre-native/docs/book/platforms/macos/index.html), [OSM tile policy](https://operations.osmfoundation.org/policies/tiles/), [Valhalla routing API](https://valhalla.github.io/valhalla/api/route/api-reference/). Public OSM tile offline downloads prohibited; routing restrictions incomplete until validated.
- Weather: [NWS API](https://www.weather.gov/documentation/services-web-api); candidate DOT official entry points: [COtrip](https://www.cotrip.org/), [WYDOT](https://www.wyoroad.info/), [UDOT](https://udottraffic.utah.gov/), [NMRoads](https://www.nmroads.com/), [AZ511](https://az511.com/). Access to complete live data not yet established.
- AI: [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs). Schema compliance is not factual correctness or legal authority; validate independently.

**Approval:** Owner approves or revises architecture v0.1; record in `DECISIONS.md`. Next deliverables: `AGENTS.md`, `ROADMAP.md`, `SPRINT_0.md`, `DECISIONS.md`, `STATUS.md`. Keep the repository free of production code until the first work package is authorized.
