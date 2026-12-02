---
title: Retention reports in RootWright LMS
description: "Use the RootWright LMS Pro Retention reports to see which recall items learners forget, where they are confidently wrong, and how memory strength changes over time."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Retention reports in RootWright LMS

The **Insights** page of a course shows how well learners remember it. RootWright LMS Pro builds five reports from recall answers and lesson questions, worked out every night. Use them to find the lessons to rewrite or split. Open it from the course builder: on **Basics**, click **Open reports** in the **Insights** card.

::: pro
Retention reports are part of RootWright LMS Pro.
:::

![The Insights page with the Forgetting report selected](/images/learning/retention-01-reports.jpg)

*Course builder → Basics → Insights → Open reports. Four cards sit above the report tabs: **Memory strength**, **Forgotten most**, **Confidently wrong** and **Recall due now**. Each report has a **Download CSV** button.*

## Open the reports

::: steps
1. Open the course in the course builder. It opens on **Basics**.
2. In the **Insights** card, click **Open reports**. The **Insights** page opens in place of the builder.
3. Click a report tab. **Basics** at the top left takes you back.
:::

**Open reports** stays locked, with "Opens once there is enough learner data.", until all three of these are true. Hover the button to see which are done:

- The course is published.
- At least 5 learners have recall items in it.
- The first nightly report has run.

A figure about fewer than 5 learners is never shown. A report lists how many rows it left out, for example "6 not shown: fewer than 5 learners."

## The reports

| Report | What it shows |
|---|---|
| **Forgetting** | How often each recall item was forgotten after it had been learned, in the last 90 days. The lessons behind the worst items are the ones to rewrite or split. |
| **Confidently wrong** | Questions learners said they were certain of and got wrong, on their first answer. An explanation that leaves this behind is teaching the wrong thing. |
| **Checkpoints** | For each lesson with questions in it: who opened it, who answered one, and who was right first time. Where the numbers fall is where attention drops. |
| **Retention** | Memory strength, 0 to 100, averaged over the learners who enrolled in each month. Compare months before and after you changed the course. |
| **Recall load** | What was due and what was recalled each day, and the time it took. A backlog that only grows is more recall than learners can keep up with. |

The **Reports** tab lists **Reported peer feedback**: what a learner reported about a classmate's feedback on their answer. Removing it hides it from them and counts against the classmate. Three in thirty days, and the classmate is not asked for feedback for a while.

## When the reports fill in

The reports are worked out overnight. The page shows when the reports were last worked out, for example "Worked out Dec 1, 2026, 08:22 PM. Updated every night." A report with no rows yet reads "Nothing to show yet."

## Related

- [Daily recall](/learning/daily-recall)
- [My recall questions](/learning/my-recall-questions)
