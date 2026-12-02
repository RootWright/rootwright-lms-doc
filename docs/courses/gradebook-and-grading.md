---
title: How to set a course's grading and gradebook in RootWright LMS
description: "In RootWright LMS Pro, choose whether students see their own grades, how much exams, quizzes and assignments count toward the course grade, and which letter scale it uses."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to set a course's grading and gradebook in RootWright LMS

Each course in RootWright LMS Pro has its own grading rules. On the **Launch** step of the course builder, under **Optional extras**, **Gradebook** decides whether students see their own grades, and **Grading** decides how the course percentage is worked out and which grade it turns into.

::: pro
Course grading and the gradebook need RootWright LMS Pro.
:::

## Gradebook

::: steps
1. Open the course in the course builder and go to **Launch**.
2. Under **Optional extras**, click the gear icon on **Gradebook**.
3. Turn **Show grades to students** on or off.
4. Click **Done**, then **Update** at the top.
:::

![The Gradebook panel](/images/courses/gradebook-and-grading-01-gradebook.jpg)

*Launch → Gradebook.*

- **Show grades to students**: when off, "the grades panel on the course page returns nothing for this course. Site-wide grading stays on."
- **Open the gradebook** opens **Teaching → Gradebook**. Pick this course from its filter to see every student against every quiz and assignment, and export a CSV. See [Grading and results](/quizzes/grading-and-results#the-gradebook).

## Grading

::: steps
1. On **Launch**, under **Optional extras**, click the gear icon on **Grading**.
2. Under **What counts**, enter the share of the grade for **Exams**, **Quizzes and questions** and **Assignments**. The shares must add up to 100%.
3. Under **Scale**, leave **Use the site scale** on, or turn it off to use a scale of your own for this course (not tried on the test site).
4. Under **Display**, choose **Show grades as**: **Site default**, **Letter**, **Number** or **Both**.
5. Click **Save grading**.
:::

![The Grading panel](/images/courses/gradebook-and-grading-02-grading.jpg)

*Launch → Grading on a course with quizzes but no exams or assignments. **Save grading** stays greyed out while the total is not 100%.*

How the percentage is worked out, in the panel's words: "Each source is first turned into a percentage of its own points, then counts for its share." Every question in a quiz or exam counts by its points: multiple choice, true or false, fill in the blanks, short answers and essays. Written answers count once a teacher marks them.

| Message | What it means |
|---|---|
| "This course has no exams yet" | The course has nothing of that kind, so its share has nothing to count. |
| "Not counted" | That source's share is 0. |
| "Total 0%: 100% still to give. The shares must add up to 100% to save." | Raise the shares until they total 100%. |

The site scale is **A+ 90 · A 80 · B 70 · C 60 · D 50 · F 0** unless you changed it in settings. See [Quizzes & assessments settings](/settings/quizzes-and-assessments).

### AI marking

Below the grading rules, **AI marking** lists "The skills the AI follows when it marks work." Each mark still respects the assignment's points, late penalty and pass threshold, and every suggestion waits for you to approve. Click **Create a grading skill** to write a marking guide once, such as a rubric, for the AI to follow on every submission. See [AI skills](/ai/ai-skills).

## FAQ

**Why can't I save grading?**
The three shares must add up to 100%. The warning under them says how much is still to give.

**Do students see letters or numbers?**
Whatever **Show grades as** says. **Site default** follows the site setting.

**Does turning off Show grades to students stop grading?**
No. Grading continues and teachers still see grades. Only the student's grades panel for this course is empty.

## Related

- [Grading and results](/quizzes/grading-and-results)
- [Course settings and access](/courses/course-settings)
- [Assignments](/quizzes/assignments)
