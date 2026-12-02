---
title: Grading quizzes and reviewing results in RootWright LMS
description: "Review quiz and assignment results in RootWright LMS: use the Grading queue, the Assessments list and the Gradebook, and set how a course grade is worked out and shown."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Grading quizzes and reviewing results in RootWright LMS

RootWright LMS marks quiz questions automatically. Assignments and written answers wait in **Teaching → Grading** until an instructor marks them. Results are collected in the **Assessments** list and, with Pro, the **Gradebook**. Learners see their own results on their [Grades page](/learning/grades).

## The grading queue

Go to **Teaching → Grading**. The **Grading queue** lists submissions that need a mark, oldest first, with how long each has waited.

![An exam waiting in the grading queue](/images/quizzes/grading-01-queue.jpg)

*A row of the grading queue: the student, the assessment and its course, when it was submitted, its status, what it is out of, and **Grade**. Other rows are cropped out.*

- **Waiting** shows what still needs marking. **Graded** shows what you have marked, with **View** in place of **Grade**.
- **All**, **Assignments** and **Quizzes** narrow the list by type.
- **Refresh** reloads the list.

When nothing is waiting, the queue reads "Nothing to grade right now". To grade, see [Exams](/quizzes/exams#grade-the-answers) and [Assignments](/quizzes/assignments#grade-a-submission).

## The Assessments list

Go to **Teaching → Assessments**. It lists every quiz, exam and assignment across your courses, with the course, the question count and points, the attempt count and anything waiting to be graded. See [The Assessments screen](/quizzes/assessments).

## The Gradebook

::: pro
The Gradebook needs RootWright LMS Pro. Free shows a locked page in its place.
:::

Go to **Teaching → Gradebook**. It shows every student's entries across quizzes and assignments, with the score, the result and the date.

![The Gradebook searched for one student](/images/quizzes/gradebook-01.jpg)

*Teaching → Gradebook, searched for John Doe. A graded assignment shows **Passed** and **View**; an exam still being marked shows **Grading** and **Grade**.*

| Control | What it does |
|---|---|
| **All**, **Submitted**, **Grading**, **Graded**, **Returned**, **Draft** | Filter by status. |
| **Search students** | Find one student's entries. |
| **All courses**, **All types** | Filter by course, and by assignments or quizzes. |
| **List**, **Matrix** | Switch between a list of entries and a grid of every student against every assessment. Pick a course in the filter to see the matrix and export CSV. |
| **Reset** | Clears the filters. |

Grades appear in the gradebook only if the site allows it. Under **Settings → Quizzes & assessments**, the **Gradebook** switch must be on.

### Show grades to students, per course

In the course builder, go to **Launch** and click **Gradebook** under **Optional extras**. **Show grades to students** decides whether learners see their grades for this course. When it is off, the grades panel on the course page returns nothing for this course. **Open the gradebook** takes you to **Teaching → Gradebook**.

## How a course grade is worked out

::: pro
Course grading needs RootWright LMS Pro.
:::

In the course builder, go to **Launch** and click **Grading** under **Optional extras**.

![The Grading panel of a course](/images/quizzes/grading-02-course-grading.jpg)

*Course builder → Launch → Grading. **What counts**, **Scale** and **Display**, then **Save grading**.*

| Section | What you set |
|---|---|
| **What counts** | The share of the grade for **Exams**, **Quizzes and questions** and **Assignments**. The shares must add up to 100% to save. A source the course has no lessons for reads, for example, "This course has no exams yet". |
| **Scale** | **Use the site scale** (A+ 90 · A 80 · B 70 · C 60 · D 50 · F 0), or switch it off to set the course's own. |
| **Display** | **Show grades as**: **Site default**, **Letter**, **Number** or **Both**. |

Each source is first turned into a percentage of its own points, then counts for its share. Written answers count once a teacher marks them.

On the test site, a course whose mix was never saved shows 0% for every source and "Total 0%: 100% still to give." Until you save a mix, each source the course has counts equally (from the plugin code, `GradingSettings::normaliseWeights()`). Enter shares that add up to 100 and click **Save grading**.

With AI marking set up, the same panel lists the grading skills the AI follows. See [Assignments](/quizzes/assignments#mark-with-ai).

## Related

- [Create a quiz](/quizzes/create-a-quiz)
- [Exams](/quizzes/exams)
- [Assignments](/quizzes/assignments)
- [The Assessments screen](/quizzes/assessments)
- [The learner's Grades page](/learning/grades)
