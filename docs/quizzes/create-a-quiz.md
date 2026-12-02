---
title: How to create a quiz in RootWright LMS
description: "Create a quiz in RootWright LMS: add a quiz lesson, write questions with answers, mark the correct answer, set points, set the quiz rules, and add quick checks inside a lesson."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to create a quiz in RootWright LMS

A quiz in RootWright LMS is a lesson with a **Quiz** block of questions. Create a lesson of type **Quiz** in the course builder, add questions in its **Quiz** block, mark the correct answers, then set the pass mark and attempts with **Edit rules**.

## Before you start

- The course must exist. See [Add a course](/courses/add-a-course).
- Quizzes must be turned on. They are on by default under **Settings → Quizzes & assessments**.

## Create the quiz lesson

::: steps
1. Open the course in the course builder and click **Curriculum**.
2. In a module, type the lesson title, choose **Quiz** in the lesson type list, and click **Create**. The lesson builder opens.
3. Scroll to the **Quiz** block, under **Lesson content**.
:::

You can also add a **Quiz** block to any lesson: under **Check understanding**, click **Quiz**. A lesson holds one Quiz block.

![The Quiz block with one question and its rules](/images/quizzes/create-a-quiz-01-blocks.jpg)

*The Quiz block. The chips under the title show the rules in force: **Pass mark**, **To complete**, **Attempts**, **Another try** and **Feedback**.*

## Add a question

::: steps
1. Click **Add question**. A new question opens.
2. Type the question in **Write a question here**.
3. Optional: change the type from the menu on the right, such as **Multiple choice**. See [Question types](/quizzes/question-types).
4. Type each answer. Click **Add answer** for more.
5. Click the circle or box next to each right answer. It shows **Correct**.
6. Set **Points** with the minus and plus buttons.
7. Optional: tick **Also ask in recall** to ask learners this question again later. See [Daily recall](/learning/daily-recall).
8. Click **Save**.
:::

![A question open, with three answers and one marked Correct](/images/quizzes/create-a-quiz-02-question.jpg)

*An open Multiple choice question. Students tick every option they think is right. The closed row above shows the correct answer, the answer count, the type and the points.*

A question with a problem shows a warning sign in its row, for example **No correct answer marked**, **Needs at least two answers** or **Needs a question**. Click a question's row to open or close it.

The three dots at the end of an open question hold **Duplicate question**, **Reset question** and **Remove question**. Removing takes it off this lesson only.

To bring in questions another lesson already has, click **Import**. See [Share questions between lessons](/quizzes/shared-questions).

## Quiz rules

Click **Edit rules** in the Quiz block. Save the lesson first: a new quiz reads "Save the lesson to set the quiz's rules." The settings apply to this quiz only. Fields marked with a dot override the site defaults.

![The Quiz Settings dialog](/images/quizzes/create-a-quiz-03-settings.jpg)

*Quiz Settings. Pass percentage defaults to 70.*

| Setting | Default | What it does |
|---|---|---|
| **Pass Percentage (%)** | 70 | Minimum score to pass. In a course with **Pass to complete** on, the course's **Score needed** is used instead. |
| **Must pass to complete** | On for a new quiz | The lesson completes only when the learner reaches the pass percentage. Off: any submitted attempt completes it, unless the course's **Pass to complete** is on. |
| **Negative Marking (%)** | 0 | Share of a question's points taken off for a wrong answer. 0 turns it off. Unanswered questions are never penalised. |
| **Questions Per Page** | Empty | 1, 2, 5 or 10 questions on screen at once. |
| **Time Limit (Minutes)** | 0 | Time limit for the whole quiz. 0 turns it off. |
| **Question Display Order** | Preserve Order | **Preserve Order**, **Ascending**, **Descending** or **Randomized**. |
| **Attempts Allowed** | 1 | How many times a student may take the quiz. 0 means unlimited. |
| **Another try after a wait** | On, 1 day | In a course with **Pass to complete** on, a learner who used every attempt without passing gets one more try after this wait. Off: the next try opens straight away. |
| **Show Feedback** | After Submission | **After Submission**, **Correct/Incorrect**, **No Feedback** or **On request**. With **On request**, answers stay hidden until the learner asks, and revealing a question locks their answer to it. |
| **Open-Ended Review** | Review Required | Whether open-ended answers need manual review. |

Click **Save Settings**. **Reset** puts every setting back to the site default.

## Add quick checks inside a lesson

A **Quick check** is one to three questions in the middle of a lesson's text. It is not graded. What a learner misses comes back in their recall.

::: steps
1. In **Lesson content**, type **/** and choose **Quick check**.
2. Type the **Question** and the answers. Tick every answer that is right.
3. Click **Add an answer** for more answers, up to six.
4. Optional: write an **Explanation, shown after answering (optional)**.
5. Click **Add a question** for a second or third question.
6. Click **Save**.
:::

![A Quick check block with two questions](/images/quizzes/create-a-quiz-04-quick-check.jpg)

*A Quick check with two questions. Each question has an **Add an answer** pill and, once there is more than one question, a **Remove** pill.*

**Remove** takes that question out of the block. It shows only while the block has more than one question.

## Test it

Open the course as a student, or use a test account, and take the quiz. Check the score against the pass percentage. See [Grading and results](/quizzes/grading-and-results).

## Related

- [Question types](/quizzes/question-types)
- [Share questions between lessons](/quizzes/shared-questions)
- [Mastery gating](/quizzes/mastery-gating)
- [Exams](/quizzes/exams)
