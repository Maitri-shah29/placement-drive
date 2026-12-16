# Experiment 1: Analysis and Identification of a Suitable Process Model

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof. Anil Kumar K, SCOPE, VIT Vellore  
**Name / Reg. No.:** Maitri Shah / 24BCE0323  
**Date:** 16-12-2026

## 1. Aim

To study the characteristics of my project and select the most suitable software process model, with justification, using a weighted decision matrix.

## 2. Tools used

| Tool | Version | Purpose |
|---|---|---|
| LibreOffice Calc | 24.2 | Weighted decision matrix |
| Git | 2.43 | Version control |
| GitHub, GitHub Projects | Web | Repository and Scrum board |
| VS Code | Latest | Writing this report |

## 3. Brief theory

A process model is the set of activities a team follows to build software, along with their order and outputs.

- **Plan-driven models** (Waterfall, V-Model) do each phase once, in sequence. They suit fixed requirements, but changes are costly.
- **Evolutionary models:**
  - Incremental delivers features in planned parts.
  - Prototyping builds a quick version to clarify requirements.
  - Spiral repeats cycles driven by risk analysis.
  - The Unified Process (RUP) is iterative and use-case driven, with UML at its centre.
- **Agile models** (Scrum, XP, Kanban) handle change well. Scrum delivers working software in fixed-length sprints. It has 3 roles (product owner, Scrum master, developers), 5 events (sprint, sprint planning, daily scrum, sprint review, retrospective) and 3 artefacts (product backlog, sprint backlog, increment).

No model is best for every project. A weighted decision matrix makes the choice objective: weighted score = Σ(weight × score) ÷ 100.

## 4. Project title and roles

**Project 8: Placement Drive Management System**

This experiment was done individually, so I hold all four roles.

| Role | Name | Reg. No. |
|---|---|---|
| Product owner, Architect, Quality lead, Scrum master | Maitri Shah | 24BCE0323 |

## 5. Project description

The Placement Drive Management System is a web application for the college placement cell. At present, drives are managed through spreadsheets, emails and notice boards.
- Students keep an academic profile and apply only to drives they are eligible for.
- Company HR adds drives with eligibility criteria (minimum CGPA, allowed branches, backlog limit) and uploads results after each interview round.
- The placement officer approves drives and publishes final offers.
- CGPA and backlog data are read from the College ERP, so students cannot enter wrong marks.
- Students get email/SMS alerts for new drives, shortlists and results.

### Actors and their roles

| Actor | What they do |
|---|---|
| Student | Maintains profile, views eligible drives, applies, tracks status, accepts or declines offers |
| Company HR | Adds drives and eligibility criteria, defines rounds, uploads shortlists and results |
| Placement Officer | Approves or rejects drives, monitors applications, applies offer policy, views reports |
| College ERP (external system) | Provides verified CGPA, branch and backlog data |
| Email/SMS Service (external system) | Sends alerts about drives, shortlists and results |

**System flow:** HR adds drive → officer approves → eligibility check → student applies → interview rounds → results → offer.

**In scope:** profiles, drive approval, eligibility check, applications, interview rounds, offers and offer policy, notifications, reports.  
**Out of scope:** resume builder, online test engine, alumni module, stipend/payroll.

## 6. Project characteristics

| Factor | Rating (1–5) | Reason |
|---|:---:|---|
| Requirement clarity | 3 | The basic flow is clear, but eligibility rules and round formats differ for each company |
| Expected requirement change | 4 | New companies and policies come every placement season |
| Technical risk | 3 | Eligibility logic must be correct, ERP integration is needed, traffic spikes near deadlines |
| Need for early delivery | 4 | Most useful if ready before placement season |
| Availability of users for feedback | 5 | Students and the placement office are on campus |
| Formal documentation or compliance | 3 | Stores student data and needs a record of shortlisting decisions, but not regulated |

## 7. Models considered

- **Waterfall:** phases run once, in sequence. It needs fixed requirements.
- **Incremental:** features are delivered in planned parts. It suits known core requirements.
- **Prototyping:** a quick version is tried by users and then refined or discarded. It suits unclear UI.
- **Spiral:** repeated cycles driven by risk analysis. Strong on risk, but heavy for one person.
- **Unified Process (RUP):** iterative and use-case driven, with UML models. Strong on documentation, but heavy for one person.
- **Scrum:** short sprints deliver working increments from a backlog. It suits changing requirements.

**Not shortlisted:**
- V-Model, which is meant for safety-critical systems.
- XP, because pair programming needs two people.
- Kanban, which is meant for support and maintenance work.

## 8. Weighted decision matrix

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | RUP | Scrum |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Handles changing requirements | 25 | 1 | 3 | 4 | 4 | 4 | 5 |
| Early working release | 15 | 1 | 4 | 2 | 2 | 3 | 5 |
| Frequent user feedback | 15 | 1 | 3 | 5 | 3 | 3 | 5 |
| Risk control | 15 | 2 | 3 | 3 | 5 | 4 | 4 |
| Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 5 | 2 |
| Fits one person in one semester | 15 | 4 | 4 | 4 | 2 | 2 | 3 |
| **Weighted score (out of 5)** | **100** | **2.20** | **3.30** | **3.40** | **3.40** | **3.55** | **4.10** |

Calculation: weighted score = Σ(weight × score) ÷ 100.  
Scrum = (25×5 + 15×5 + 15×5 + 15×4 + 15×2 + 15×3) ÷ 100 = 410 ÷ 100 = **4.10**

**Ranking:**
1. Scrum (4.10)
2. RUP (3.55)
3. Prototyping and Spiral (3.40, tied)
5. Incremental (3.30)
6. Waterfall (2.20)

## 9. Selected model and justification

I select **Scrum**, with a one-week prototyping sprint at the start (Sprint 0) and RUP-style UML documentation kept up to date in every sprint.

1. **Requirements will change.** Each company has different criteria and round formats. In Scrum, a new rule becomes a new backlog item instead of a change to a frozen design.
2. **Users are easy to reach.** Students and the placement office can see working parts after every sprint.
3. **Early delivery matters.** The basic features (profile, drives, eligibility check, apply) come first. Rounds, offers and reports come later.
4. **Its weak point is covered.** Scrum scored lowest on documentation (2), so updating the UML diagrams is part of my definition of done. RUP scored second (3.55), so I borrow its use-case-driven UML practice.

## 10. Tailoring

**Iteration length:** 1 week. Sprint 0 is for prototyping, then there is one sprint per experiment.

| Sprint | Experiment | Output |
|---|---|---|
| 0 | Exp 1 | Process model report, backlog, rough UI sketches (throwaway) |
| 1 | Exp 2 | WBS and Gantt chart |
| 2 | Exp 3 | ER diagram and schema |
| 3 | Exp 4 | DFDs and data dictionary |
| 4 | Exp 5 | State and activity diagrams |
| 5 | Exp 6 | Use case and class diagrams |
| 6 | Exp 7 | Sequence and communication diagrams |
| 7 | Exp 8 | Component and deployment diagrams |
| 8 | Exp 9 | Test cases (JUnit, Selenium, JMeter) |
| 9 | Exp 10 | UI design |

**Meetings (adapted for one person):**
- Sprint planning at the start of each week.
- A short daily note on the board.
- Sprint review with the faculty in the lab.
- A retrospective note at the end of each sprint.

**Definition of done:** committed to GitHub, consistent with earlier experiments, UML diagrams updated, and the card moved to Done.

**Board:** GitHub Projects, with the columns Backlog → Sprint → In progress → Review → Done.

**Tools for later experiments:** ProjectLibre, MySQL Workbench, draw.io, Modelio, JUnit, Selenium, JMeter.

## 11. Initial product backlog

| ID | User story | Priority |
|---|---|:---:|
| US-01 | As a student, I want my profile to use ERP data so that my eligibility is correct. | High |
| US-02 | As HR, I want to add a drive with eligibility criteria so that only suitable students apply. | High |
| US-03 | As the placement officer, I want to approve or reject drives so that only genuine drives are shown. | High |
| US-04 | As a student, I want to see only the drives I am eligible for so that I don't waste time. | High |
| US-05 | As a student, I want to apply to a drive before the deadline so that I am considered. | High |
| US-06 | As HR, I want to set the interview rounds for a drive so that selection is tracked. | High |
| US-07 | As HR, I want to upload the shortlist after each round so that only selected students move ahead. | High |
| US-08 | As a student, I want an email/SMS when results are out so that I don't miss a round. | Medium |
| US-09 | As a student, I want to track my application status so that I know my current stage. | Medium |
| US-10 | As the placement officer, I want the offer policy applied automatically so that rules are fair. | Medium |
| US-11 | As a student, I want to accept or decline an offer so that the placement cell knows my decision. | Medium |
| US-12 | As the placement officer, I want placement reports by branch and company so that I can share statistics. | Low |

All 12 stories are added as issues on the GitHub Projects board, in the Backlog column.

## 12. Risks of the chosen model and mitigation

| Risk | Mitigation |
|---|---|
| Scrum has weak documentation | Update UML diagrams in every sprint (part of the definition of done) |
| Scope keeps growing | Stick to the out-of-scope list; new ideas go to the backlog, not the current sprint |
| No one to review my work | Use a consistency checklist, ask a classmate, get faculty feedback in lab |
| Eligibility rules change | Store rules as data (EligibilityCriteria entity), not in code; test boundary values |
| ERP not available during development | Use a mock ERP interface |
| Load spikes near deadlines | Load-test with JMeter in Exp 9 |
| Sprint 0 sketches mistaken for the product | Label them as throwaway prototypes |

## 13. Procedure followed

1. Chose Project 8 and added two external systems (College ERP, Email/SMS Service).
2. Wrote the project description and fixed the scope.
3. Rated the six project factors from 1 to 5.
4. Shortlisted six models.
5. Set weights for six criteria, totalling 100.
6. Scored each model from 1 to 5 per criterion and calculated the weighted scores.
7. Selected Scrum, combined with a prototyping Sprint 0 and RUP-style documentation.
8. Tailored the model: sprint length, meetings, definition of done and outputs for Exp 2–10.
9. Wrote 12 user stories and added them to the GitHub Projects board.
10. Committed this report to GitHub and tagged it `exp1-final`.

**Deviation:** the experiment was done individually, so I hold all four roles and the Scrum meetings are adapted for one person.

## 14. Consistency check

This is the first experiment, so there is nothing earlier to compare with. These names will be used in all later experiments:
- **Actors:** Student, Company HR, Placement Officer, College ERP, Email/SMS Service
- **Entities:** Student, Company, Drive, EligibilityCriteria, Round, Application, RoundResult, Offer

## 15. Result

Six process models were compared for the Placement Drive Management System using a weighted decision matrix. **Scrum scored highest (4.10 out of 5)**, because the requirements will change, users are easy to reach and early delivery is useful. It was tailored with a prototyping Sprint 0 and with UML documentation updated every sprint. An initial backlog of 12 user stories was created on the GitHub Projects board.

## 16. Repository

**Link:** https://github.com/Maitri-shah29/placement-drive  
**Tag:** `exp1-final`

## AI-use declaration

**Tool:** Claude (Anthropic), with faculty permission.  
**Asked:** Understanding the lab manual, choosing a project, drafting the report, decision matrix and viva answers.  
**Accepted:** Project choice, shortlist of models, decision matrix, backlog.  
**Corrected:** Added my details, simplified the wording, reorganised the files, and merged the report and lab record into one file.
