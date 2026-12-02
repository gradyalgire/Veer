# Veer Technical Specification

**Course:** Computer Science Senior Design I\
**Advisor:** Dr. Jillian Aurisano\
**Team:** Grady Algire, Brady Cooper, Briar Elliot, Dominic Rowland, Aiden Ward\
**Document version:** 1.1 | December 2, 2026\
**Traces to:** [Requirements Document](Requirements_Document.md) **version 1.1** (December 2, 2026) and [Test Plan](Test_Plan.md) **version 1.1**

---

## 1. Version and Change Log

| Version | Date | Change | Author |
| --- | --- | --- | --- |
| D0 1.0 | 2026-10-02 | High-level design: C1 to C4, E1 to E4, interfaces I1 to I9, decisions D01 to D10. | Team |
| D1 1.1 | 2026-10-08 | C2 and C3 detailed: data model, allow-list validation, filter-then-rank selection, I2/I4 contracts, technology stack. | Team |
| D2 1.2 | 2026-10-13 | C1 state machine, C4, and glue components. I1 split into I1a/I1b/I1c and approval replies moved to I2 (R-04): D0's I1 mixed unrelated jobs and could not be tested alone. UsageEvent fields renamed (provider → service, attemptedAt → occurredAt, outcome values ok/error/throttled) and estCost added. MuteError exit and network/GPS-loss edge cases (EC-33, EC-34) added after peer review. | Team |
| 1.0 | 2026-10-30 | Consolidated D0 to D2 into this specification, traced to Requirements Document v1.0. Two small changes since the Week 7 review: (1) auth, config, and usage endpoints now use the `/api/v1/` prefix, because D1 §5.4 requires it for every endpoint and D2 had left it off; (2) the I2 speech stream path is fixed as `/api/v1/trips/{tripId}/speech` so C1 and C2 can be built against it (audio encoding stays open under G-08). GitHub Actions selected for CI. | Aiden Ward |
| 1.1 | 2026-12-02 | §6 matrix rebuilt from Requirements v1.1 and Test Plan v1.1: added Priority and Component columns (C1 to C4 and glue names match D2), and replaced the reserved TC-## IDs with the real test case IDs. REQ-09 now has TC-09. Fixed links to the D0 to D2 files, which pointed inside Requirements/. No design change. | Grady Algire |

---

## 2. Architecture Summary

Veer is a client-server system with a layered backend and a pipeline for speech ([D0 Block Diagram](../Design_Diagrams/D0_Block_Diagram.png); full design in [D0](../Design_Diagrams/D0_High_Level_Design.pdf), [D1](../Design_Diagrams/D1_Detailed_Design_Source.pdf), and [D2](../Design_Diagrams/D2_Detailed_Design.pdf)).

**Components.** **C1 Mobile Navigation** is the Android app. It is the only component that can change the active route or control the microphone, and it runs the trip state machine (D2 Figure 1). The backend holds three logical modules: **C2 Speech Understanding** turns an utterance into a validated, allow-listed constraint; **C3 Route Planning** turns constraints into a route proposal by filtering then ranking candidates; **C4 Usage Monitor** counts and caps provider calls. Four glue components support them: authentication, notifications, configuration, and logging. External dependencies are **E1** Android, **E2** OpenAI, **E3** Google Maps Platform, and **E4** Open-Meteo.

**Deployment.** C1 installs on the driver's own phone. C2, C3, C4, and the glue components run as one Node.js/TypeScript service on Render with a managed PostgreSQL database. They are modules in one service, not microservices (D0 §6). Provider API keys exist only on the server.

**Data flow** ([D0 Data Flow](../Design_Diagrams/D0_Data_Flow.png), [D0 Usage Flow](../Design_Diagrams/D0_Usage_Flow.png)).

- *Speech to route.* C1 buffers an utterance in memory (I1a) and streams it to C2 (I2). C2 gets a transcript and candidate constraint from E2 (I3), checks it against the allow-list, and returns it. C1 sends the constraint with trip context to C3 (I4). C3 fetches routes and places from E3 (I5) and, for rain, weather from E4 (I6), then returns a proposal. C1 speaks a confirmation of 15 words or fewer, waits for "okay" (interpreted by C2 over I2), and activates the route within 3 seconds. Audio is discarded after each step.
- *Mute.* A tap or the local phrase "Veer, stop listening" closes the send gate, clears the buffer, cancels in-flight requests, and stops the mic on the phone. No network call is involved.
- *Usage.* Before each paid call C2 and C3 ask C4 for quota; after it they record a usage event (I7, I8). Developers read per-trip totals through I9. No audio, transcript, or location reaches C4.

---

## 3. Interfaces and Data Formats

### 3.1 Component Boundaries

Every network request carries `requestId`. Every failure returns `Error = {code: string, message: string, retryable: boolean}`, and no failure ever applies a route (D0 §4).

| Boundary | Inputs | Outputs | Format | Protocol | Error behavior |
| --- | --- | --- | --- | --- | --- |
| I1a C1 ↔ E1 Mic | micControl (start, stop, forceStop); MuteEvent | PCMFrame[]; micState (listening, muted, error) | 16-bit mono PCM in memory; typed events | Android OS calls and callbacks | Mic still on 1 s after mute: force-stop, enter MuteError, drop post-request audio (EC-04). |
| I1b C1 ↔ E1 Location | locationControl (start, stop) | LocationFix | Typed record | Android OS callbacks | GPS lost: keep guiding on lastLocation, say "GPS signal lost" once, send no I4 until a fix returns (EC-34). |
| I1c C1 ↔ E1 Driver I/O | spokenText; destination entry (before driving) | Speech, screen, notifications | Strings; LatLng | Android TTS and UI | Notification permission denied: spoken notice only (EC-24). |
| I2 C1 → C2 | tripId, utteranceId, control (audio, cancel), audio, AudioMetadata | transcript, intent (propose, accept, reject, unknown), Constraint?, confidence (0 to 1), Error? | Binary audio frames plus JSON | Authenticated WSS (TLS) | invalid_audio 400; unsupported_constraint 422; unclear_speech 422; quota 429; provider_timeout 504. C1 asks for a repeat within 2 s and keeps the route. |
| I3 C2 → E2 | audio, metadata, allowedConstraintTypes, allowedIntents | transcript, intent, Constraint?, confidence, ProviderUsage | Provider audio stream plus JSON | Authenticated WSS (TLS) | Timeout, quota, or invalid output becomes an I2 error. Provider must not retain audio (G-03). |
| I4 C1 → C3 | tripId, LocationFix, destination, currentRoute?, Constraint[], tripRevision | RouteProposal? or Error | JSON | HTTPS POST | no_match 404/422; weather_unavailable 503; quota 429; timeout 504; stale_revision 409. All keep the active route. |
| I5 C3 → E3 | origin, destination, waypoints, query?, avoidHighways, avoidTolls, alternatives | RoutePlan[], Place[], attribution | Google JSON normalized to typed records | HTTPS | No match within 600 s: no_match. Quota or timeout: preserve guidance (EC-12). |
| I6 C3 → E4 | {location, expectedAt}[] | WeatherSample[], fetchedAt | Open-Meteo JSON normalized to typed records | HTTPS | Stale or missing data: warn and do not claim rain avoidance. |
| I7 C2 → C4, I8 C3 → C4 | checkQuota(service); recordUsage(tripId, service, operation, units, outcome) | allow, allow_warn, deny; Unit | Typed records | In-process call | Deny returns quota to C1. Database down: queue up to 500 events, retry every 30 s, allow calls (EC-16). |
| I9 Developer → C4 | from, to, groupBy; admin key | Counts and estimated cost per trip, day, or service | JSON | HTTPS GET | 400 invalid_range; 401 unauthorized; 403 forbidden; 503 usage_store_unavailable. |

### 3.2 Endpoint Table

| Endpoint | Interface | Auth | Success response | Errors |
| --- | --- | --- | --- | --- |
| `WSS /api/v1/trips/{tripId}/speech` | I2 | Access token | Interpretation result per utterance | See I2 |
| `POST /api/v1/trips/{tripId}/route-proposals` | I4 | Access token | `{proposal: RouteProposal}` | See I4 |
| `POST /api/v1/auth/register` | Auth | None, rate-limited per IP | accessToken, refreshToken, expiresIn (3600) | 429 rate_limited; 503 auth_unavailable |
| `POST /api/v1/auth/refresh` | Auth | Refresh token | accessToken, expiresIn | 401 invalid_refresh; 403 token_revoked |
| `GET /api/v1/config/client` | Config | Access token | version and client config values (no secrets) | 401 unauthorized; 503 config_unavailable (app uses cache) |
| `GET /api/v1/usage/report?from=&to=&groupBy=` | I9 | Admin key | Usage summaries | See I9 |

All paths use the `/api/v1/` prefix (D1 §5.4). A breaking change to any of them requires `/api/v2/`.

### 3.3 Message Payloads

Shared types follow D0: string = UTF-8, instant = ISO 8601 UTC, durations in seconds, distances in meters, `LatLng = {lat, lon}` in WGS84, `?` = optional.

| Record | Fields |
| --- | --- |
| Constraint | type: add_waypoint, avoid_precipitation, avoid_highways, avoid_tolls; value: string?; maxDetourSeconds: integer? |
| LocationFix | position: LatLng; accuracyMeters: number; capturedAt: instant |
| AudioMetadata | encoding: string; sampleRateHz: integer; channels: integer; utteranceEndedAt: instant |
| Place | placeId: string; name: string; location: LatLng |
| RoutePlan | routeId: string; geometry: LatLng[]; durationSeconds; distanceMeters; steps: RouteStep[] (instruction, location, sequence) |
| RouteProposal | tripRevision: integer; route: RoutePlan; selectedPlace: Place?; extraSeconds: number; confirmationText: string (≤ 15 words); warnings: string[] |
| WeatherSample | location: LatLng; validAt: instant; precipitationProbability: number? (0 to 1); precipitationRateMmPerHour: number? |

Constraint as a JSON Schema (the allow-list C2 enforces, D1 §3.1):

```json
{
  "type": "object",
  "required": ["type"],
  "properties": {
    "type": {"enum": ["add_waypoint", "avoid_precipitation", "avoid_highways", "avoid_tolls"]},
    "value": {"type": "string", "minLength": 1},
    "maxDetourSeconds": {"type": "integer", "minimum": 0, "maximum": 600}
  },
  "if": {"properties": {"type": {"const": "add_waypoint"}}},
  "then": {"required": ["value"]},
  "additionalProperties": false
}
```

I4 request and reply (D1 §5.4):

```json
POST /api/v1/trips/trip-17/route-proposals
{"requestId": "req-18", "tripId": "trip-17",
 "location": {"position": {"lat": 39.1031, "lon": -84.5120}, "accuracyMeters": 8, "capturedAt": "2026-10-30T21:00:00Z"},
 "destination": {"lat": 39.9612, "lon": -82.9988}, "currentRoute": null,
 "constraints": [{"type": "add_waypoint", "value": "McDonald's", "maxDetourSeconds": 600}],
 "tripRevision": 4}

200 OK
{"proposal": {"tripRevision": 4,
  "selectedPlace": {"placeId": "place-123", "name": "McDonald's", "location": {"lat": 39.18, "lon": -84.47}},
  "extraSeconds": 420, "confirmationText": "McDonald's adds about seven minutes.", "warnings": []}}
```

### 3.4 Database Schema

C1 keeps its TripSession and AudioBuffer (15 s cap) in phone memory only. C2 and C3 routing state is in memory and cleared at trip end. PostgreSQL holds only the tables below (D2 §2.2, §2.3).

```sql
CREATE TYPE service_t AS ENUM ('ai', 'maps', 'weather');

CREATE TABLE trip_usage (            -- one row per trip; deleted after 12 months
  trip_id        TEXT PRIMARY KEY,
  ai_calls       INTEGER NOT NULL DEFAULT 0,
  maps_calls     INTEGER NOT NULL DEFAULT 0,
  weather_calls  INTEGER NOT NULL DEFAULT 0,
  est_cost_total NUMERIC NOT NULL DEFAULT 0);

CREATE TABLE usage_event (           -- one row per call attempt; deleted after 90 days
  event_id    TEXT PRIMARY KEY,      -- caller-supplied; deduplicates retries
  trip_id     TEXT NOT NULL REFERENCES trip_usage(trip_id),
  service     service_t NOT NULL,
  operation   TEXT NOT NULL,
  occurred_at TIMESTAMPTZ NOT NULL,
  units       INTEGER NOT NULL,
  est_cost    NUMERIC NOT NULL,
  outcome     TEXT NOT NULL CHECK (outcome IN ('ok', 'error', 'throttled')));
CREATE INDEX ON usage_event (trip_id);

CREATE TABLE monthly_budget (        -- kept with no limit; holds no trip data
  service service_t NOT NULL,
  month   CHAR(7) NOT NULL,          -- e.g. '2026-10'
  used    NUMERIC NOT NULL DEFAULT 0,
  state   TEXT NOT NULL CHECK (state IN ('OK', 'Warning', 'Exhausted')),
  PRIMARY KEY (service, month));

CREATE TABLE installation (
  install_id         TEXT PRIMARY KEY,
  created_at         TIMESTAMPTZ NOT NULL,
  status             TEXT NOT NULL CHECK (status IN ('active', 'revoked')),
  refresh_token_hash TEXT NOT NULL); -- raw token never stored

CREATE TABLE alert_state (           -- stops duplicate budget alerts
  service      service_t NOT NULL,
  month        CHAR(7) NOT NULL,
  level        SMALLINT NOT NULL CHECK (level IN (80, 100)),
  last_sent_at TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (service, month, level));
```

The cap check is one atomic statement that refuses to pass the cap (D2 R-07), for example `UPDATE monthly_budget SET used = used + $cost WHERE service = $s AND month = $m AND used + $cost <= $cap RETURNING used;` where zero rows returned means deny.

---

## 4. Technology Stack

| Layer | Choice | Justification |
| --- | --- | --- |
| Mobile app | Android, Kotlin | Runs on the driver's existing phone (CON-01); Keystore for the refresh token (NFR-03); foreground service keeps mic and network alive (NFR-09); local mute path (REQ-11). |
| Backend | Node.js, TypeScript, Express | Integration work is I/O-bound with bounded timeouts (NFR-10); static types match the allow-list and contracts (REQ-06). MIT licensed. |
| Database | PostgreSQL (Render managed) | Atomic cap update (NFR-04); reliable trip and event IDs for usage records (REQ-14); retention job (NFR-08). |
| Speech and interpretation | OpenAI API | Hosted transcription and structured interpretation without training a model (REQ-01, REQ-06; CON-01). Accepted only with a written no-retention setting (NFR-01, G-03); fallback is on-device transcription (RK-01). |
| Routes, places, map | Google Maps Platform | Routes, place search, and base map (REQ-01, REQ-09, REQ-15); terms bound the design (CON-04). |
| Weather | Open-Meteo | Location- and time-indexed precipitation at low cost (REQ-08; CON-01). |
| Hosting | Render | One small web service plus database, smallest practical tier (CON-01); secrets in environment variables (NFR-03, NFR-06). |
| Authentication | Anonymous install tokens; 1-hour access token | No accounts needed; keys stay on the server (NFR-03). |
| Configuration | Versioned config file checked against a schema at startup | Tunable timeouts, thresholds, caps, retention (NFR-06). |
| Logging | JSON lines on Render, 30 days, redaction filter; Logcat in debug builds only | Traceable by requestId with no private data (NFR-05, NFR-01). |
| Transport | TLS for HTTPS and WSS | Protects audio and tokens in transit (NFR-01, NFR-03). |
| CI | GitHub Actions | Free for the team's GitHub repository (CON-01); runs tests with mocked providers on every push so contract changes are caught before integration (NFR-02, RK-08). |

---

## 5. Known Constraints

| ID | Constraint | Rules out | Forces |
| --- | --- | --- | --- |
| CON-01 | Team-funded; free tiers and Maps credits; driver's own phone. | Purpose-built hardware; paid services beyond the caps; a distributed cloud setup. | One Render service and smallest database; C4 caps and 80/100% alerts (NFR-04); mocks in tests (RK-05). |
| CON-02 | No raw audio retained; indicator and one-tap mute before any in-car demo. | Audio files, audio or transcripts in logs, debug recordings, providers that retain audio. | In-memory AudioBuffer capped at 15 s; local mute path (D02); E2 no-retention gate (G-03) with on-device fallback; trip-scoped constraints. |
| CON-03 | ORC 4511.204: voice-operated use only while driving. | Any feature that needs a screen tap while moving, including tap-to-approve. | Spoken "okay" approval (D07); destination chosen before driving; tap mute is for passengers or a stopped driver. |
| CON-04 | Google Maps terms: place data cached 30 days at most; no competing base map. | Swapping in a cheaper tile provider; storing provider data by default. | Google base map; any future cache expires within 30 days; if in-app guidance is not allowed, hand off to the Google Maps app (G-04). |
| CON-05 | One short sentence per spoken reply. | Long spoken explanations. | 15-word confirmation limit; EC-05 replaces long text with a place-and-minutes summary. |
| CON-06 | Rank businesses only by stated preference and detour cost. | Paid placement; popularity ranking. | C3 filter-then-rank with a deterministic tie-break on lower extraSeconds, then shorter duration (D1 §3.2). |

---

## 6. Traceability Matrix

Every REQ, NFR, and CON in Requirements Document v1.1 has one row, and every row has at least one test case in Test Plan v1.1. Every test case names the row it verifies, so no test is orphaned either. Component names match D2 and §2 of this document. The same matrix is in Section 3 of the repository README.

| Req ID | Description | Priority | Component (D2 / Spec name) | Design element (D0/D1/D2) | Test cases | Status |
| ------ | ----------- | -------- | -------------------------- | ------------------------- | ---------- | ------ |
| REQ-01 | Add a stop by voice, detour ≤ 600 s | Must | C3 Route Planning; C2 Speech Understanding | D1 §3.2 filter-then-rank; C2 add_waypoint; I4; I5 | TC-01.1, TC-01.2, TC-01.3 | Designed |
| REQ-02 | Confirmation ≤ 15 words | Should | C3 Route Planning; C1 Mobile Navigation | RouteProposal.confirmationText; config confirmation.maxWords; D2 EC-05 | TC-02 | Designed |
| REQ-03 | Activate only after "okay" | Must | C1 Mobile Navigation; C2 Speech Understanding | D2 Figure 1 AwaitingApproval; onApprovalReply; D0 D07 | TC-03.1, TC-03.2, TC-03.3 | Designed |
| REQ-04 | Route active ≤ 3 s after "okay" | Should | C1 Mobile Navigation | D2 Figure 1 Activating; activation.maxSec; D1 §3.2 proposal prepared before approval | TC-04 | Designed |
| REQ-05 | No match: keep route, prompt ≤ 3 s | Should | C3 Route Planning; C1 Mobile Navigation | C3 no_match; D2 EC-09; C1 Recovery | TC-05 | Designed |
| REQ-06 | Unparseable: keep route, prompt ≤ 2 s | Must | C2 Speech Understanding; C1 Mobile Navigation | D1 §3.1 allow-list validation; unclear_speech; D2 EC-07; recovery.promptSec | TC-06.1, TC-06.2, TC-06.3 | Designed |
| REQ-07 | "No" gives next candidate | Should | C3 Route Planning; C2 Speech Understanding | D2 Figure 1 AwaitingApproval → Planning; I4 | TC-07 | Designed |
| REQ-08 | Avoid rain, warn if no data | Should | C3 Route Planning | D1 §3.2 weather ranking; I6; E4; weather.* config; D2 EC-12 | TC-08 | Designed |
| REQ-09 | Avoid highways and tolls | Could | C3 Route Planning | D1 §3.2 avoidance flags; I5 avoidHighways/avoidTolls | TC-09 | Designed |
| REQ-10 | Mic state always shown | Must | C1 Mobile Navigation; Notifications | D2 TripSession.micState; I1a; foreground notification (§2.3.2) | TC-10.1, TC-10.2, TC-10.3 | Designed |
| REQ-11 | Mute ≤ 1 s by tap or voice | Must | C1 Mobile Navigation | D2 mute(); I1a; D0 D02; Figure 1 Muted | TC-11.1, TC-11.2, TC-11.3 | Designed |
| REQ-12 | Force-stop ≤ 2 s, 0 s post-mute audio | Must | C1 Mobile Navigation | D2 MuteError; AudioBuffer; EC-04 | TC-12.1, TC-12.2, TC-12.3 | Designed |
| REQ-13 | Unmute by tap only | Should | C1 Mobile Navigation | D2 unmute(); Figure 1 Muted → Listening | TC-13 | Designed |
| REQ-14 | Per-trip usage counts and report | Should | C4 Usage Monitor | D2 §2.2 UsageEvent, TripUsage, recordUsage; I7, I8, I9 | TC-14 | Designed |
| REQ-15 | Turn-by-turn spoken guidance | Must | C1 Mobile Navigation | D0 C1; I1b, I1c; I5 RouteStep | TC-15.1, TC-15.2, TC-15.3 | Designed |
| NFR-01 | 0 raw audio files; no-retention provider | Must | C1 Mobile Navigation; C2 Speech Understanding; Logging | D2 AudioBuffer; logging redaction; D0 D03; I3 provider gate | TC-16.1, TC-16.2, TC-16.3 | Designed |
| NFR-02 | Keep route on any failure | Must | C1 Mobile Navigation | D2 Figure 1 Recovery; EC-01 to EC-34; D0 D08 | TC-17.1, TC-17.2, TC-17.3 | Designed |
| NFR-03 | No keys in app; Keystore; 1 h tokens | Must | Authentication | D2 §2.3.1 Installation, /api/v1/auth/register, /api/v1/auth/refresh | TC-18.1, TC-18.2, TC-18.3 | Designed |
| NFR-04 | Alert at 80%, deny at 100%, no overrun | Must | C4 Usage Monitor; Notifications | D2 §2.2 MonthlyBudget, checkQuota; R-07; EC-13, EC-14 | TC-19.1, TC-19.2, TC-19.3 | Designed |
| NFR-05 | JSON logs with no private data | Should | Logging | D2 §2.3.4 logger, requestId, redaction filter; EC-29 | TC-20 | Designed |
| NFR-06 | All tunables in validated config | Should | Configuration | D2 §2.3.3 config schema; GET /api/v1/config/client; EC-25 to EC-28 | TC-21 | Designed |
| NFR-07 | ≤ 15-word replies; no taps while moving | Must | C1 Mobile Navigation; C3 Route Planning | D0 D09; confirmation.maxWords; I1c; notifyDriver | TC-22.1, TC-22.2, TC-22.3 | Designed |
| NFR-08 | 90-day / 12-month retention | Should | C4 Usage Monitor | D2 §2.2 retention job; retention.* config | TC-23 | Designed |
| NFR-09 | Mic and network work in background | Should | C1 Mobile Navigation; Notifications | D2 §2.3.2 foreground notification; I1a | TC-24 | Designed |
| NFR-10 | p95 latency for I2 and I4 under load | Should | C2 Speech Understanding; C3 Route Planning | D1 §3.1 and §3.2 complexity and timeouts; timeout.interpretSec, planSec | TC-25 | Planned |
| NFR-11 | ≥ 8 of 10 phrases correct, with accents | Should | C2 Speech Understanding | D1 §3.1 allow-list validation; task T10; milestone M-18 | TC-26 | Planned |
| CON-01 | Team-funded, existing phone | Constraint | C4 Usage Monitor | D0 §6 project constraints; D01; C4 caps | TC-27 | Designed |
| CON-02 | No raw audio; indicator and mute | Constraint | C1 Mobile Navigation; C2 Speech Understanding | D0 D02, D03; D2 AudioBuffer, mute() | TC-28 | Designed |
| CON-03 | Voice-only use while moving | Constraint | C1 Mobile Navigation | D0 D07; D2 I1c | TC-29 | Designed |
| CON-04 | Google Maps caching and base-map terms | Constraint | C3 Route Planning | D0 D05; D1 §6.5 | TC-30 | Designed |
| CON-05 | One short sentence per reply | Constraint | C1 Mobile Navigation; C3 Route Planning | D0 D09; D2 EC-05 | TC-31 | Designed |
| CON-06 | Rank by preference and detour only | Constraint | C3 Route Planning | D0 D10; D1 §3.2 filter-then-rank | TC-32 | Designed |

---

## 7. Advisor Review Record

Fill this in after the review meeting with Dr. Aurisano, then add a new row to both change logs listing each edit the review produced. If no review meeting happened, delete this section.

| Item | Record |
| --- | --- |
| Date drafts sent to advisor | |
| Date of review meeting | |
| Attendees | |
| Documents reviewed | Requirements Document v1.0; Technical Specification v1.0 (including the traceability matrix) |
| What was discussed | |
| Changes it produced | |
