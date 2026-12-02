---
title: How to share quiz questions between lessons in RootWright LMS
description: "Share the same quiz questions across lessons in RootWright LMS: import them with Share them, see which lessons use a question, and what happens when a teacher may not edit every lesson."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to share quiz questions between lessons in RootWright LMS

In RootWright LMS, one question can sit on more than one lesson. A shared question is the same question everywhere it is used: when you change it on one lesson, the change shows on every lesson that has it. To share questions, open a quiz in the lesson builder, click **Import**, pick the lesson that has them, and choose **Share them**.

If you want an independent copy instead, choose **Copy them**. See [Copy or share](#copy-or-share) below.

## Share questions from another lesson

::: steps
1. Open the lesson that should get the questions in the lesson builder, and save it once if it is new.
2. In the **Quiz** block, click **Import**. The **Import questions from a lesson** dialog opens.
3. Type in **Find a lesson** and click the lesson that has the questions.
4. Choose **Share them**.
5. Tick the questions you want. Every question starts ticked.
6. Click **Import** *N* **questions**.
:::

![Choosing two questions to share from another lesson](/images/quizzes/shared-questions-01-import.jpg)

*Choose the questions. **Share them** is picked, and two of the seven questions are ticked.*

Shared questions are added straight away. A message confirms it, for example "2 questions shared with “Quick check: colour mixing quiz”". You do not need to save the lesson for the share to count.

The **Q & A** block has the same **Import** button for written-answer and fill-in-the-blanks questions.

## Copy or share

| Option | What you get |
|---|---|
| **Share them** | The same questions, on both lessons. An edit on either lesson shows on the other. Added straight away. Needs a saved lesson: on a new lesson it reads "Save this lesson first to share questions with it." |
| **Copy them** | New questions of this lesson, saved with it. Changing them leaves the other lesson as it was. Click **Save** to keep them. |

## See which questions are shared

A shared question shows **Shared ·** *N* **lessons** in its row. When you open it, a note reads "This question is on 2 lessons. Changes you save here show in all of them."

![A shared question open in the Quiz block](/images/quizzes/shared-questions-02-shared-note.jpg)

*Both imported questions show **Shared · 2 lessons**. The open one carries the note about where its changes show.*

## Take a shared question off one lesson

Open the question's **Question actions** menu (the three dots) and choose **Remove question**. RootWright LMS asks "Remove this question from the lesson?" and explains "It comes off this lesson only. Other lessons that use it keep it." Click **Remove**.

To make a version you can change on its own, choose **Duplicate question**. The copy belongs to this lesson only.

## When you may not edit every lesson

Changing a shared question needs edit rights on every lesson it is on. An administrator can always change it. A teacher who can edit this lesson but not one of the others sees the question read-only, with a lock and the note "This question is shared with a lesson you cannot edit, so you can only read it here. You can still take it off this lesson, or duplicate it to make your own copy."

On a read-only question:

- The question text, answers, points, image and type menu are turned off.
- **Reset question** is turned off.
- **Remove question** and **Duplicate question** still work.

If a teacher's save still includes a locked question, RootWright LMS keeps that question as it was and leaves its content alone.

::: todo Screenshot to add
The read-only view of a locked shared question. It shows only for a teacher who cannot edit one of the lessons; administrators never see it, and the test site has no such teacher on the demo courses. The behaviour above is from the plugin code (`app/Policies/LessonPolicy.php` `sharedQuestionsLocked()`, `QuestionParts.jsx` `SharedNote`).
:::

## FAQ

**Do learners see that a question is shared?**
No. Sharing only changes where an edit lands. Each lesson's learners answer the question as part of that lesson.

**I changed a shared question. Why did another course change too?**
A shared question is one question. Use **Duplicate question** to make a separate copy before you change it.

**Can I share questions with a lesson I have not saved yet?**
No. Save the lesson first, or use **Copy them**.

**Who can share a question into my lesson?**
Anyone who can edit your lesson and the lesson the question comes from.

## Related

- [Create a quiz](/quizzes/create-a-quiz)
- [Question types](/quizzes/question-types)
- [Exams](/quizzes/exams)
