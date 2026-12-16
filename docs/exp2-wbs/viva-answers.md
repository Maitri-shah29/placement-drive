# Experiment 2: Viva Answers

**1. State the 100% rule. Why does it matter?**
The children of every WBS node must cover all of the parent's work, and nothing extra. If work is missed it never gets estimated or done, and extra work wastes time.

**2. What makes a good work package?**
It has one owner, a clear deliverable and an acceptance criterion, can be estimated, and takes about 8 to 80 hours. Example: 2.3 Eligible drive listing.

**3. When is a geographic WBS more useful than a product WBS?**
When teams work from different places, for example an offshore team. It shows which site owns which work, which helps with communication and handovers.

**4. What are the three modes of COCOMO?**
- **Organic:** a small, experienced team on a familiar problem (E = 2.4 × KLOC^1.05).
- **Semi-detached:** a medium team with mixed experience (E = 3.0 × KLOC^1.12).
- **Embedded:** tight hardware or rule constraints, such as flight software (E = 3.6 × KLOC^1.20).

The higher the mode, the more effort for the same size.

**5. Why does PERT weight the most likely value by 4?**
PERT assumes a beta distribution, where the most likely value is the peak. Giving it weight 4 (out of 6) keeps the estimate near the realistic value, while O and P still pull it slightly towards the risk.

**6. What is the critical path? What happens if a task on it slips?**
It is the longest chain of dependent tasks, and it has zero slack. If a task on it slips, the whole project finishes late by the same amount. In my plan: 7.1 → 7.2 → 1.1 → 2.1 → 2.2 → 2.3 → 3.1 → 3.3 → 4.1 → 4.2 → 5.2 → 6.1 → 6.2 → 7.3.

**7. What is the difference between effort and duration?**
Effort is the total work, in person-days or person-months. Duration is the calendar time from start to finish. Two people working 5 days is 10 person-days of effort, but 5 days of duration.
