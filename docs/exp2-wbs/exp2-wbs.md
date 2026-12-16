# Experiment 2: Work Breakdown Structure and Estimation

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof. Anil Kumar K, SCOPE, VIT Vellore  
**Name / Reg. No.:** Maitri Shah / 24BCE0323  
**Project:** Placement Drive Management System  
**Date:** 16-12-2026

## 1. Aim

To break the project down into a work breakdown structure (WBS) in four ways (product, process, geographic and role-based), to estimate effort, duration, staff and cost, and to make a schedule in ProjectLibre.

## 2. Tools used

| Tool | Version | Purpose |
|---|---|---|
| draw.io | Web (app.diagrams.net) | WBS diagrams |
| LibreOffice Calc | 24.2 | COCOMO, PERT and critical path sheet |
| ProjectLibre | 1.9.3 | Schedule, Gantt chart, network diagram, resources |
| Git, GitHub | 2.43 | Version control |

## 3. Brief theory

A **WBS** breaks the whole scope of a project into smaller parts until each part is a **work package**. A work package has one owner, can be estimated, and takes about 8 to 80 hours. The **100% rule** says the children of every node together cover all of its work, and nothing extra.

The same work can be grouped in four ways:
- **Product-based:** by system component.
- **Process-based:** by life-cycle phase.
- **Geographic:** by team location.
- **Role-based:** by who is responsible.

**Basic COCOMO** (organic mode) estimates the whole project from its size:
- Effort: E = 2.4 × KLOC^1.05 person-months.
- Duration: D = 2.5 × E^0.38 months.
- Staff = E ÷ D.

**PERT** estimates each task from three guesses, optimistic (O), most likely (M) and pessimistic (P):
- Te = (O + 4M + P) ÷ 6
- σ = (P − O) ÷ 6

The **critical path** is the longest chain of dependent tasks. Any delay on it delays the whole project.

## 4. Deliverables taken from Experiment 1

The 12 user stories from the Exp 1 backlog are grouped into 5 product deliverables. Testing and project management are added as 2 more deliverables, so that the WBS covers 100% of the work.

| Deliverable | User stories |
|---|---|
| 1 User accounts and profiles | US-01 |
| 2 Drive management | US-02, US-03, US-04 |
| 3 Applications and rounds | US-05, US-06, US-07, US-09 |
| 4 Offers | US-10, US-11 |
| 5 Notifications and reports | US-08, US-12 |
| 6 Testing and deployment | All |
| 7 Project management | All |

## 5. WBS views

All four views use the **same 18 work packages**. Each work package keeps its product-view ID (for example 2.3) in every view, so it can be traced across them. The editable file is `wbs.drawio`, with one page per view.

**Figure 1: Product-based WBS (7 deliverables, 18 work packages)**

![Figure 1](wbs-product.png)

**Figure 2: Process-based WBS**

![Figure 2](wbs-process.png)

**Figure 3: Geographic-based WBS** (assumed locations: Vellore, Chennai and the cloud)

![Figure 3](wbs-geographic.png)

**Figure 4: Role-based WBS** (roles from Exp 1; I hold all of them)

![Figure 4](wbs-role.png)

**100% rule check:**
- **Every view has all 18 work packages, each exactly once.**
- In the product view, each deliverable's work packages cover all of that deliverable. For example, 3 Applications and rounds = apply (3.1), round setup (3.2), shortlists and results (3.3) and status tracking (3.4).
- Each work package is between 16 and 51 hours, so all are inside the 8 to 80 hour range.

## 6. WBS dictionary

| ID | Description | Deliverable | Owner | Acceptance criterion |
|---|---|---|---|---|
| 1.2 | Student profile with CGPA, branch and backlogs fetched from the College ERP | Profile page and ERP sync service | Developer | Profile shows the same CGPA and backlogs as the ERP; the student cannot edit them |
| 2.1 | HR creates a drive with role, package and eligibility criteria | Drive form and EligibilityCriteria table | Developer | A drive with min CGPA, branches and backlog limit is saved and shown to the officer |
| 2.3 | List only the drives a student is eligible for | Eligible drives page | Developer | A student with CGPA 6.9 does not see a drive needing 7.0; one with 7.0 does |
| 3.3 | HR uploads the shortlist after each round | Result upload screen | Developer | Only students in the uploaded list move to the next round; the others are marked rejected |
| 4.1 | Apply the college offer policy (for example, one offer per student) | Offer policy rules | Developer | A student who has accepted an offer cannot apply to new drives |
| 6.1 | Write and run test cases for all features | Test plan and test results | Quality lead | All high-priority stories pass; no open critical bugs |
| 7.2 | Requirements and UML models for later experiments | ERD, DFD and UML diagrams | Architect | Diagrams use the same actor and entity names as Exp 1 |

## 7. Size and effort (Basic COCOMO)

Calculation sheet: `estimation.xlsx` (sheet *COCOMO*).

| Module | Estimated LOC |
|---|---:|
| User accounts and profiles | 900 |
| Drive management | 1,300 |
| Applications and rounds | 1,900 |
| Offers | 700 |
| Notifications and reports | 1,000 |
| Common code (config, database access, UI layout) | 700 |
| **Total** | **6,500 (6.5 KLOC)** |

- **Effort:** E = 2.4 × 6.5^1.05 = **17.13 person-months**
- **Duration:** D = 2.5 × 17.13^0.38 = **7.36 months**
- **Staff:** 17.13 ÷ 7.36 = **2.33 people**
- **Cost:** 17.13 × ₹50,000 = **₹8.57 lakh**. I assumed ₹50,000 per person-month, a fresher developer's salary plus overheads.

**Why COCOMO and PERT give different effort:**

| | COCOMO | PERT |
|---|---|---|
| Based on | Size of the whole system (KLOC) | O, M, P guess for each work package |
| Level | Top-down, whole project | Bottom-up, task by task |
| What it includes | Industry overheads: documentation, reviews, meetings, support | Only the work packages in my WBS |
| My result | 17.13 person-months | 59.33 days ≈ 3 person-months |

COCOMO is meant for a full industry project, so it is much higher. PERT is closer to what one student will actually do.

## 8. Task estimates (PERT)

Calculation sheet: `estimation.xlsx` (sheet *PERT*). All values are in working days (1 day = 8 hours).

| ID | Work package | O | M | P | Te | σ |
|---|---|:---:|:---:|:---:|:---:|:---:|
| 1.1 | Login and user roles | 2 | 3 | 5 | 3.17 | 0.50 |
| 1.2 | Student profile with ERP sync | 3 | 4 | 8 | 4.50 | 0.83 |
| 2.1 | Drive creation and eligibility criteria | 2 | 4 | 6 | 4.00 | 0.67 |
| 2.2 | Drive approval workflow | 1 | 2 | 4 | 2.17 | 0.50 |
| 2.3 | Eligible drive listing | 2 | 3 | 6 | 3.33 | 0.67 |
| 3.1 | Apply with deadline | 1 | 2 | 4 | 2.17 | 0.50 |
| 3.2 | Interview round setup | 2 | 3 | 5 | 3.17 | 0.50 |
| 3.3 | Shortlist and result upload | 3 | 4 | 7 | 4.33 | 0.67 |
| 3.4 | Application status tracking | 1 | 2 | 3 | 2.00 | 0.33 |
| 4.1 | Offer policy rules | 2 | 4 | 8 | 4.33 | 1.00 |
| 4.2 | Offer accept or decline | 1 | 2 | 3 | 2.00 | 0.33 |
| 5.1 | Email/SMS alerts | 2 | 3 | 6 | 3.33 | 0.67 |
| 5.2 | Placement reports | 2 | 3 | 5 | 3.17 | 0.50 |
| 6.1 | Test cases and execution | 4 | 6 | 10 | 6.33 | 1.00 |
| 6.2 | Deployment | 1 | 2 | 4 | 2.17 | 0.50 |
| 7.1 | Backlog management | 1 | 2 | 3 | 2.00 | 0.33 |
| 7.2 | Requirements and UML design | 3 | 5 | 8 | 5.17 | 0.83 |
| 7.3 | Final review and project report | 1 | 2 | 3 | 2.00 | 0.33 |
| | **Total** | | | | **59.33** | |

Example: 4.1 Offer policy rules: Te = (2 + 4×4 + 8) ÷ 6 = 26 ÷ 6 = **4.33 days**.

## 9. Schedule in ProjectLibre

- **Start date:** Monday, 21-12-2026. Working days are Monday to Friday, 8 hours a day.
- **Tasks:** the 18 work packages, with Te as the duration (rounded to the nearest hour). Work packages 1.1 to 6.2 are indented under their deliverables, as in the product WBS.
- **7.1, 7.2 and 7.3** are kept as separate top-level tasks, not under a "7 Project management" summary. 7.2 is at the start of the chain and 7.3 at the end, so ProjectLibre treats that summary as a loop and shows a circular dependency error.
- **Links:** finish-to-start, for example 2.1 → 2.2 → 2.3 → 3.1.
- **Milestones** (duration 0), one per sprint review:
  1. Review 1: design approved
  2. Review 2: profiles and drives ready
  3. Review 3: applications and rounds ready
  4. Review 4: offers, alerts and reports ready
  5. Release
  6. Project closed
- **Resource:** Maitri Shah (100%), assigned to all 18 work packages.

### Critical path

**7.1 → 7.2 → 1.1 → 2.1 → 2.2 → 2.3 → 3.1 → 3.3 → 4.1 → 4.2 → 5.2 → 6.1 → 6.2 → 7.3** (red bars in Figure 5)

- **Length:** 46.33 days in the sheet. In ProjectLibre it is **46.25 days**, because each duration is rounded to whole hours. The project finishes on **23-02-2027, 10:00 AM**.
- **Tasks off the critical path, with slack:**
  - 1.2: 1.67 days
  - 3.2: 2.33 days
  - 5.1: 6.17 days
  - 3.4: 7.5 days

**Figure 5: Gantt chart before levelling (red = critical)**

![Figure 5](gantt.png)

**Figure 6: Network diagram (red = critical, blue = has slack)**

![Figure 6](network.png)

### Resource levelling

I am the only resource, so tasks that run in parallel overload me. For example, 1.2 and 2.1 both start after 1.1, and 3.4, 4.1 and 5.1 all start after 3.3. The histogram shows peaks of **200% and 250%**.

**Figure 7: Resource histogram before levelling**

![Figure 7](histogram.png)

The free version of ProjectLibre has no automatic levelling button, so I levelled by hand. I added 5 finish-to-start links so that the parallel tasks run one after another:

| New link | Reason |
|---|---|
| 1.2 → 2.1 | 1.2 and 2.1 both started after 1.1 |
| 3.1 → 3.2 | 3.2 ran at the same time as 2.3 and 3.1 |
| 3.4 → 4.1 | 3.4, 4.1 and 5.1 all started after 3.3 |
| 4.2 → 5.1 | Same as above |
| 5.1 → 5.2 | 5.1 and 5.2 overlapped |

After levelling, the load is never above 100%. All 18 work packages are now in one chain, so the project takes the full **59.25 days** of work and finishes on **12-03-2027, 10:00 AM**. That is 13 working days later than before levelling. I saved the baseline after levelling.

**Figure 8: Resource histogram after levelling**

![Figure 8](histogram-levelled.png)

**Figure 9: Gantt chart after levelling**

![Figure 9](gantt-levelled.png)

**Files:**
- `placement-drive.pod`: ProjectLibre plan, levelled, with the baseline.
- `gantt.pdf`: Gantt chart export.
- `placement-drive-plan.xml`: the plan before levelling.

## 10. Procedure followed

1. Listed the deliverables from the Exp 1 backlog.
2. Built the product-based WBS (3 levels) in draw.io and checked the 100% rule.
3. Re-arranged the same 18 work packages into process, geographic and role-based views.
4. Wrote WBS dictionary entries for 7 work packages.
5. Estimated the size as 6.5 KLOC and applied Basic COCOMO.
6. Gave O, M and P for every work package and calculated Te and σ in Calc.
7. Created the plan in ProjectLibre: start date, tasks, indents, links, milestones and the resource.
8. Noted the critical path, checked the resource histogram, and levelled the overloads by adding links.
9. Saved the baseline, exported the Gantt chart as PDF, and committed everything to `docs/exp2-wbs/`.

**Deviations:**
- I work alone, so there is one resource, and the geographic view uses assumed locations.
- The tasks were first written in a Microsoft Project XML file (`placement-drive-plan.xml`), then opened in ProjectLibre and saved as `.pod`.
- 7.1 to 7.3 are top-level tasks in ProjectLibre (section 9). They are still under deliverable 7 in the WBS.
- I levelled by hand, because ProjectLibre 1.9.3 has no automatic levelling.

## 11. Consistency check with Experiment 1

- Every user story US-01 to US-12 maps to a work package (section 4 and the PERT sheet).
- The actors are the same as in Exp 1: Student, Company HR, Placement Officer, College ERP, Email/SMS Service.
- The roles in the role-based WBS are the four Exp 1 roles, plus Developer.
- The scope is the same; out-of-scope items (resume builder, alumni module and so on) are not in the WBS.
- Exp 1 planned 1-week sprints, one per lab experiment. This schedule is for building the system itself, with a review milestone after each group of features.

## 12. Result

The project was broken down into 7 deliverables and 18 work packages, shown in four WBS views. Basic COCOMO gives **6.5 KLOC, 17.13 person-months, 7.36 months, 2.33 people and about ₹8.57 lakh**. PERT gives a total of **59.33 days** of work. The ProjectLibre schedule has a **critical path of 46.25 days, ending 23-02-2027**. After levelling it becomes **59.25 days, ending 12-03-2027**, because I am the only resource.

## 13. Repository

**Link:** https://github.com/Maitri-shah29/placement-drive  
**Tag:** `exp2-final`

## AI-use declaration

**Tool:** Claude (Anthropic).  
**Asked:** Making the WBS views, estimates, ProjectLibre import file.  
**Accepted:** Work packages, estimates and dependencies.  
**Corrected:** Rewrote report with appropriate description and explanation.
