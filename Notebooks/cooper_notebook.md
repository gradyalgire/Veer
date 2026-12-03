# Design Notebook: Brady Cooper

**Team:** Grady Algire, Brady Cooper, Briar Elliot, Dominic Rowland, Aiden Ward\
**Advisor:** Dr. Jillian Aurisano\
**Project:** Veer\
**Course:** CS 5001 Senior Design I, Fall 2026

---

## Week 1 (Aug 31 - Sep 6)

**Canvas:**
- Assignment 1 - Professional Biography

**Repo evidence (my commits):** The repository did not exist yet. This assignment was handled through Canvas.

- **Worked on:** Professional biography and initial preparation for Senior Design.
- **Decisions I made:** NA.
- **Hours:** 1
- **Blocking me:** NA.

---

## Week 2 (Sep 7 - 13)

**Canvas:**
- Assignment 2 - Team Formation and Project Description

**Repo evidence (my commits):** The project description was added to the repository in Week 3.

- **Worked on:** Team formation and developing the initial project idea for Veer.
- **Decisions I made:** Participated in group decisions about developing an AI-powered navigation application that could respond to driver requests and modify routes.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 3 (Sep 14 - 20)

**Canvas:**
- Assignment 3 - Advisor Selection and Design Constraints Essay

**Repo evidence (my commits):** Initial project documentation and repository setup took place this week.

- **Worked on:** Advisor selection, design constraints, and refining the project idea. Considered how navigation, AI, weather information, and stops along a route could work together.
- **Decisions I made:** Participated in group decisions regarding the project scope and the economic, security, and safety constraints of the application.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 4 (Sep 21 - 27)

**Canvas:**
- Assignment 4 - User Stories and Use Cases

**Repo evidence (my commits):** Grady committed `User_Stories.md` on Sep 26.

- **Worked on:** User stories and use cases describing how drivers would interact with Veer, including requesting stops, avoiding bad weather, and modifying an existing route.
- **Decisions I made:** Contributed to defining the expected behavior of the application when a driver requests a route change, with an emphasis on voice interaction and driver safety.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 5 (Sep 28 - Oct 4)

**Canvas:**
- Assignment 5 - High-Level System Design, D0

**Repo evidence (my commits):** Oct 2: committed the D0 high-level design in `Design_Diagrams/`, including the system design diagrams.

- **Worked on:** D0 high-level system design, including component decomposition, block and data-flow diagrams, interface definitions, and design rationale. My assigned component was C3 Route Planning, and I was identified as the liaison for the Google Maps integration (E3).
- **Decisions I made:**
  - Helped define the responsibilities of C3, including route generation, waypoint insertion, and route replanning based on driver preferences.
  - Selected secure WebSockets (WSS) for interface I3 in the D0 design.
  - Clarified the data flows so route approval passes through C2 before a proposed route is activated and usage summaries reach the developer through I9.
  - Incorporated the requirement that a route update should complete within three seconds after the driver finishes saying "okay."
- **Hours:** 8
- **Blocking me:** NA.

---

## Week 6 (Oct 5 - 11)

**Canvas:**
- Assignment 6 - Detailed System Design Part 1, D1

**Repo evidence (my commits):** Dominic uploaded `D1_Detailed_Design.docx/.pdf` on Oct 8.

- **Worked on:** Reviewing the detailed system design and the responsibilities and interfaces of the route planning component as the architecture progressed from D0 to D1.
- **Decisions I made:** Contributed to keeping the routing component consistent with the overall system architecture and the interfaces between route planning and the other components.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 7 (Oct 12 - 18)

**Canvas:**
- Assignment 7 - Detailed System Design Part 2, D2, and Peer Review Notes

**Repo evidence (my commits):** Grady committed `D2_Detailed_Design.docx/.pdf` and `Peer_Review_Notes.md` on Oct 14.

- **Worked on:** D2 detailed system design, including component behavior, interfaces, edge cases, error handling, requirements traceability, and peer review. Reviewed the design of C3 Route Planning and how it interacts with the rest of the application.
- **Decisions I made:** Helped maintain the explicit-approval state machine in the D2 design. Saying "okay" activates the proposed route, saying "no" allows the next-best option to be offered, and silence, unclear speech, or an error leaves the current route unchanged.
- **Hours:** 6
- **Blocking me:** NA.

---

## Week 8-9 (Oct 19 - Nov 1)

**Canvas:**
- Assignment 8 - Task List, Milestones, Timeline, and Effort Matrix
- Assignment 9 - Requirements Document and Technical Specification Document

**Repo evidence (my commits):** Grady uploaded the project plan on Oct 28, and Aiden uploaded the requirements and technical specification on Oct 30.

- **Worked on:** Project planning and reviewing requirements and technical specifications relevant to my backend and route planning responsibilities. Considered the work needed next semester to implement route planning, stop insertion, and bad-weather avoidance.
- **Decisions I made:** Contributed to defining the scope of the routing work and how it would depend on Google Maps, interpreted driver requests, and weather information from the other components.
- **Hours:** 6
- **Blocking me:** NA.

---

## Week 10 (Nov 2 - 8)

**Canvas:**
- Assignment 10 - Test and Validation Plan Draft

**Repo evidence (my commits):** Grady committed `Test_Plan.md/.pdf` on Nov 4.

- **Worked on:** Test and validation planning for the application, with attention to route generation, route modifications, and handling driver preferences.
- **Decisions I made:** Considered how to validate that proposed routes satisfy the user's constraints, that route changes require approval, and that the application handles unavailable routes and external service failures appropriately.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 11 (Nov 9 - 15)

**Canvas:**
- Assignment 11 - Ethics and Responsible-Use Statement

**Repo evidence (my commits):** Grady committed `Ethics_Statement.md` on Nov 11.

- **Worked on:** Ethics and responsible-use considerations for Veer, particularly driver safety, privacy, and the limitations of AI-generated navigation suggestions.
- **Decisions I made:** Supported the design principle that route changes require explicit driver approval and that the application should avoid unnecessary driver interaction while driving.
- **Hours:** 2
- **Blocking me:** NA.

---

## Week 12 (Nov 16 - 22)

**Canvas:**
- Assignment 12 - Presentation Draft and Documented Advisor Feedback
- Assignment 13 - Team Oral Presentation, Recorded Video, and Peer Reviews

**Repo evidence (my commits):** Grady committed `Run_Sheet.md`, `Advisor_Feedback.md`, and the draft deck on Nov 18.

- **Worked on:** Preparing my portion of the team presentation, slides 7 and 8, which covered expected fall accomplishments and the division of work. Prepared speaking notes explaining the team's progress and responsibilities, including my backend and route planning work.
- **Decisions I made:** Focused my presentation on what the team expected to accomplish during the design semester and how responsibilities would be divided for implementation. My responsibilities include route planning, stops, and bad-weather avoidance.
- **Hours:** 7
- **Blocking me:** NA.

---

## Week 13 (Nov 23 - 29)

**Canvas:**
- Assignment 15 - Project Advisor Assessments
- Thanksgiving week

**Repo evidence (my commits):** The advisor assessment was handled outside the repository.

- **Worked on:** Reviewing the advisor assessment requirements and the remaining semester deliverables.
- **Decisions I made:** NA.
- **Hours:** 1
- **Blocking me:** The team was waiting for advisor feedback and assessment

---

## Week 14 (Nov 30 - Dec 6)

**Canvas:**
- Assignment 14 - Design Report, Design Notebook, and Team and Self Assessment
- Assignment 16 - ABET Teamwork Survey

**Repo evidence (my commits):** Dec 2: preparing `cooper_notebook.md` for the repository and final submission. The team is assembling the final design report and assessments.

- **Worked on:** Preparing my individual design notebook and reviewing the remaining final deliverables, including the design report, team and self assessment, and ABET teamwork survey.
- **Decisions I made:** Reflected on my contributions to the system design and my responsibilities for implementing the route planning backend next semester.
- **Hours:** 3
- **Blocking me:** Pending advisor feedback at the team level.

---

## Total

**Total hours, Weeks 1 to 14:** 49

## Summary

This semester my main contributions to Veer were in the system design process, particularly the D0 high-level system design and the continued development of the detailed design. I committed the D0 design materials on Oct 2 and worked on defining the system components, interfaces, and data flows. My primary responsibility is C3 Route Planning, which includes generating and modifying routes, inserting requested stops, and supporting bad-weather avoidance in coordination with the other components. I also serve as the liaison for the Google Maps integration. I helped refine the design to ensure that proposed routes are not activated without explicit driver approval. For the team presentation, I prepared slides 7 and 8, covering expected fall accomplishments and the division of work. Next semester my primary focus will be implementing and testing the routing backend and integrating it with the other parts of Veer.
