---
title: How lesson completion works in RootWright LMS
description: "How students complete lessons in RootWright LMS: the Mark complete button, the lesson count in the course player, required lessons, and the notes and recall buttons on a lesson."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How lesson completion works in RootWright LMS

In RootWright LMS, students mark a lesson complete with the **Mark complete** button at the top right of the lesson. The course outline on the left counts finished lessons, for example "1 of 4 lessons", and a finished lesson shows **Completed** in place of the button.

![A lesson in the student player, with Mark complete at the top right](/images/learning/lessons-02-student-player-lesson.jpg)

*A lesson in the course player. **Learning path**, **My grades** and **Mark complete** sit at the top right. The outline shows "1 of 4 lessons".*

::: warning Open issue on the 1.0.0 build
An earlier pass on the lab site found that **Mark complete** did not change the progress count. On this pass, finished courses on the lab show their lessons as **Completed** and the count at "4 of 4 lessons", but **Mark complete** itself was not clicked again. Until the issue is closed, do not rely on completion to unlock content or issue certificates. See [Troubleshooting](/help/troubleshooting).
:::

## What students see on a lesson

- The lesson title and the course name under it. The lesson type is not shown.
- In the bar above the lesson: **Q&A**, **Learning path** (when the course has one), **My grades**, and **Mark complete** or **Completed**.
- **My notes** and **My recall questions** under the content, and again in the top bar.
- Buttons at the bottom that name the previous and next lessons.

### My notes

**My notes** opens a panel under the lesson: "Private to you. Select text in the lesson to pin a note to that paragraph." Type in **Write a note. Only you can see it.** and click **Add note**.

![The My notes panel open under a lesson](/images/learning/lesson-completion-01-my-notes.jpg)

*My notes, beside My recall questions. Both are private to the student.*

**My recall questions** works the same way for questions that come back in Today. See [My recall questions](/learning/my-recall-questions).

## What completion controls

Completion drives the course progress bar, the "lessons complete" count and, when set, course completion and the certificate. A lesson set to **Required to move on** in the lesson builder must be finished before the next one opens. In a course with a [learning path](/learning/learning-path), finished lessons also count toward each skill.

## Related

- [Lessons](/learning/lessons) for setting **Required to move on** in the lesson builder.
- [The learner's learning path](/learning/learning-path)
- [What students see](/students/student-experience)
