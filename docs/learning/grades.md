---
title: How learners see their grades in RootWright LMS
description: "The Grades page in the RootWright LMS learner dashboard: an overall grade, what is marked, waiting or returned, a card per course, and with Pro the course grade and how it is made."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How learners see their grades in RootWright LMS

The **Grades** page in the RootWright LMS learner dashboard shows a learner's scores and their teachers' feedback across every course. It sums up what is marked, what is waiting and what came back to redo, lists each course with its grade, and opens a course to show every quiz and assignment in it. With Pro, each course shows its course grade and how that grade is made.

![The learner's Grades page with one completed course](/images/learning/grades-01-overview.jpg)

*Dashboard → Grades. Four summary cards, then **By course** with the **All**, **In progress** and **Completed** filters.*

## Open the Grades page

::: steps
1. Sign in and open your dashboard.
2. Click **Grades** in the sidebar.
3. Click a course card to see its quizzes and assignments. **All grades** takes you back.
:::

Inside a course, **My grades** in the bar above the lesson opens a grades panel for that course.

## The summary cards

| Card | What it shows |
|---|---|
| **Overall grade** | Worked out from your course grades, for example "100% from 1 course grade". It fills in once your first quiz or assignment is marked. |
| **Marked so far** | How many quizzes and assignments are marked, out of all of them. |
| **Waiting to be marked** | Work sent to your teachers that is not marked yet. |
| **To redo** | Work returned with notes. |

When something is returned or waiting, a **Needs your attention** list sits above the courses, with **Read feedback**, **Open quiz** or **Open assignment** for each item.

## A course's grades

![One course's grades: the grade badge, how the grade is made, and the list of quizzes and assignments](/images/learning/grades-02-course.jpg)

*Grades → Intro to Watercolor Painting. With Pro, the badge shows the course grade (here A+, **Final**) and **How this grade is made** lists each source and its share.*

The course page shows:

- The course status, its title, and how many quizzes and assignments are marked. **Go to course** opens the course.
- **Quizzes and assignments**: each item with its **Type**, **Status**, **Score** and the date it was **Marked**. The status is **Graded**, **Waiting to be marked**, **Returned** or **Not started**.
- **View feedback** on an item opens what the teacher wrote. New feedback is flagged with its date.

### The course grade (Pro)

With RootWright LMS Pro, the course card and course page show a letter or percentage grade, worked out from the course's grade weights (see [Grading and results](/quizzes/grading-and-results)).

| Badge caption | Meaning |
|---|---|
| **Final** | The course is finished. "Anything not handed in counted as 0." |
| **So far** | "Grade so far: …, from what has been marked. It may change as more is marked." |
| **No grade yet** | Nothing is marked yet. |

**How this grade is made** lists each source, such as **Exams**, **Quizzes** and **Assignments**, with its share of the grade and your score in it. Without Pro, the badge shows your **Average** score instead.

## When the page is empty or missing

- A learner with no quizzes or assignments sees "Nothing to grade yet. Your quizzes and assignments show here once you are enrolled in a course that has them."
- **Grades** shows in the sidebar only while **Gradebook** is on under **Settings → Quizzes & assessments**. It is on by default (`app/Services/AssessmentSettings.php`).
- A course whose **Show grades to students** switch is off (course builder → **Launch** → **Gradebook**) is left out of the page.

![The Grades page for a learner with nothing graded yet](/images/learning/grades-03-empty.jpg)

*A learner with no quizzes or assignments yet.*

## FAQ

**Does a learner see other learners' grades?**
No. The page shows only the signed-in learner's own work.

**Why is my overall grade empty?**
"Your grade appears once your first quiz or assignment is marked."

**Where do teachers grade the work?**
In **Teaching → Grading**. See [Grading and results](/quizzes/grading-and-results).

## Related

- [Grading and results](/quizzes/grading-and-results)
- [Assignments](/quizzes/assignments)
- [Exams](/quizzes/exams)
- [The student dashboard](/students/student-dashboard)
