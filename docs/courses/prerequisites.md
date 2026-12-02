---
title: How to require another course first in RootWright LMS
description: "Set course prerequisites in RootWright LMS: make students complete, reach a progress level in, or enroll in another course before they can enroll, with all-or-any rules in Pro."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to require another course first in RootWright LMS

A prerequisite keeps a course closed until a student has finished, progressed through, or enrolled in another course. In RootWright LMS, set it on the **Launch** step of the course builder, under **Who can join, and when → Courses to finish first**. RootWright LMS Free allows one prerequisite per course. Pro allows several, and lets you choose whether students need all of them or any one.

## Add a prerequisite

::: steps
1. Open the course in the course builder and go to **Launch**.
2. Click **Who can join, and when**. Scroll to **Courses to finish first**. With none set, it says "No prerequisites. Anyone can enroll in this course. Require another course first to gate it."
3. Click **Add a prerequisite**.
4. In **Search courses to add as a prerequisite**, type part of a course title and pick the course.
5. Next to **must be**, choose the condition: **completed**, **reached progress of** or **enrolled in**. For **reached progress of**, enter the percentage (100 unless you change it).
6. Click **Update** at the top to save. The row's summary now ends with "1 course first".
:::

![A prerequisite set on Launch](/images/courses/prerequisites-01-course-first.jpg)

*Launch → Who can join, and when → Courses to finish first. "Watercolor Basics (drip test)" must be **completed**. The top bar shows "1 change not live yet" until you click **Update**.*

| Condition | The student must |
|---|---|
| **completed** | Finish the other course. |
| **reached progress of** | Reach at least the percentage you set in the other course. |
| **enrolled in** | Be enrolled in the other course, finished or not. |

In the search results, the course you are editing is marked "(this course)" and courses already on the list are marked "(already added)".

## More than one prerequisite

::: pro
Several prerequisites and any-of rules need RootWright LMS Pro. Without Pro, the editor holds one row and says "Multiple prerequisites and any-of rules are part of RootWright Pro."
:::

With Pro, the line above the rows reads **Students must satisfy** *all* **of these before enrolling**. Change **all** to **any** to let one finished prerequisite be enough. Click **Add another prerequisite** to add a row, and the **×** on a row (**Remove prerequisite**) to remove it.

## What students see

The texts below are from the plugin code. They were not shown on the test site, because no published demo course has a prerequisite there.

- On course cards in the catalog, a locked course shows a **Prerequisites required** badge.
- On the course page, a student who has not met the rule sees "Finish these first:" (or "Finish one of these first:" for an any-of rule) followed by links to the courses.
- A visitor who is not logged in is asked to sign in first: "Please sign in to continue — this course has prerequisites to check."

## FAQ

**Do students already enrolled lose access when I add a prerequisite?**
The rule is checked when someone enrolls ("before enrolling"), so it gates new enrollments.

**Can a course require itself, or the same course twice?**
No. The search marks the current course "(this course)" and courses already on the list "(already added)".

**What happens if a prerequisite course is deleted?**
Its row shows "Deleted course (#ID)" so you can remove it.

## Related

- [Course settings and access](/courses/course-settings)
- [Drip course content](/courses/drip-schedule) for opening lessons over time, including **After prerequisites** rules inside a course
- [Mastery gating](/quizzes/mastery-gating) for skills inside one course
