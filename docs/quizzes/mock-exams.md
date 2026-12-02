---
title: How to offer mock exams in RootWright LMS
description: "Offer practice mock exams in a RootWright LMS Pro course: turn them on, tag questions to parts of the course, and set the exam size, pass mark, time limit and limits."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to offer mock exams in RootWright LMS

A mock exam is a practice exam a learner takes when they choose. RootWright LMS Pro draws each one fresh from a pool of questions, and only from the parts of the course that learner has completed. Turn it on in the course builder: go to **Launch** and click **Mock exams** under **Optional extras**.

::: pro
Mock exams are part of RootWright LMS Pro.
:::

![The Mock exams tab before mock exams are turned on](/images/quizzes/mock-exams-01-off.jpg)

*Course builder → Launch → Mock exams, before mock exams are turned on.*

## Set up mock exams

::: steps
1. Open the course in the course builder, go to **Launch**, and click **Mock exams** under **Optional extras**.
2. Switch on **Offer mock exams in this course**. The options appear.
3. Set how a mock exam is built. The options are in the table below.
4. Click **Save mock exams**. A "Mock exams saved." message confirms it.
5. Click **Write questions** to open the course's mock exam lesson in the lesson builder, and write the questions there.
6. Back under **The questions**, tag each question to **The part of the course this question is about**. Choose a module or a lesson. A question that is **Not in the pool yet: tag it** is never drawn.
:::

![The mock exam options, switched on](/images/quizzes/mock-exams-02-settings.jpg)

*The options with their defaults: 20 questions, no time limit, a 50% pass mark, no limit on free mock exams, and no wait between them.*

::: tip
The questions live in a lesson of their own that belongs to the mock exam. Learners do not see it in the course outline.
:::

If the pool has no questions yet, the panel reads "No questions yet. Write them in the lesson builder (the button above), then come back here to tag each one to the part of the course it is about."

## Options

| Option | What it does |
|---|---|
| **Questions in a mock exam** | From 5 to 200, spread evenly over the modules the learner has completed. A learner has a mock exam once that many questions are unlocked for them. Default 20. |
| **Share of the points needed to pass, in percent** | The pass mark. Default 50. |
| **Time limit, in minutes** | 0 for none. |
| **Free mock exams for each learner** | Leave empty for no limit. A mock exam that was started counts, whatever becomes of it. |
| **Hours between mock exams** | 0 for none. Counted from when the last one was handed in. |
| **What the learner sees afterwards** | What the learner is shown once the exam is marked. The default is their score, which answers were right, and the right answers. |

## The question pool

- The summary line counts the questions **in the pool**, those **not tagged yet**, and those **retired**.
- **Retire** takes a question out of the pool without deleting it. **Bring back** returns it.
- Questions tagged to a part of the course with no lesson to complete are never asked. The tab warns you about them.
- **Written answer: you mark it.** Written-answer questions need marking on every mock exam that draws them.
- **What a learner can draw** lists each module with "After this module: N of 20": how many questions a learner has unlocked once they finish it. If the pool can never fill a mock exam, it warns: "This pool can never fill a mock exam". Tag more questions, or make the mock exam shorter.
- **Results** lists graded mock exams. Until there are some, it reads "No mock exam has been graded yet. Results appear here as learners take them."

## Related

- [Exams](/quizzes/exams)
- [Question types](/quizzes/question-types)
- [Grading and results](/quizzes/grading-and-results)
