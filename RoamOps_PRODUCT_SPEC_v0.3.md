# RoamOps — Product Specification

**Version 0.3 | Product-owner review | 12 December 2026**

Personal-first expedition intelligence for EarthRoamer owners

**Status:** Proposed baseline for approval, not an implementation authorization.  
**Initial vehicle:** EarthRoamer LTi-083.  
**Product horizon:** Modes 1 and 2 first; Mode 3 foundations now, full capability and communications module later.

## 1. Product vision and success

> RoamOps is an ever-vigilant, thoughtful copilot that helps the operator make better decisions without withholding key information.

EarthRoamer owners often dedicate finite blocks of time to adventure rather than living full-time in their vehicles. Weather, impassable access roads, inconvenient staging, and ill-timed relocation can consume that scarce time. A conventional navigation application optimizes a journey to a known destination; RoamOps helps determine whether, when, where and how to go in the first place.

The primary objective is to **maximize usable adventure time and expand the year-round operating envelope through informed, calculated risk-taking**. For highway relocation, minimize operational risk subject to mission constraints. For exploration, find promising destinations and operating windows within the owner's time budget and selected vehicle-risk tolerance. An extra day of relocation or waiting may be worthwhile if it protects several days of adventure.

RoamOps is not intended to eliminate all expedition risk. Temporary immobilization or the need to hunker down can be an acceptable part of an expedition when resources, egress options and personal safety permit. Planning a trip with a poor prospect of getting in on the first day is a different matter. Comfort optimization is not a primary objective; terrain passability is.

**Revision 0.3:** Adds campsite source triage, relocation staging preferences, adaptive overnight upgrades, a personal campsite library and a future trip communications module. Retains v0.2 passage-window charts and operator override requirements.

### 1.1 Design principles

- **Operator-led:** Recommend and explain; the human makes the decision. Never conceal a competing alternative, important uncertainty or unfavorable observation.
- **Anticipatory:** Look for opportunities as well as threats, including a favorable weather window or an advantageous early departure.
- **Adaptive:** Reconsider plans in response to weather, road intelligence, actual position and elapsed time.
- **Safety and legality:** Personal safety and applicable legal constraints are independent, conservative decision gates. Legal access is not operational clearance.
- **Time-aware:** Treat departure flexibility, staging, and driving-time preferences as resources to trade against risk; expose the cost of those trades.
- **Vehicle-specific:** Use the actual EarthRoamer configuration and operator-selected tolerances, not assumptions appropriate to a passenger car, Jeep or generic RV.

### 1.2 What success looks like

The owner can compare viable routes and departure windows, understand why rankings change, receive timely and actionable warnings, and identify where to stop before a hazardous segment. Over time, the owner can discover opportunities from a library of prospective expeditions instead of repeatedly starting from scratch.

Success is not defined by always arriving on schedule, avoiding every delay, or claiming an accident-free route. A well-explained HOLD decision is a successful product outcome.

<!-- PAGE -->
## 2. Scope, users and product boundaries

### 2.1 Intended users

Initial deployment serves one owner and LTi-083. The owner is representative of the intended audience: a capable, non-full-time EarthRoamer operator with limited expedition time, flexible logistics, experience making field decisions, and a willingness to accept informed vehicle-related risk. A possible later market is a boutique community of roughly 300 EarthRoamer owners, not a mass-market campervan application.

### 2.2 Three modes and phased scope

| Mode | Product purpose | Release priority |
|---|---|---|
| 1 — Planning | Weather-informed relocation; regional destination discovery; compare routes, timings and staging. | v1 core |
| 2 — Execution | GPS-aware highway monitoring, decision gates, replanning, notifications and contingencies. | v1 core |
| 3 — Expedition | Off-road itinerary and GPX analysis, campsite selection, terrain passability and alternate tracks. | Later; watch and library foundations in v1 |

**v1 foundations for Mode 3:** Persistent expedition library, authorized GPX import, regional and route-specific weather watches, preliminary screening of relevant historical and forecast conditions, and handoff to a relocation mission. Route-specific weather sampling is not a claim of off-road passability. Full terrain modeling, off-road rerouting and advanced expedition campsite recommendation logic belong to subsequent releases. Highway staging, provider integration foundations and a private campsite visit library are v1 core; the trip communications module is a later add-on (section 9.2).

### 2.3 Platforms and integration boundaries

Mac is the primary planning workstation; iPhone is the primary field interface, with mission information available on both. Both use a consistent geographic view, shared mission state and common decision methodology. A monitoring service must be able to watch activated missions while the apps are closed, subject to connectivity and service availability.

RoamOps complements existing navigation tools. OpenStreetMap-derived mapping is the preferred candidate for highway geography; rendering, routing, licensing and offline map choices require technical validation. Gaia GPS and onX Offroad remain external navigation options. GPX is the principal interchange format. Do not build turn-by-turn navigation, a proprietary map base or a full off-road route engine as part of v1.

### 2.4 Personal-first, extensible later

- Separate vehicle configuration, operator preferences, mission history and data access conceptually from the outset. Do not hard-code LTi-083 as the only possible vehicle.
- Private missions, location history and campsite collections by default. No sharing, publishing or community telemetry without affirmative permission.
- Defer multi-tenant deployment, billing, public distribution, community moderation and mass-market support. Later EarthRoamer-specific trail reports are a potential differentiator, not a v1 dependency.
- Keep personal and subscription content isolated from unrelated business systems. A dedicated private repository in the owner's existing Git environment is the preferred starting point, subject to access and intellectual property arrangements.

<!-- PAGE -->
## 3. Mission model and lifecycle

### 3.1 Mission types

| Type | Inputs | Optimized output |
|---|---|---|
| Relocation | Origin, destination, earliest departure, latest arrival, vehicle, preferences | Route, departure, staging and decision gates |
| Exploration | Starting location, days available, return/deadline constraints, risk profile, optional region | Promising destinations, weather windows, access and return plans |
| Expedition watch | Region or imported route, desired dates/duration, vehicle and tolerance | Opportunities or deterioration alerts; candidate relocation mission |

A single expedition can consist of a regional watch, a relocation to a staging area, an off-road expedition plan, and a return relocation. Each leg has its own dates and constraints; changes in one leg should be visible to the others. The application is mission-centric, with the map as its primary spatial visualization.

### 3.2 Mission lifecycle

**Concept → Watch → Plan → Ready → Active → Hold/replan → Arrived → Review.** A mission may also be postponed, cancelled or archived. Watch and plan can coexist. An owner explicitly activates an itinerary; subsequent replans are proposed rather than silently imposed. Pausing or cancelling a mission stops its scheduled notifications. An arrival can be suggested from GPS but should be confirmed before the watch is terminated.

### 3.3 Constraints and preferences

| Hard constraints | Soft preferences (operator adjustable) |
|---|---|
| Legal access and verified physical limits | Preferred departure and route |
| Minimum fuel and essential resource reserves | Preferred driving hours and daylight travel |
| Latest arrival and fixed commitments | Arrive with nearly full fuel for storage |
| Excluded roads and mandatory waypoints | Campsite type and convenience |
| Explicit personal-safety boundaries | Minimize congestion and unnecessary relocation |

**MIS-01:** The owner shall be able to edit each mission, its deadlines, daily driving plan, required stops and contingency options; distinguish hard constraints from soft preferences.

**MIS-02:** The system shall propose departures, delays, extensions of a driving day, early stops or detours when these improve risk or adventure-time outcomes. Show which preference is traded, by how much, and why. A deadline conflict is reported as infeasible, not solved by crossing a safety or legal gate.

**MIS-03:** Maintain multiple candidate routes and date/time scenarios, with a selected baseline and a history of recommendations. Show elapsed time, remaining time, planned arrival, usable expedition time and conflicts. Preserve the operator's original plan for comparison.

**MIS-04:** Support user-defined home bases, destinations, camps and vehicle storage locations; do not infer vehicle location from the owner's phone unless an active trip explicitly associates the devices.

<!-- PAGE -->
## 4. Risk methodology and decision authority

### 4.1 Highway operational risk

Score each relevant road segment at its estimated passage time on an ordinal 0–5 scale (0 negligible, 5 severe; UNKNOWN is not zero). Initial weights, agreed for LTi-083:

| Factor | Weight | What it represents |
|---|---:|---|
| T — Traction | 40% | Snow, ice, refreeze, loss-of-control potential |
| V — Visibility | 30% | Fog, falling/blowing snow, stopping visibility |
| W — Wind | 15% | Vehicle stability, gusts, crosswind exposure |
| I — Interruptibility | 15% | Credible disruption and limited safe staging options |

RRI = 0.40T + 0.30V + 0.15W + 0.15I. The weights are operator-adjustable, normalized to 100%, and versioned with each assessment. Past experience in 50–60 mph crosswinds is not a safe-wind threshold. Flooding/washouts, crashes and other material hazards must be displayed explicitly even when not covered by the four factors.

**RSK-01:** Display individual factor scores, evidence, confidence and time/location of each significant hazard. Do not represent ordinal scores as calibrated accident or closure probabilities. Document the scoring rubric and flag absent inputs; no precise composite when essential inputs are unknown.

**RSK-02:** Show peak segment RRI and peak individual hazards, plus cumulative Risk Exposure Hours (REH = sum of segment RRI × estimated segment driving hours). Report hazardous mileage and driving time. Do not let low-risk segments average away severe hazards. Treat REH as a comparative index, not a probability or validated measure of harm.

**RSK-03:** Compare risk profiles, trip duration, timing and confidence side by side. Recommend a reasoned alternative without imposing a universal peak-versus-cumulative tradeoff; the operator may adjust weights and inspect the consequences. Physical hazards remain unchanged when legal access is confirmed. Avoid double-counting wind or snow in interruptibility without separate credible operational consequences.

### 4.2 Independent decision gates

| Legal status | Operational assessment | Recommended action |
|---|---|---|
| PASS | G / favorable | Proceed if operator accepts conditions |
| PASS | Y / caution | Reassess at gate; conditions may warrant HOLD |
| PASS | R / unacceptable hazard | HOLD or reroute |
| FAIL | Any | Mandatory HOLD or reroute |
| UNVERIFIED | Any | Verify before entry; never imply clearance |

**RSK-04:** Severe traction, inadequate stopping visibility, dangerous wind/terrain or other unacceptable personal-safety exposure can independently trigger HOLD, regardless of composite score. Display the underlying reason. Legal failures always override route rankings. An operator may explicitly reject the system recommendation or record an emergency deviation (RSK-05); neither action changes the legal finding, operational hazard rating or system recommendation. Numeric color thresholds and detailed safety rubrics require separate review and validation.

<!-- PAGE -->
### 4.3 Operator overrides and emergency decisions

**RSK-05 — Operator decision and explicit override.** Maintain three independent fields: legal finding (PASS/FAIL/UNVERIFIED), system operational assessment and recommendation, and operator decision. The operator may explicitly override a recommendation or record a decision to proceed despite an adverse finding. This is not an authorization to violate a restriction: verified mandatory restrictions and full closures continue to block automatic selection as lawful routes; preserve R-L/R-X, the underlying evidence and HOLD/REROUTE recommendation. Never change FAIL or UNVERIFIED to PASS on the basis of operator intent.

**RSK-06 — Emergency assistance.** Provide an emergency workflow independent of route legality, including a readily accessible 911 option, current or last-known coordinates and timestamp, lawful routes to appropriate emergency assistance, and safe staging or responder rendezvous options where known. Seek direction from emergency responders or the responsible road authority when access is restricted. Do not assume an emergency exemption; separately record any verified authority instruction and its scope/time. Continue tracking, data refresh, ETA updates and critical alerts even when an operator deviates from the recommended plan. Do not offer bypass instructions for a verified prohibited segment.

**RSK-07 — Override record and interface.** Use an explicit acknowledgement when safely parked or by a passenger; distinguish advisory acknowledgement from a decision override. Record the time, operator decision, affected segment, source evidence, applicable restriction and assessment, and optional reason. Do not require a reason or lengthy interaction before emergency assistance; allow later annotation. Keep warnings visible, refresh the finding independently, and re-alert on material changes. Scope overrides to the affected decision, not a blanket suspension of safeguards. Allow later review and revocation.

**Acceptance A9 — Explicit override / emergency deviation.** In a synthetic wind closure affecting an 18,000-lb RV, record the operator’s decision to continue due to a passenger emergency. The legal state remains FAIL, the route retains R-L, and the recommendation remains HOLD/REROUTE. Demonstrate continued hazard monitoring, access to emergency assistance, separate recording of authority instructions, and a reproducible audit record. No automatic legal clearance, suppressed critical alert or unlawful bypass routing.

<!-- PAGE -->
## 5. Mode 1 — Highway planning and destination discovery

**PLN-01 — Route generation.** Discover alternative legal highway corridors automatically; also accept user-defined routes, mandatory waypoints, preferred highways and exclusions. Evaluate a route against vehicle dimensions, weight and known access limits. Unknown restrictions are not affirmative clearance. Preserve supplied route geometry, warn when generated routing deviates, and validate against the intended corridor before reporting distances.

**PLN-02 — Departure optimization.** Compare multiple candidate departure dates and times, travel speeds, stops and alternate corridors. Forecast hazards at anticipated segment passage, not merely by day or city. Support delays, split days, longer days where safe, holding and rerouting. Model travel time with realistic speed/grade/traffic/stop allowances; never use the vehicle speed rating as a target. Display assumptions and daylight margins.

**PLN-03 — Forecast intelligence.** Sample weather along the route and at higher-risk terrain such as mountain passes. Include antecedent snow, freeze/thaw, expected snowfall timing and amounts, precipitation type and probability, temperatures, visibility, wind direction/sustained/gust speeds and flooding when relevant. Estimate headwind/crosswind relative to road bearing when supported. Separate current observations, anticipated passage conditions and uncertainty. Compare successive forecast runs and explain material changes.

**PLN-04 — Scenario comparison.** Present a departure-date × corridor matrix with risk profiles, legal status, estimated duration, distance, staging, confidence and the reasoning for recommendations. Distinguish weather-only rank from overall operational preference; a route can have better weather but consume more adventure time. Retain prior rankings and inputs; mark inferred/reconstructed historical rankings as such.

**PLN-05 — Staging.** Treat safe overnight or temporary parking as a primary routing constraint. Find options before difficult segments, likely interruption points and decision gates. Include dispersed road-adjacent sites, Harvest Hosts, permitted retail lots, travel plazas/truck stops, rest areas and RV parks. Apply the preference and evidence rules in section 5.1. Show access, size suitability, parking/overnight permission, duration, plowing, availability, provisions and communications needs, with primary, early-stop and extended-drive choices where feasible. Unknown permission/availability requires confirmation. Do not direct the operator to shoulders, plow paths or closure queues.

**PLN-06 — Logistics.** Estimate fuel use and reserves, support one or more refueling stops, and account for water, waste, provisions and extended holds when relevant. Allow the operator to suppress irrelevant resource stops. Do not assume winter water, dumping or parking is available. For LTi-083's relocation example: no water replenishment; one diesel stop in the latter half if reserves allow, preferably near the destination.

**PLN-07 — Regional discovery.** Given a starting point, available days and preferences, identify candidate geographic areas within a feasible out-and-back time budget. Evaluate highway access and egress, seasonal closures and preliminary terrain/weather conditions. Estimate usable expedition time after relocation. Explain rejected or uncertain options. Defer detailed off-road suitability to validated Mode 3 capabilities.

<!-- PAGE -->
### 5.1 Relocation staging and campsite triage (v1 core)

**CAMP-01 — Default relocation hierarchy.** Rank eligible overnight candidates by the following configurable soft preferences. Distance means actual drivable access-road distance from a usable highway exit, not straight-line distance. Five road miles is the default maximum search distance for dispersed camping, not a mandatory limit on every campsite type. Dispersed sites within one mile remain eligible but are less preferred than those farther from the highway; the preference reflects perceived separation/security, not a guarantee of safety.

| Rank | Default preference |
|---|---|
| 1 | Dispersed camping within 5 road miles of a highway exit; preferentially more than 1 mile and up to 5 miles. |
| 2 | Harvest Hosts (subject to membership, host permission and reservation/stay conditions). |
| 3 | Walmart or other explicitly permitted retail parking. |
| 4 | Truck stops and travel plazas. |
| 5 | Highway rest areas where overnight stays are permitted. |
| 6 | Conventional RV campgrounds. |

**CAMP-02 — Eligibility before preference.** Assess legal parking/camping permission, stay duration, seasonal opening, access and egress passability, width/height/weight/turnaround, space for LTi-083, plowing, flood and weather exposure, detour time, fuel/resource needs and ability to hold as long as required. Confirm reservation/host requirements when applicable. Identify whether communications are adequate for mission commitments; Wi-Fi or Starlink availability is not inferred. Do not presume a pullout, retail lot or rest area permits overnight camping. Display unknown items and verification contacts separately from confirmed facts. A lower-ranked stop before a hazard may be much better than a preferred site beyond it. No need to favor hookups for a self-contained vehicle.

**CAMP-03 — Daily staging alternatives.** For each relocation day, identify a primary overnight, an earlier safe hold/short-stop contingency, and an extended-drive opportunity where available and feasible. Calculate access-road detour and return time, timing before closures/darkness, fuel implications, next-day weather exposure, ability to hunker down and effects on usable adventure time. Compare tradeoffs, not just review ratings. If a site has no credible evidence of legality, access or suitability, label it unverified and provide an alternative; do not claim it is a viable confirmed stop.

**CAMP-04 — Mission upgrade.** Continuously evaluate the active staging plan for opportunities to improve it, even without a deterioration trigger. Propose an explicit “Accept upgrade” or “Stick to the plan” choice, explaining additional driving/detour, risk and confidence changes, daylight, resources, next-day consequences and disadvantages. Require operator acceptance before changing the selected plan. Declining retains the original plan and does not mute subsequent material hazard alerts; avoid repeatedly presenting the same unchanged opportunity. Present critical HOLD recommendations separately from discretionary upgrades. No interactive decision required of a moving driver.

<!-- PAGE -->
### 5.2 Personal campsite intelligence (v1 core)

**CAMP-05 — Visited campsite library.** Maintain a private, persistent map and searchable list of visited camps, with owner-defined saved candidates kept distinct from actual visits. Support manual add/edit, save from a mission or imported waypoint, and explicit confirmation of a visit. Never automatically equate a GPS stop with permission, overnight use or a successful camp. Preserve the history of multiple visits and conditions rather than replacing observations with an undated rating.

| Record group | Suggested fields |
|---|---|
| Identity and location | Name, coordinates, campsite type, access route/exit, source links, date added, visit dates. |
| Operator experience | Security perception, solitude, noise, scenery, access quality, size/turnaround fit, Starlink sky view, cellular/Wi-Fi observations, photos and notes, would-return flag. |
| Operational facts | Permission source/date, stay limits, fees/reservation, seasonal access, plowing, fuel/provisions nearby, water/dump if relevant, actual hold duration, weather and access/egress observations. |
| Provenance and confidence | Vehicle/configuration at visit, observed versus third-party facts, last checked/visited, unknown or changed conditions. |

**CAMP-06 — Reuse and portability.** Surface personal favorites and prior successful staging locations in future planning, with visit date and season; a historic successful stay is not proof of current permission or passability. Allow filters by type, geography, access, suitability and would-return status. Provide offline access to mission-relevant personal records and owner-controlled import/export (CSV/GPX or equivalent; notes preserved in a companion export if needed). Keep the operator's observations distinct from licensed provider content; export only material the owner has rights to export. No required Notion integration; a later interoperable export can support other personal knowledge tools.

**CAMP-07 — Privacy and field use.** Personal campsite locations, photographs, reviews and history are private by default. Do not automatically publish to a provider or other owners. Permit selective editing/deletion/export. Keep data capture lightweight when parked; optional fields can be completed later. Future community sharing requires explicit opt-in and provider/land-access compliance.

<!-- PAGE -->
## 6. Mode 2 — En-route operations

**OPS-01 — Position and passage prediction.** With operator authorization, receive GPS position, timestamp, accuracy, heading and speed from the active vehicle-associated iPhone. Map-match against the selected route; detect detours and off-route uncertainty. Recalculate downstream ETA, weather exposure, fuel/staging feasibility and decision gates from actual progress. Support manual position/waypoint reports and optional future APRS integration. Never assume a stale fix represents the current vehicle position.

**OPS-02 — Continuous monitoring.** An active trip shall receive updates independent of foreground app use, where platform permissions, connectivity and provider terms permit. Check authoritative road and weather feeds at a frequency appropriate to source freshness. Initial design targets: poll eligible fast feeds about every 5–15 minutes; provide routine situation reports at about 30-minute intervals; alert promptly after material changes are detected. These are target service levels, not a promise of delivery or real-time agency reporting.

**OPS-03 — Decision gates.** Display the next gate, distance/time to gate, affected segments, legal status, traction/visibility/wind/other risks, source age and recommended action. Identify a suitable hold location before the hazard and update contingencies as closures emerge. Recheck before committing to exposed passes or remote stretches. Distinguish a planned gate from the actual location of a closure.

**OPS-04 — Replanning.** When a storm arrives earlier, road restrictions change, actual progress slows or a staging option becomes unavailable, propose HOLD, reroute, push safely to a better stop, or revise departure. Show the evidence and delta from the active plan. Require operator selection before changing the active route. Offer discretionary staging upgrades per CAMP-04 with accept/retain choices; continue monitoring and warning regardless of the choice. Retain prior plan and decision history.

**OPS-05 — Notifications.** Provide critical alerts (applicable closure, major hazard, loss of required data ahead of a gate), advisories (forecast change, staging recommendation, approaching gate) and routine reports. Include source observation and retrieval time, affected direction/segment, distance if known, and actionable text. Deduplicate unchanged events; escalate materially changed hazards. Record delivery status where available; never equate sent with received. Native DOT alerts remain an independent safety channel.

**OPS-06 — Driver interface.** Prioritize glanceable and spoken alerts, large readable status and concise next action. Avoid complex touch interaction while driving; reserve route editing and detailed review for safely parked use. Provide explicit stale/offline/unknown indicators and last-known plan. If GPS permission, battery, network or backend access fails, clearly degrade to manual check-ins and official sources. No silent all-clear or assumed continued legal status.

**OPS-07 — Review.** End or pause monitoring on operator confirmation, archive decision logs and observed data, and support post-trip review of forecasts, actual progress, staging choices and false/missed alerts. Personal trip records remain private. Offer to save confirmed overnight locations and the operator’s visit observations to the personal campsite library (CAMP-05).

<!-- PAGE -->
## 7. Expedition opportunity watches and Mode 3

### 7.1 Persistent opportunity library (v1 foundation)

**EXP-01:** Store prospective expeditions over multiple years, including user-defined regions, curated expedition candidates, and authorized imported tracks from Revere Overland, Overland Trail Guides and other sources. Record source, version, license, region, intended dates, expected duration, routes, camps and user notes. Support manual activation/deactivation, date ranges and seasonal recurrence. Do not redistribute third-party files or upload them to cloud services without appropriate rights.

**EXP-02:** Monitor both regions and specific GPX routes for promising windows. Target early notice about 14 days ahead when predictive information exists; qualify long-range guidance as low-confidence and refine toward departure. Sample historical and forecast weather along a track, not only at its nearest town. Identify potentially impacted subsegments and state what evidence is missing. A watch may produce a suggested staging relocation mission from the vehicle's stored or verified location.

### 7.2 Terrain Passability Intelligence (TPI; full capability later)

The primary concern is getting in, moving through and getting out, not camping comfort. A sunny forecast after heavy rain may be a poor window. Model terrain susceptibility and recovery as well as forecast precipitation. Consider 7/14/30-day antecedent precipitation, snowpack, melt, soil moisture, freeze/thaw, elevation, drainage, wash crossings, surface, trail difficulty, width/clearance/turnarounds, isolation, access rules and bailout options. Use verified reports and model indicators with uncertainty. A GPX line is not proof of passability, legality or physical fit.

**EXP-03:** Keep distinct risk dimensions for entry (can the expedition begin?), transit (immobilization or vehicle damage), delay (ability to hunker down within resources/deadline) and egress (ability to return to pavement). Allow owner-selected tolerances for vehicle/immobilization risk; distinguish inherent technical difficulty from weather-induced difficulty. Personal safety and legal access remain independent conservative gates. No inference of injury tolerance from vehicle-risk preferences.

**EXP-04:** Recommend the best evidence-supported operating areas and time windows. Avoid recommending an expedition with a poor entry prospect simply because it is sunny during the requested dates. Explicitly evaluate weather during the entire expedition, including egress, and the consequences of unexpected rain or a one-to-two-day hold. Never invent calibrated passability percentages.

**EXP-05:** For long routes, flag individual segments; propose verified or explicitly unverified bypass candidates, shorter loops and bailouts where feasible. Preserve the original GPX and produce an annotated alternate GPX for Gaia or onX Offroad when supported. Validate public motor-vehicle access and EarthRoamer fit before calling an alternative viable; otherwise flag for reconnaissance. Detailed off-road routing, campsite recommendations and suitability modeling are deferred until data and field validation support them.

<!-- PAGE -->
## 8. Intelligence, legal restrictions and data quality

**DAT-01:** Every source record shall carry source identity/link, observation or model issue time, valid period, retrieval time, geographic coverage, units, direction and data quality where applicable. Distinguish observation, forecast, model estimate, operator report and inferred assessment. Explicitly represent missing, stale, conflicting and geographically uncertain records; retain raw evidence or reproducible references where licensing permits.

**DAT-02:** Preserve exact official restriction wording, effective time, direction, affected segment/mileposts, weight threshold/basis and vehicle class. Compare with loaded GVW, rated GVWR, private/commercial status, drivetrain, tires, tread and carried/installed traction equipment. Distinguish seasonal carry laws, activated installation laws, weight-based restrictions, advisories and full closures. Rules must be jurisdiction-specific, effective-dated and independently reviewed. Current closures cannot be assumed to persist into future passage; forecasts cannot be labeled confirmed closures. Unknown or conflicting legal status requires verification before entry.

**DAT-03:** For each agency, test whether the feed includes all restrictions shown to motorists. Official DOT signs and authorities take precedence over inferred or secondary data. Where access is incomplete, surface direct official links and manual verification. AI may help interpret text; a deterministic, reviewed rule or explicit uncertainty must control the legal gate. Never fabricate measurements or legal clearance.

### 8.1 Candidate data sources (feasibility to be verified)

| Domain | Initial candidates | Required capability |
|---|---|---|
| Weather | NWS forecasts/alerts/observations; NOAA WPC, NBM, GFS; ECMWF where authorized | Timestamped point/gridded forecasts; snow thresholds, winds, historical weather |
| Highway | COtrip/CDOT, WYDOT, UDOT, NMRoads, AZ511 | Conditions, restrictions, incidents, cameras where accessible |
| Maps and routing | OpenStreetMap-derived data; compatible routing and map providers | Route geometry, access constraints, attribution and offline rights |
| Public land and terrain | BLM, USFS MVUM, NPS, terrain/soil/snow data | Land access, road status, surface susceptibility, elevation |
| Camps and trails | Open/public sources, personal records, authorized commercial providers and GPX imports (section 8.2) | Staging and permitted route data, with provenance and license controls |

API access, credentials, coverage, quotas, refresh cadence, caching, offline and redistribution rights are not established by this specification. Do not rely on scraping private subscriptions or bypassing access controls. Camera analysis is optional and must show observation age and limitations; imagery cannot establish that an entire segment is ice-free. No live legal determinations are made in this document.

<!-- PAGE -->
### 8.2 Campsite and trail source triage

The integration layer shall support independent provider adapters, authorized file imports, personal records and source links. Subscription access alone does not authorize programmatic retrieval, caching, redistribution or server processing. The following are proposed investigation priorities, not established access agreements. Prioritize usable highway staging for v1 over a comprehensive commercial trail catalog.

| Source / group | Use and priority | Intended integration path (verify) |
|---|---|---|
| OpenStreetMap | v1 baseline: road network, exits, parking, fuel, travel plazas | Open geodata under applicable attribution/licensing; POI presence is not permission |
| BLM, USFS, NPS, Recreation.gov; state DOT and operator sites | v1 baseline: public land/access rules, official camps and staging | Public APIs/GIS/official pages where permitted; validate local restrictions and coverage |
| iOverlander | High: dispersed and informal overnight staging | Seek authorized access/partnership; do not assume bulk export or subscription API rights |
| Campendium | High: RV overnight options, reviews and suitability | Seek authorized access; permitted trip/waypoint imports or links |
| Harvest Hosts | High: preferred member staging | Explore account-linked partnership; user confirms host conditions and reservations |
| The Dyrt | Medium-high: dispersed and developed camp reviews | Explore authorized API/partnership; source links/manual lookup fallback |
| Trails Offroad | High for trail assessment; Mode 3 foundation | Authorized personal GPX/local-only storage where required; no unapproved cloud sharing |
| Revere Overland / Mapkind; Overland Trail Guides; BDR | High for expedition library | User-authorized route/waypoint import; provider-specific permission checks before software/cloud use |
| Personal campsite and track library | v1 core: firsthand, vehicle-specific evidence | Owner-controlled records/import/export; separate from provider content |

**DAT-04 — Provider triage and permissions.** During Sprint 0, create a provider capability/rights matrix covering availability, legal use, subscription/account linkage, API/export formats, query and storage rights, offline use, retention, quotas, cost, freshness, attribution and privacy. Record evidence of permission before implementing a commercial integration. Prioritize iOverlander, Campendium and Harvest Hosts for staging; investigate The Dyrt alongside them; defer detailed off-road enrichment while supporting authorized GPX ingestion. Do not treat this order as a procurement or partnership commitment.

**DAT-05 — Resilient integration.** Use source-specific adapters with a common campsite/trail schema, geographic deduplication without discarding conflicting reports, dated provenance, and rights-aware storage/sync/export. If data is inaccessible, stale or revoked, show gaps and authorized manual lookup or deep-link alternatives. Keep local-only content on the authorized device; do not upload to cloud or AI services unless rights permit. The core planner must work with lawful public data, operator records and manual confirmation even when no commercial integration is available. No provider scraping, credential sharing or access-control bypass.

<!-- PAGE -->
## 9. User experience, maps and output contracts

**UX-01 — Mac planning workspace.** Mission list, editable constraints, candidate route/departure-date comparison, primary map, segment hazard profile, overnight plan and intelligence history. The owner can drill from a one-minute summary to raw evidence, change weights and see rankings recalculate. Watch dashboard shows active and prospective missions, reasons for opportunities and changed conditions.

**UX-02 — iPhone field workspace.** Selected mission, current/last-known position, next decision gate, short actionable summary, legal and operational status shown separately, and nearby staging. Provide a parked-use detailed map and evidence view. Cache the route, key waypoints and last-known intelligence with timestamps; offline data is not current road intelligence.

**UX-03 — Map convention.** Color route lines only by conditions at anticipated passage: green (G, favorable), yellow (Y, caution), red (R, unacceptable/verified closure), gray (unknown or insufficient data). Identify corridors by text, not hazard colors. Show present-day closures in a separately timestamped layer. Change color at segment boundaries. Supply redundant text/symbols for accessibility and readable labels. Geographic outputs must derive from validated geometry, not a generative map illustration.

| Code | Meaning | Use |
|---|---|---|
| V / T / W / F | Visibility / traction / wind / flooding or washout | Append to every relevant yellow/red hazard rating |
| L | Verified applicable mandatory legal restriction | Always red; never predicted closure |
| X | Verified full road closure | Always red |
| C / CX | Verified crash / full crash closure | CX always red; never forecast a crash |

Examples: Y-VT, Y-VTW, R-WL, R-WXT, R-CX. G has no suffix. An advisory alone is not L. Unknown legal access is shown separately even if forecast conditions look favorable.

**UX-04 — Staging and exports.** Open triangle with overnight number; dashed outline for backup; short type label below (DC dispersed, RS rest area, WM/Walmart, TS travel stop). Mark fuel, decision gates and actual closure locations distinctly. Export GPX tracks and named waypoints with relevant hazard suffixes, source timestamps/metadata where supported, and a companion briefing when export formats cannot represent risk or legal state. Test import into target navigation apps; do not promise that external apps preserve colors or metadata.

**UX-05 — Briefs.** Provide concise numerical morning and en-route summaries: lead recommendation or HOLD; corridor comparisons; forecast high/low, probability/type/amount/timing, winds, critical gates, legal text and confidence; staging and material changes. Mark unavailable values N/A. Retain forecast issue time and DOT observation time. Show a preference-history chart with changes attributed to weather, observations or revised operational analysis.

<!-- PAGE -->
### 9.1 Time-based weather decision charts

**UX-06 — Passage-window forecast charts.** For any critical waypoint or hazardous road segment, show weather variables against a local date/time x-axis, with a vertical anticipated arrival marker and a shaded entry-to-exit passage interval, including earliest/latest plausible times. Show source, model issue time, forecast interval, units and uncertainty; distinguish actual observations and forecast values. Offer precipitation probability/type, snowfall accumulation or exceedance probability, temperatures, wind/gust and road-relative wind components, visibility and other material hazards when supported. Do not confuse precipitation probability with hazardous pavement or accident probability.

**UX-07 — Thresholds and weather margin.** Allow the operator to select analytical thresholds (e.g., 50% snowfall probability). Display threshold lines, forecast crossing times or intervals and the margin between expected exit (also conservative latest exit) and the first relevant threshold crossing. Identify a negative margin or an overlap with the passage interval; show unknown when the data cannot resolve a crossing. Do not infer finer timing than forecast resolution supports or imply that a threshold defines safe passage. Update the plot and margin when the operator changes departure, driving assumptions, staging, or when GPS progress or forecasts change. Alert on material loss of margin before a decision gate.

**Acceptance A8 — Passage-window timing.** Using labeled synthetic hourly data for Vail Pass, place a 50% probability threshold and a planned passage of 1230–1330. Move the expected passage later as departure or progress changes; recalculate clearance margin, identify threshold overlap and show a material-deterioration alert. Test missing intervals, time-zone/date boundaries, uncertain ETA and forecast updates. Preserve forecast provenance and never treat the threshold as operational or legal clearance.

<!-- PAGE -->
### 9.2 Trip communications plan (future add-on; not a v1 dependency)

RoamOps should eventually produce a mission-specific communications plan for relocation and off-road expeditions. This supplements the existing emergency workflow (RSK-06) and does not delay delivery of the highway planner. Prepare a printable/offline reference for the anticipated route and campsite areas; refresh before departure and on material route changes when connectivity permits.

**COM-01 — Local agency and assistance directory.** Identify the responsible jurisdiction, forest/ranger district or park unit along the route and at proposed camps. Provide verified direct contact numbers for local US Forest Service offices and other relevant BLM/NPS/land-management offices, highway authorities, sheriff/non-emergency dispatch and appropriate nearby medical or recovery assistance where supported. Include purpose (emergency, non-emergency, road/access inquiry), hours, geographic applicability, source and verification date. Distinguish 911 from administrative contacts; do not imply a ranger office is staffed around the clock or can dispatch emergency assistance. Flag unknown or stale numbers for verification. Show last-known position/coordinates and a communications fallback plan; do not infer cellular, satellite or repeater coverage is guaranteed.

**COM-02 — Amateur radio route plan.** Identify candidate amateur radio repeaters along the corridor, at camps and near egress routes, with location, call sign, output/input frequency or offset, required tone/DCS, mode, access restrictions, source, last verification, and estimated coverage where reliable. Include configurable operator-selected simplex/emergency-monitoring channels, subject to applicable rules; no assumption that any repeater is monitored or will summon help. Allow filtering to the operator's license, equipment and bands. Keep channel data editable and distinguish observed coverage from predicted coverage. Respect applicable FCC licensing and repeater policies.

**COM-03 — Radio programming export.** Provide an operator-reviewed channel list in a portable format (e.g., CSV) and, later, model-specific import/programming files compatible with supported Yaesu radios and their official or authorized programming utilities. Support a workflow in which the owner prepares an SD card on the Mac, where the selected radio actually supports that method. The exact Yaesu model, firmware, supported file schema, channel limits and tooling are open requirements. Validate RX/TX, offsets, tones, modes, duplicates, permitted bands and memory format against that model; never guess compatibility. Preserve a backup of existing memory settings, preview changes, require explicit confirmation and verify on the device before use. No automatic radio transmission or live hardware programming in the initial module.

**COM-04 — Mission package and offline use.** Group contacts and radio channels by route leg, decision gate and expedition region. Offer a compact trip communications sheet with primary/backup methods (cellular, satellite/Starlink or amateur radio as applicable), check-in plan, emergency contacts and source timestamps. Cache the approved version for offline access; mark outdated entries and changes. Export only authorized data. No implication that RoamOps can contact emergency services, transmit on radio or monitor distress traffic automatically unless a separately validated capability exists.

**Scope boundary:** All COM requirements are deferred. Preserve a mission/waypoint association for future communications records; do not make repeater data, direct phone lookup or radio export a Sprint 0–2 release gate. Model-specific implementation requires owner approval and hardware validation.

<!-- PAGE -->
## 10. Persistent monitoring and product quality

### 10.1 Monitoring horizons

| Horizon | Purpose and expected behavior |
|---|---|
| Strategic: 7–14 days | Scan activated future missions and expedition watches; identify potential opportunities, explicitly low confidence where appropriate. |
| Planning: 2–7 days | Compare departure windows, corridors, access and staging; refresh when material guidance changes. |
| Tactical: 0–48 hours | Refine passage timing, check official restrictions and decision gates; increase monitoring around departure. |
| Execution: next 0–6 hours | Track active route, source freshness and immediate decisions; event-driven alerts and routine reports. |

**MON-01:** Watches shall persist when the client apps are closed, with owner-configurable notification preferences. Detect improving as well as worsening conditions. Provide the reason an alert fired, what changed, relevant valid times, uncertainty and proposed next action. Avoid repeated notifications for an unchanged forecast. Display the last successful check and missed-check/service status. Do not claim the monitoring service is operating until deployment is verified.

### 10.2 Nonfunctional and safety requirements

**NFR-01 — Reliability:** Test stale/missing/conflicting feeds, API failures, invalid geometries, time-zone/clock changes, rerouting, GPS inaccuracy, notification failures and app termination. Use time-zone-aware timestamps; display local route time. A fresh observation elsewhere cannot clear a hazardous segment. Never suppress material data failures.

**NFR-02 — Explainability:** Every recommendation links to the input snapshot, risk rubric/version, vehicle/operator profile and assumptions used. Record alternatives considered, why they ranked differently, and human plan changes. Reproduce past assessments using saved snapshots or controlled fixtures, not newer live data.

**NFR-03 — Privacy/security:** Minimize GPS retention; let the owner disable tracking and delete/export trip history. Secure accounts, API credentials, device communications and backups. Keep credentials out of code and logs. Restrict access to imported subscription material. Keep personal campsite history private and export only authorized content. Future community reports require opt-in, provenance and appropriate privacy controls.

**NFR-04 — Validation:** Validate deterministic calculations and legal applicability with controlled fixtures and independently checked official records. Test mapping and GPX interoperability. Treat AI output as advisory; never use a model's confidence statement as proof of data quality. Shadow-test against official DOT information and operator judgment before reliance. This is decision support, not certified navigation or a guarantee of safe passage.

### 10.3 Measures of usefulness

Track usable expedition days/hours, time spent relocating or holding, warning lead time before gates, forecast revision accuracy where observations exist, data coverage/freshness, false or missed critical alerts, plan changes and operator satisfaction. Establish baseline and target values after field trials; do not invent safety-performance statistics or optimize these measures at the expense of legal/personal safety constraints.

<!-- PAGE -->
## 11. Acceptance scenarios and release gates

These examples come from the owner's actual planning workflow. They are test designs, not current forecasts or promises of passability. Use archived verified data where available and clearly labeled synthetic fixtures otherwise.

| Test | Scenario and expected result |
|---|---|
| A1 — Winter relocation | Compare Johnstown CO to St. George UT via NORTH (I-25/I-80/I-15), CENTRAL (I-70/I-15), SOUTH (I-25/I-40/US-89 via Fredonia/Hurricane). Evaluate multiple departures, passage hazards, rankings and route geometry. Show why a later departure changes the ranking. |
| A2 — Adaptive timing | Given a noon departure and next-day 1000 MT meeting constraint, propose Grand Junction or Rock Springs staging where feasible, with contingencies. Explain a longer first day rather than blindly enforce a preferred four-hour day. One late diesel stop, no water stop. |
| A3 — Legal gate | Synthetic WYDOT restriction for high-profile vehicles below 35,000 lb blocks an 18,000-lb RV even on bare pavement. An advisory alone does not trigger L. Test Colorado carry/activated rules with verified effective-dated fixtures. Unknown legal status remains UNVERIFIED. |
| A4 — En-route change | Simulated GPS delay plus an applicable downstream closure triggers updated ETA, alert and safe pre-closure hold candidates; no automatic route commitment. Disconnect feed/GPS and demonstrate explicit stale/unknown state. |
| A5 — Death Valley | Late-January regional watch from St. George proposes candidate areas within the time budget, with access/return screening and weather history. Dry forecast after heavy rainfall does not automatically earn favorable passability. |
| A6 — North Rim | April–May watch identifies a possible window about 14 days ahead, subject to data, seasonal access and confidence. Allows a relocation mission from a hypothetical Denver staging origin. Does not claim closed or unverified roads are passable. |
| A7 — Long imported route | Authorized 100+ mile GPX: sample route-specific historical/forecast conditions; flag impacted subsegments. Full Mode 3 later proposes alternatives, validates access/fit and exports original plus modified GPX. |

<!-- PAGE -->
### 11.1 Additional v0.3 acceptance scenarios

| Test | Scenario and expected result |
|---|---|
| A10 — Staging hierarchy | Synthetic sites at 0.5, 2 and 6 road miles from a highway exit, plus Harvest Hosts and other stops. Prefer an eligible 2-mile dispersed site; deprioritize 0.5 mile, exclude 6 miles by default, and allow radius adjustment. When access is muddy, permission unknown, or site beyond a closure, present a safer eligible alternative and the evidence. Test hold duration, overnight permission, plowing and big-rig suitability. |
| A11 — Mission upgrade | Original plan Rawlins; optional Rock Springs upgrade saves next-day exposure but adds travel today. Show benefit, cost, forecast confidence and legal/safety checks. Accept changes the selected plan; decline preserves it. Both retain monitoring, audit history and critical alerts. Test a subsequent new hazard and no silent reroute. |
| A12 — Personal campsite library | Save a confirmed visit and observations; search/filter on a later mission; show visit age and current permission unverified. Support offline access, edit/delete, multi-visit history and portable export of personal data without leaking restricted third-party content. |
| A13 — Provider fallback | Simulate unavailable/revoked commercial access, a local-only GPX, duplicate/conflicting camp reports and stale permission. Show source links, use lawful baseline data and manual confirmation, retain evidence/provenance and enforce rights-aware sync/export. |
| A14 — Communications (future) | For a synthetic mission, assemble dated direct agency numbers and route-specific repeater records; preserve offline access, distinguish emergency and non-emergency contacts, and flag unknown coverage. For an explicitly supported Yaesu model, export a reviewed channel file and verify against documented format/hardware; reject incompatible schema and invalid frequencies/offsets/tones. Deferred, not a v1 gate. |

A8 (passage-window charts) and A9 (operator override) remain mandatory, as specified in sections 9.1 and 4.3. A10–A13 extend the v1 acceptance baseline; no commercial partnership is required for the fallback test.

### 11.2 Proposed release sequence (not a delivery schedule)

**Sprint 0:** Prove weather and DOT feed access, coverage, licensing, timestamps, mapping and legal-restriction representation; establish synthetic fixtures, repository and vehicle schema; triage campsite/trail provider access and establish the public/manual baseline (DAT-04–05). Exit: documented evidence of feasibility, gaps and mitigations for the initial operating area.

**Sprints 1–2:** Deliver Mode 1 planner, then Mode 2 active monitoring. Include staging alternatives, personal campsite library, rights-aware provider fallback and opt-in mission upgrades. Exit: A1–A4 and A8–A13 pass under controlled tests, with real-source shadow trials and independently checked legal logic; no reliance on unvalidated outputs. A limited January field trial is desirable but not a deadline for operational deployment.

**Later increments:** Implement expedition library/watch foundations within v1; satisfy the screening portions of A5–A7. Subsequent Mode 3 work expands terrain suitability, verified alternatives, campsite intelligence and GPX handoff. No full Mode 3 release commitment until evidence supports passability claims. The optional communications module (COM-01–04; A14) is a separate later increment and is not on the v1 critical path.

<!-- PAGE -->
## 12. Implementation governance and approval items

### 12.1 Development model

The owner sets product direction, supplies operational experience, reviews visible capabilities and performs field acceptance tests. ChatGPT assists with requirements, architecture, work packages and review of supplied implementation evidence. Codex implements, tests, debugs and documents changes within the configured repository and permissions. Git is the authoritative history; neither conversation history nor a coding agent's memory is a substitute for approved specifications.

Use small reviewable increments, versioned changes, reproducible tests and working checkpoints. Codex must surface ambiguities, failed tests and implementation tradeoffs rather than make unapproved product or architectural decisions. Separate architecture selection, implementation and review where practical. AI review is not a substitute for qualified independent engineering/legal/security review before distribution or safety-critical reliance.

Proposed repository documents: `PRODUCT_SPEC.md`, `ARCHITECTURE.md`, `AGENTS.md`, `ROADMAP.md`, `DECISIONS.md` and `STATUS.md`. After product approval, prepare the architecture and Sprint 0 work package; this document does not authorize choosing or deploying a final technology stack.

### 12.2 Initial vehicle baseline (configurable, not universal)

| Field | Starting value |
|---|---|
| Vehicle / use | LTi-083; private high-profile RV; self-contained; 4WD |
| Actual loaded GVW | Approximately 18,000 lb; verify per trip |
| Rated GVWR, axle loads, dimensions | Obtain from vehicle documentation before legal/fit analysis |
| Tires | Michelin X Force ZL MPT 335/80R20; M+S, not 3PMSF; verify sidewalls/tread |
| Placard pressures / speed rating | 35 PSI front, 75 PSI rear cold; K (68 mph), verify applicability |
| Nominal highway planning speed | 65 mph, adjustable downward for conditions, limits and grades |
| Fuel capacity, consumption, range; carried traction gear | Confirm actual configuration; no invented assumptions |

### 12.3 Decisions requiring review before implementation

- Confirm detailed scoring rubrics, hazard/color thresholds, required inputs, freshness thresholds and fallback behavior; retain operator-adjustable risk weights and separate legal gate.
- Confirm vehicle dimensions/GVWR, tread, chain fit, fuel model, local/private map and subscription data rights. Validate applicable rules by jurisdiction and effective date.
- Choose routing, mapping, data storage, cloud monitoring, notification and AI architecture after Sprint 0 feasibility work. No final stack or cost commitment yet.
- Define minimum acceptable source coverage, alert performance and field-test acceptance criteria; assess independent review requirements before expanding to other owners.
- Establish repository access, ownership and cost controls in the existing business environment without mixing unrelated data or credentials.
- Confirm provider permissions, pricing and viable fallback before committing to any commercial integration. For the deferred comms module, confirm the exact Yaesu model/firmware, programming media and export tooling; validate contact/repeater sources before field use.

**Review outcome:** Approve, revise, or defer this v0.3 baseline. Record approved changes in the repository before Codex begins implementation. The next deliverables are the technical architecture and Sprint 0 work package/roadmap, not production code.
