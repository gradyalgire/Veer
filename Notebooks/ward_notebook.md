# Design Notebook: Aiden Ward

**Team:** Grady Algire, Brady Cooper, Briar Elliot, Dominic Rowland, Aiden Ward\
**Advisor:** Dr. Jillian Aurisano\
**Project:** Veer\
**Course:** CS 5001 Senior Design I, Fall 2026

**Note:** All entries below were reconstructed on Dec 2, 2026 from the repo commit history, the team documents, and Canvas. I did not keep weekly entries during the semester.

---

## Week 1 (Aug 31 - Sep 6)

**Canvas:**
- Assignment 1 - Professional Biography

**Repo evidence (my commits):** Completed and turned into Canvas. The repo did not exist yet; my bio was uploaded in Week 3.

- **Worked on:** Wrote my profesional biography.
- **Decisions I made:** NA.
- **Hours:** 1
- **Blocking me:** NA.

---

## Week 2 (Sep 7 - 13)

**Canvas:**
- Assignment 2 - Team Formation and Project Description

**Repo evidence (my commits):** Completed and turned into Canvas. The project description was added to the repo when it was created in Week 3.

- **Worked on:** Team formation and project description.
- **Decisions I made:** Decisions were made as a group.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 3 (Sep 14 - 20)

**Canvas:**
- Assignment 3 - Advisor Selection and Design Constraints Essay

**Repo evidence (my commits):** Sep 18: uploaded my professional biography, `aiden_ward_professional_biography.md` (commit `5214ef6`).

- **Worked on:** Advisor selection and design constraints essay.
- **Decisions I made:** Decisions were made as a group.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 4 (Sep 21 - 27)

**Canvas:**
- Assignment 4 - User Stories and Use Cases

**Repo evidence (my commits):** No commits from me. I worked on the user stories and use cases, and Grady committed `User_Stories.md` on Sep 26. He also renamed my bio to `Ward_Aiden.md`.

- **Worked on:** User stories and use cases.
- **Decisions I made:** Decisions were made as a group.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 5 (Sep 28 - Oct 4)

**Canvas:**
- Assignment 5 - High-Level System Design, D0

**Repo evidence (my commits):** No commits from me. I worked on the D0 design, and Brady committed it in `Design_Diagrams/` on Oct 2.

- **Worked on:** D0 high-level design.
- **Decisions I made:** Descisions were made as a group.
- **Hours:** 5
- **Blocking me:** NA.

---

## Week 6 (Oct 5 - 11)

**Canvas:**
- Assignment 6 - Detailed System Design Part 1, D1

**Repo evidence (my commits):** No commits from me. Dominic wrote D1 for the team and committed it on Oct 8 because he was traveling the next week.

- **Worked on:** Read through D1 and kept up with the C2 and C3 design.
- **Decisions I made:** Decisions were made as a group.
- **Hours:** 2
- **Blocking me:** NA.

---

## Week 7 (Oct 12 - 18)

**Canvas:**
- Assignment 7 - Detailed System Design Part 2, D2, and Peer Review Notes

**Repo evidence (my commits):** No commits from me. I worked on D2 and the peer review, and Grady committed `D2_Detailed_Design.docx/.pdf` and `Peer_Review_Notes.md` on Oct 14.

- **Worked on:** D2 detailed design and peer review. D2 is where C4 Usage Monitor, Authentication, and Logging (my components) were detailed.
- **Decisions I made:** Decisions were made as a group.
- **Hours:** 5
- **Blocking me:** NA.

---

## Week 8-9 (Oct 19 - Nov 1)

**Canvas:**
- Assignment 8 - Task List, Milestones, Timeline, and Effort Matrix
- Assignment 9 - Requirements Document and Technical Specification Document

**Repo evidence (my commits):** Oct 30: uploaded the `Requirements/` folder: `README.md`, `Requirements_Document.md/.pdf`, and `Technical_Specification.md/.pdf` (commit `5584a20`, 5 files, 472 lines). I am the listed author of version 1.0 of both documents. Grady uploaded the project plan on Oct 28.

- **Worked on:** Requirements document and technical specification; my tasks in the project plan.
- **Decisions I made:**
  - Requirements v1.0: gave requirements stable REQ, NFR, and CON IDs; added NFR-10 (performance) and NFR-11 (speech accuracy); rebalanced priorities so Must is half of the set (REQ-02, REQ-04, REQ-05, REQ-14, and NFR-09 moved to Should).
  - Closed G-05: usage data is kept 90 days for events and 12 months for trip totals.
  - Technical Specification v1.0: put every endpoint under `/api/v1/`, fixed the speech stream path as `/api/v1/trips/{tripId}/speech`, and picked GitHub Actions for CI.
  - Plan: owner of T21 to T25 (C4 tables and retention job, checkQuota and recordUsage, Authentication, Logging, usage report and spending caps).
- **Hours:** 11
- **Blocking me:** NA.

---

## Week 10 (Nov 2 - 8)

**Canvas:**
- Assignment 10 - Test and Validation Plan Draft

**Repo evidence (my commits):** No commits from me. I worked on the test plan, and Grady committed `Test_Plan.md/.pdf` on Nov 4.

- **Worked on:** Test and validation plan.
- **Decisions I made:** Owner of the test area for C4 Usage Monitor, auth, logging, and config (REQ-14, NFR-03 to NFR-06, NFR-08), and of test milestones M-15, M-17, and M-22.
- **Hours:** 3
- **Blocking me:** NA.

---

## Week 11 (Nov 9 - 15)

**Canvas:**
- Assignment 11 - Ethics and Responsible-Use Statement

**Repo evidence (my commits):** No commits from me. I worked on the ethics statement, and Grady committed `Ethics_Statement.md` on Nov 11.

- **Worked on:** Ethics and responsible-use statement.
- **Decisions I made:** Wrote my AI-use disclosure entry (summarized official API docs, checked against the docs) and signed the statement on Nov 11.
- **Hours:** 2
- **Blocking me:** NA.

---

## Week 12 (Nov 16 - 22)

**Canvas:**
- Assignment 12 - Presentation Draft and Documented Advisor Feedback
- Assignment 13 - Team Oral Presentation, Recorded Video, and Peer Reviews

**Repo evidence (my commits):** No commits from me. I worked on the presentation, and Grady committed `Run_Sheet.md`, `Advisor_Feedback.md`, and the draft deck on Nov 18.

- **Worked on:** Presentation draft, advisor feedback, and the recorded oral presentation.
- **Decisions I made:** Presented slides 3 and 4 (Project Abstract, User Stories and Design), the longest speaking part at 160 seconds. Owner of Q&A question 9 (will the app run up a big bill?). Took part in the Nov 18 timed rehersal (my section ran 2:26).
- **Hours:** 8
- **Blocking me:** NA.

---

## Week 13 (Nov 23 - 29)

**Canvas:**
- Assignment 15 - Project Advisor Assessments
- Thanksgiving week

**Repo evidence (my commits):** No commits from me. I worked on the advisor assessment, which was submitted on Canvas instead of the repo.

- **Worked on:** Project advisor assessment.
- **Decisions I made:** NA.
- **Hours:** 1
- **Blocking me:** NA.

---

## Week 14 (Nov 30 - Dec 6)

**Canvas:**
- Assignment 14 - Design Report, Design Notebook, and Team and Self Assessment
- Assignment 16 - ABET Teamwork Survey

**Repo evidence (my commits):** Dec 2: added `ward_notebook.md`. Q-04 (fix UC-01 step 6 so silence no longer approves a route), which I owned, was closed in Requirements v1.1.

- **Worked on:** Final design report, this notebok, team and self assessment, ABET teamwork survey.
- **Decisions I made:** Self assessment of myself and assessment of my team members.
- **Hours:** 3
- **Blocking me:** NA.

---

## Total

**Total hours, Weeks 1 to 14:** 50

## Summary

This semester I spent 50 hours on Veer. My main written work was the Requirements Document and the Technical Specification, which I uploaded on Oct 30 and authored as version 1.0. In them I set the requirement IDs and priorities, closed the usage retention question, and fixed the API path and CI choices. I own C4 Usage Monitor, Authentication, and Logging (tasks T21 to T25), the matching test area in the test plan, and open items G-07 (spending caps) and Q-05 (C4 event queue). In the oral presentation I covered the project abstract and the user stories and design, the longest speaking part. I made 3 commits to the repo: my biography, the `Requirements/` folder (6 files), and this notebook. Most of my hours went in to the requirements and specification and the presentation.
