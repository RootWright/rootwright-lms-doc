---
title: How to add an exam lesson in RootWright LMS
description: "Add an Exam lesson in RootWright LMS: choose the Exam lesson type, add written-answer questions, and grade them yourself, since nothing is marked automatically."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to add an exam lesson in RootWright LMS

An exam in RootWright LMS is a lesson of type **Exam**, where students answer written questions. Written answers are not marked automatically: you read each one and grade it yourself in **Teaching → Grading**.

For quizzes that mark answers automatically, see [Create a quiz](/quizzes/create-a-quiz).

## Add an exam lesson

::: steps
1. Open the course in the course builder and click **Curriculum**.
2. Type the lesson title, choose **Exam** in the lesson type list, and click **Create**. The lesson builder opens.
3. To turn an existing lesson into an exam, open it in the lesson builder, click the lesson type chip under the title, and choose **Exam**.
:::

![The lesson builder with Exam selected as the lesson type](/images/quizzes/exams-01-lesson-type.jpg)

*The lesson builder for an exam lesson. The type chip under the title reads **Exam**.*

An exam lesson starts with two blocks: a **Quiz** block for automatically marked questions, and a **Question** block for written answers. Questions in the **Question** block use the type **Written answer**, which reads "Students write an answer. Nothing is marked automatically." The **Question** block can also hold **Fill in the blanks** questions, which are marked automatically.

## Add questions

::: steps
1. In the **Question** block, click **Add question** and enter the question text.
2. Optional: write a **Model answer**. It is for whoever marks the exam. Learners never see it.
3. Set **Points** with the minus and plus buttons. The default is 1.
4. Click **Add question** to add another question.
5. Click **Save**.
:::

A question that has no text shows **Needs a question** until you write one.

![An exam with two written-answer questions worth 5 points each](/images/quizzes/exams-02-written-questions.jpg)

*The **Question** block totals the questions and points, here "2 questions · 10 points". The first question's row reads "Model answer written".*

To reuse written questions from another lesson, click **Import** in the block. See [Share questions between lessons](/quizzes/shared-questions).

## What the student sees

After submitting, the student sees **Submitted — awaiting review**: "Some answers need your instructor to grade them. Your score so far is 1 of 11 and may go up." Questions that mark themselves, such as a rating scale, count straight away. The score goes up once you grade the written answers. The student can open the attempt again from **Your attempts** with **Review**.

![The exam result a student sees while written answers wait for grading](/images/quizzes/exams-04-student-awaiting-review.jpg)

*The student's view of a submitted exam, with their answers below.*

## Grade the answers

Written answers are not marked automatically. They wait for you in the grading queue.

::: steps
1. Go to **Teaching → Grading**. The **Teaching** tab shows how many submissions are waiting.
2. On the **Waiting** tab, find the student's exam. Its status reads **Grading**.
3. Click **Grade** to open the attempt.
4. For each answer marked **Needs grading**, read the **Student's answer**, set the **Score** and, if you like, write **Feedback**.
5. Click **Save** under each answer.
:::

![The grading queue with one exam waiting](/images/quizzes/exams-03-grading-queue.jpg)

*An exam waiting in Teaching → Grading. The queue lists the oldest submissions first and shows how long each has waited. Other rows are cropped out.*

![A quiz attempt open for grading](/images/quizzes/exams-05-grade-attempt.jpg)

*The attempt screen. The banner reads "2 answers need your grade." and **Go to the first** jumps to it. **Submission details** and **Questions** on the right show the student, the attempt and which questions still need a **Grade**.*

Answers that were marked automatically show **Awarded** with an **Edit grade** button, in case you want to change the mark. Graded attempts move to the **Graded** tab.

## Related

- [Question types](/quizzes/question-types)
- [Grading and results](/quizzes/grading-and-results)
- [Create a quiz](/quizzes/create-a-quiz)
- [Mock exams](/quizzes/mock-exams)
