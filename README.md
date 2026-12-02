# Veer: Final Design Report

**Course:** CS 5001 Computer Science Senior Design I, Fall 2026\
**Advisor:** Dr. Jillian Aurisano\
**Team:** Grady Algire, Brady Cooper, Briar Elliot, Dominic Rowland, Aiden Ward\
**Report tag:** `cs5001-final`

Veer is a voice-first Android navigation app. The driver talks, and Veer changes the route. This README is the team's final design report for the fall semester. Every supporting document is one click away.

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names and Project Abstract

| Name | Email | Main work (from the [project plan](Planning/Veer_Plan.pdf)) |
| --- | --- | --- |
| Grady Algire | algiregd@mail.uc.edu | C1 Mobile Navigation app and trip state machine, backend on Render, Configuration, test lead |
| Brady Cooper | coopeb4@mail.uc.edu | C3 Route Planning: routes, stop insertion, avoid highways and tolls |
| Briar Elliot | elliotbp@mail.uc.edu | C2 Speech Understanding: transcription, constraints, "okay" / "no" replies |
| Dominic Rowland | rowlandm@mail.uc.edu | Weather and rain avoidance, mic and mute, Notifications |
| Aiden Ward | ward3aj@mail.uc.edu | C4 Usage Monitor, Authentication, Logging |
| **Advisor:** Dr. Jillian Aurisano | aurisajm@ucmail.uc.edu | |

### Project Abstract

Veer is a voice-first Android navigation app. The driver speaks requests like "I'm hungry for McDonald's" or "avoid the rain," and Veer turns them into routing rules, proposes a new route, and switches only after the driver says "okay." Raw audio is never stored, and a passenger can mute the mic with one tap. Drivers change their route safely without touching the phone.

---

## 2. Project Description

Full document: [Project_Description.md](Project_Description.md)

**The problem.** Most navigation apps plan for one goal, usually time. Anything else, like adding a stop or avoiding a highway, means touching the screen. That is unsafe, and in Ohio it is illegal while driving (ORC 4511.204).

**What Veer does.** Veer turns plain speech into routing rules and applies them to a live route:

1. **Listen.** The phone captures speech during the trip, with a visible listening indicator.
2. **Interpret.** Speech is transcribed and turned into a typed constraint, such as `add_waypoint: McDonald's` or `avoid_precipitation`.
3. **Propose.** Veer plans a new route and reads back one short sentence.
4. **Confirm.** The route changes only after the driver says "okay." Silence keeps the current route.
5. **Discard.** Raw audio is never stored. Constraints last only for the trip.

**Users.** The primary user is a driver with a phone mounted in their own car. Passengers are not users and have not agreed to anything, so a listening indicator and one-tap mute are required.

**First-release scope.** Voice capture with indicator and mute; speech-to-constraint; stops by business or category; avoid highways, tolls, and rain; turn-by-turn spoken guidance; per-trip usage tracking for the team; an app on the driver's existing Android phone.

**Not in this release.** Driver accounts, a web planner, iOS, offline maps, sponsored ranking, custom car hardware, and storing audio. The full list is the Won't list in [Requirements §7](Requirements/Requirements_Document.md#7-moscow-summary).

---

## 3. User Stories and Design Diagrams

### 3.1 User Stories

Full stories, use cases UC-01 and UC-02, and acceptance criteria: [User_Stories.md](User_Stories.md)

| ID | Who | Story |
| --- | --- | --- |
| US-01 | Driver | Add a food stop by saying what I'm hungry for, without leaving my route by more than a few minutes. |
| US-02 | Driver | Tell Veer to avoid rain, so I spend less time driving in bad weather. |
| US-03 | Dev team | See how many AI and Maps calls each trip uses, so we stay within budget. |
| US-04 | Passenger | Know when the app is listening and be able to stop it. |
| US-05 | Driver with an accent | Have Veer confirm what it heard before changing my route. |
| US-06 | Driver | Tell Veer to avoid highways or tolls without touching the screen. |

### 3.2 Design Diagrams

![D0 block diagram](Design_Diagrams/D0_Block_Diagram.png)

| Level | Document | What it shows |
| --- | --- | --- |
| D0 | [D0 High-Level Design](Design_Diagrams/D0_High_Level_Design.pdf) | Components, externals, interfaces I1 to I9, decisions D01 to D10 |
| D0 | [Block diagram](Design_Diagrams/D0_Block_Diagram.png), [Data flow](Design_Diagrams/D0_Data_Flow.png), [Usage flow](Design_Diagrams/D0_Usage_Flow.png) | The three D0 figures |
| D1 | [D1 Detailed Design](Design_Diagrams/D1_Detailed_Design_Source.pdf) | C2 and C3: data model, allow-list check, filter-then-rank, I2 and I4 contracts, stack |
| D2 | [D2 Detailed Design](Design_Diagrams/D2_Detailed_Design.pdf) | C1 trip state machine (Figure 1), C4, glue components, edge cases EC-01 to EC-34 |
| Review | [D2 Peer Review Notes](Design_Diagrams/Peer_Review_Notes.md) | Peer review items and fixes |

Editable `.drawio` and `.docx` sources are in [Design_Diagrams/](Design_Diagrams/). Where D0 to D2 differ, the [Technical Specification](Requirements/Technical_Specification.md) is the current version.

### 3.3 Conventions

- **C** labels a component the team builds. **E** labels an external dependency. **I** labels an interface.
- Solid blue boxes are team components. Dashed gray boxes are external dependencies or actors.
- An arrow shows who starts the call. The reply comes back on the same interface.
- Data models: rectangles are records, PK is a primary key, FK is a foreign key, and 1 / * show cardinality.
- State machines (D2): rounded blue boxes are states, red boxes are error states. Dark arrows are the happy path, gray arrows are alternate paths, and red dashed arrows are error paths.
- Types: string = UTF-8, instant = ISO 8601 UTC, `?` = optional. Durations are in seconds and distances in meters.
- ID prefixes: US (story), UC (use case), AC (acceptance criterion), REQ / NFR / CON (requirements), D (decision), EC (edge case), R (rationale), G / Q (open question), T (task), M (milestone), RK (risk), TC (test case).

### 3.4 Components and Their Purpose

| Component | Purpose |
| --- | --- |
| **C1 Mobile Navigation** | The Android app. Shows the map, gives spoken turn-by-turn guidance, runs the trip state machine, and controls the mic and mute. It is the only part that can change the active route. |
| **C2 Speech Understanding** | Turns one utterance into a checked, allow-listed constraint, and reads "okay" and "no" replies. |
| **C3 Route Planning** | Turns constraints into a route proposal by filtering, then ranking candidates by stated preference and detour cost. Uses weather for rain avoidance. |
| **C4 Usage Monitor** | Counts every AI, Maps, and weather call per trip, warns at 80% of a monthly cap, and blocks paid calls at 100%. |
| Authentication | Anonymous install tokens. Provider keys stay on the server. |
| Notifications | Trip notification with mic state, driver notices, and budget alerts. |
| Configuration | All timeouts, thresholds, caps, and retention periods, checked at startup. |
| Logging | JSON logs with a requestId and no private data. |
| E1 to E4 | E1 Android, E2 OpenAI (speech), E3 Google Maps Platform, E4 Open-Meteo (weather). |

C2, C3, C4, and the glue components run as one Node.js/TypeScript service on Render with PostgreSQL. They are modules, not microservices.

### 3.5 Key Design Decisions

Full reasons and alternatives: D0 §7 and the [Technical Specification](Requirements/Technical_Specification.md).

| ID | Decision | Why |
| --- | --- | --- |
| D01 | Mobile app plus one layered backend | Fits a mounted phone and keeps deployment small |
| D02 | Mic control and mute stay on the phone | Mute must work in 1 second, even with no network |
| D03 | No audio files, ever | Privacy for the driver and passengers |
| D04 | Speech becomes typed constraints | Routing gets checked input, not free text |
| D05 | Google Maps for routes and places; weather is separate | Maps does not avoid rain on its own |
| D06 | Track provider calls by trip ID | Lets the team stay within budget (US-03) |
| D07 | Driver must say "okay" before a route changes | A misheard request can't send the driver the wrong way |
| D08 | Keep the current route when anything fails | A failure never leaves the driver without guidance |
| D09 | Spoken replies are one short sentence | Less distraction while driving |
| D10 | Rank stops only by preference and detour | No paid steering of driver choices |

### 3.6 Requirements, Specification, and Test Plan

| Document | Version | What it holds |
| --- | --- | --- |
| [Requirements Document](Requirements/Requirements_Document.md) | 1.1 | REQ-01 to REQ-15, NFR-01 to NFR-11, CON-01 to CON-06, MoSCoW, open questions |
| [Technical Specification](Requirements/Technical_Specification.md) | 1.1 | Architecture, interfaces, endpoints, database schema, stack, traceability matrix |
| [Test Plan](Requirements/Test_Plan.md) | 1.1 | Test cases TC-01 to TC-32, environment, pass/fail criteria, schedule |

### 3.7 Traceability Matrix

Every requirement maps to a component and at least one test case. Every test case names the requirement it checks. Counts: 32 IDs (15 REQ, 11 NFR, 6 CON), 56 test cases, 0 orphans either way. Component names match D2 and the Technical Specification. Cases numbered TC-##.1 to TC-##.3 belong to the same row.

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

Status: **Designed** means the design is done and the test is written. **Planned** means the design depends on a measurement or task still to come. No code is built yet, so every test is "Not Run."

---

## 4. Project Tasks and Timeline

Full plan: [Veer_Plan.pdf](Planning/Veer_Plan.pdf) (task list, milestones, timeline, effort matrix, WBS, risk register). Data: [Veer_Plan_Data.csv](Planning/Veer_Plan_Data.csv). WBS figure: [Figure2_WBS.png](Planning/Figure2_WBS.png).

### 4.1 Summary

- 25 tasks (T1 to T25) and 25 milestones (M-01 to M-25). Fall is design and research. Spring is build and test.
- Critical path: T1 → T2 → T19 → T20 → T5. A slip on any of these moves M-23 (feature freeze).
- Each task has a 20% buffer, and protected blocks (B-01 to B-05) sit before major milestones.
- Planned effort: 476 hours total, 89 to 105 hours per member (Table 2 in the plan).

| Milestone | Date | What it shows |
| --- | --- | --- |
| M-05 to M-07 | Oct 2 to Oct 14, 2026 | D0, D1, D2 design and peer review |
| M-09, M-10 | Nov 4, Nov 11 | Requirements, specification, test plan |
| M-14 | Dec 2 | Team oral presentation |
| M-16 | Dec 9 | This report, design notebooks, assessments |
| M-18 | Feb 12, 2027 | Speech becomes a valid constraint (8 of 10 phrases) |
| M-19 | Feb 15 | Route proposal with a food stop on a phone |
| M-20 | Mar 3 | Alpha: full voice loop in a parked car |
| M-23 | Apr 2 | Feature freeze after supervised test drives |
| M-25 | Apr 15 | Senior Design Expo demo |

### 4.2 Fall Status

**TODO (team):** fill in the Status column before tagging.

| ID | Task or milestone | Owner | Planned finish | Status |
| --- | --- | --- | --- | --- |
| T4 | Backend on Render: Express, PostgreSQL, CI | Grady Algire | Nov 12 | TODO |
| T6 | Written proof of OpenAI no-retention; audio format (G-03, G-08) | Briar Elliot | Nov 11 | TODO |
| T11 | Google Maps terms for in-app guidance; API keys (G-04) | Brady Cooper | Nov 11 | TODO |
| T18 | On-device "Veer, stop listening" and foreground service (G-01, G-06) | Dominic Rowland | Nov 11 | TODO |
| T16 | Weather data and rain settings (G-02) | Dominic Rowland | Nov 23 | TODO |
| T3 | Configuration component | Grady Algire | Nov 30 | TODO |
| T21 | C4 database tables and retention job | Aiden Ward | Dec 1 | TODO |
| M-12 | Research gaps closed (G-01 to G-04, G-06, G-08) | Team | Nov 24 | TODO |
| M-15 | Backend live on Render with C4 tables | Team | Dec 2 | TODO |

### 4.3 Readiness for Spring

**TODO (team):** name the least certain part of the design and your plan to resolve it. This is assessed written analysis, so the team writes it. Open items from the documents, as a starting point:

| ID | Open question | Owner | Fallback in the docs |
| --- | --- | --- | --- |
| G-01 | Can Android hear "Veer, stop listening" on the phone within 1 second? | Dominic Rowland | Tap-only mute |
| G-02 | Rain threshold, weather freshness, maximum weather detour | Dominic Rowland | None yet |
| G-03 | Written proof of the OpenAI no-retention setting | Briar Elliot | On-device transcription (RK-01) |
| G-04 | Do Google Maps terms allow turn-by-turn guidance in our app? | Brady Cooper | Hand off to the Google Maps app (RK-02) |
| G-06 | Does a foreground service keep the mic and network alive? | Dominic Rowland | None yet |
| G-07 | Monthly spending cap amounts | Aiden Ward | $10 test caps |
| G-08 | Audio encoding and wire format for I2 and I3 | Briar Elliot | None yet |
| Q-03 | Do the NFR-10 latency targets hold against real measurements? | Briar Elliot, Brady Cooper | Checked at M-18 |
| Q-05 | What happens when C4's 500-event queue fills? | Aiden Ward | Tested up to 500 only |

Advisor items from the [Nov 18 deck review](Presentation/Advisor_Feedback.md): build the prototype right after winter break, have the front end ready for the March poster, and keep the Expo demo small.

**Least certain design element:** TODO

**Plan to resolve it (steps, owner, date):** TODO

---

## 5. ABET Concerns Essay

Full documents: [Constraints_Essay.md](Constraints_Essay.md) and [Ethics_Statement.md](Ethics_Statement.md)

| Concern | What it means for Veer | Design result |
| --- | --- | --- |
| Economic | The team pays for everything, so Veer uses free tiers and runs on the driver's own phone. | One small Render service; C4 caps spending and alerts at 80% (CON-01, NFR-04) |
| Security and privacy | The mic is the riskiest part. Passengers never agreed to be heard. | No audio files; listening indicator and one-tap mute; provider keys only on the server (CON-02, NFR-01, NFR-03) |
| Legal | Ohio ORC 4511.204 bans handling a phone while driving but allows voice use. Google Maps terms limit caching and base maps. | Voice-only while moving, spoken "okay" approval, Google base map, 30-day cache limit (CON-03, CON-04) |
| Ethical | Every reply competes with the road. Choosing a stop means choosing a business. | One-sentence replies; stops ranked only by preference and detour (CON-05, CON-06) |

The [Ethics Statement](Ethics_Statement.md) adds a privacy table for every data item, a security self-audit (no secrets in git history), a license review (MIT; no copyleft code in the stack), an [attribution list](Ethics_Statement.md#4-attribution-list), and an [AI-use disclosure](Ethics_Statement.md#5-ai-use-disclosure) that covers this report.

---

## 6. PPT Slideshow

| File | What it is |
| --- | --- |
| **TODO:** [Veer_Final_Deck.pdf](Presentation/Veer_Final_Deck.pdf) ([pptx](Presentation/Veer_Final_Deck.pptx)) | Final deck from the Dec 2 presentation |
| [Veer_Draft_Deck.pdf](Presentation/Veer_Draft_Deck.pdf) ([pptx](Presentation/Veer_Draft_Deck.pptx)) | Draft deck reviewed by the advisor on Nov 18 |
| [Run_Sheet.md](Presentation/Run_Sheet.md) | Slide order, speakers, timing, likely questions, rehearsal log |
| [Advisor_Feedback.md](Presentation/Advisor_Feedback.md) | Advisor feedback on the draft and what changed |
| [DomPresentation.mp4](Presentation/DomPresentation.mp4) | Presentation recording. **TODO:** say what this is |

---

## 7. Self-Assessment Essays

Each member's self-assessment essay. **TODO:** each member adds their file (or fix these links to match your file names).

- [Grady Algire](Self_Assessment_Essays/Algire_Grady.md)
- [Brady Cooper](Self_Assessment_Essays/Cooper_Brady.md)
- [Briar Elliot](Self_Assessment_Essays/Elliot_Briar.md)
- [Dominic Rowland](Self_Assessment_Essays/Rowland_Dominic.md)
- [Aiden Ward](Self_Assessment_Essays/Ward_Aiden.md)

---

## 8. Professional Biographies

- [Grady Algire](Professional%20Biographies/Algire_Grady.md)
- [Brady Cooper](Professional%20Biographies/Cooper_Brady.md) **TODO:** file missing
- [Briar Elliot](Professional%20Biographies/Elliot_Briar.md)
- [Dominic Rowland](Professional%20Biographies/Rowland_Dominic.md) **TODO:** file missing
- [Aiden Ward](Professional%20Biographies/Ward_Aiden.md)

---

## 9. Budget

**TODO (team):** confirm every amount below before tagging.

| Item | Amount | Notes |
| --- | --- | --- |
| Expenses to date | TODO ($0.00 if none) | Fall work was design and research. List any Render, Google Cloud, OpenAI, or hardware charges here. |
| Donated items | TODO (None if none) | List each item, its value, and its source. If UC provides AI API tokens through Bearcat ID (advisor note, Nov 18), list them here with their value. |

**Plan for spring.** The project is team-funded (CON-01). It uses free tiers and Google Maps credits, runs on the driver's existing phone, and C4 blocks paid calls at each monthly cap. Cap amounts are still open (G-07); tests use $10 caps.

---

## 10. Appendix

### 10.1 References

- Ohio Revised Code 4511.204, Driving while texting: https://codes.ohio.gov/ohio-revised-code/section-4511.204
- Google Maps Platform Terms of Service: https://cloud.google.com/maps-platform/terms
- OpenAI, Data controls in the OpenAI platform: https://developers.openai.com/api/docs/guides/your-data
- Open-Meteo terms and license (CC BY 4.0): https://open-meteo.com/en/terms
- Library and data licenses: [Ethics Statement §4](Ethics_Statement.md#4-attribution-list)

### 10.2 Repository Links

- Repository: https://github.com/gradyalgire/Veer
- This report's tag: https://github.com/gradyalgire/Veer/tree/cs5001-final
- Folders: [Design_Diagrams/](Design_Diagrams/), [Requirements/](Requirements/), [Planning/](Planning/), [Presentation/](Presentation/), [Professional Biographies/](Professional%20Biographies/), [notebooks/](notebooks/)

### 10.3 Meeting Notes

- [Advisor deck review, Nov 18, 2026](Presentation/Advisor_Feedback.md)
- [D2 peer design review](Design_Diagrams/Peer_Review_Notes.md)
- **TODO (team):** add team meeting notes (date, attendees, decisions, action items), for example in a `Meeting_Notes/` folder, and link them here.

### 10.4 Evidence of Effort (45 hours per member)

Each member's design notebook logs weekly hours for Weeks 1 to 14. Hours should match commits and meeting notes. Commit counts are from `git log` on Dec 2, 2026; they undercount anyone whose files were uploaded by a teammate.

| Member | Design notebook | Fall hours (from notebook) | Commits | Other evidence |
| --- | --- | --- | --- | --- |
| Grady Algire | [algire_notebook.md](notebooks/algire_notebook.md) | TODO | 28 | Test lead (Test Plan); documentation lead (Ethics Statement) |
| Brady Cooper | [cooper_notebook.md](notebooks/cooper_notebook.md) | TODO | 2 | TODO |
| Briar Elliot | [elliot_notebook.md](notebooks/elliot_notebook.md) | TODO | 0 | TODO |
| Dominic Rowland | [rowland_notebook.md](notebooks/rowland_notebook.md) | TODO | 2 | Attended Nov 18 advisor review |
| Aiden Ward | [ward_notebook.md](notebooks/ward_notebook.md) | TODO | 2 | Author of Requirements v1.0 and Technical Specification v1.0 |

### 10.5 AI Use

AI use for every assignment, including this report, is disclosed in [Ethics Statement §5](Ethics_Statement.md#5-ai-use-disclosure).
