---
title: How to set conditional certificates in RootWright LMS
description: "Award a RootWright LMS certificate only when a student meets your rules, such as a score of at least 70% on every quiz, from Launch → Certificate in the course builder."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to set conditional certificates in RootWright LMS

A conditional certificate is awarded only when a student meets rules you set. Completing the course is not enough on its own. For example, you can require a score of at least 70% on every quiz.

You set this for each course in the course builder, under **Launch → Optional extras → Certificate**.


## Before you start

- The course has the quizzes, exams or assignments that your rules will check.
- You can edit the course.

## Choose when a certificate is awarded

::: steps
1. Open the course in the course builder and click **Launch**, the third step at the top.
2. Under **Optional extras**, switch on **Certificate** and click its gear. The **Certificate** panel opens on the right.
3. Under **Award a certificate**, choose one of the options below.
:::

| Option | When a student gets the certificate |
|---|---|
| **No certificate** | Never. Students finish the course without earning anything. |
| **Automatically, on completion** | As soon as they complete the course. |
| **Only when an instructor issues it** | When an admin or a lead instructor issues it from the student's **Certificates** tab in People. |
| **Automatically, if the student meets my criteria** | When the rules below are met. This page covers this option. |

![The Certificate panel with No certificate selected](/images/certificates/conditional-certificates-00-course-tab.jpg)

*Course builder → Launch → Certificate. The default is **No certificate**.*

## Add a rule

When you choose **Automatically, if the student meets my criteria**, the **Criteria** card says "No criteria yet. Until you add one, nobody can earn this certificate."

![The criteria option with no rules yet](/images/certificates/conditional-certificates-01-criteria-mode.jpg)

*The Certificate row now reads "Those who meet your rules".*

Click **Add a rule**, or start from one of the ready-made rules under **or start from**: **Score 70% across every quiz**, **Pass every assignment** or **Answer 80% of checkpoints**.

Rules are arranged in groups. A group has its own rules, and the groups are joined together.

::: steps
1. Next to **The student must meet**, choose **all** or **any** of these groups.
2. In a group, next to **Meet**, choose **all** or **any** of the rules below.
3. Set the rule. Choose a measure, such as **score a percentage of**, then a comparison such as **at least**, and a value such as `70` %.
4. Choose what the rule counts, such as **Quizzes**, which ones (**all of them**), and which attempt counts (**best attempt**).
5. Click **Add rule** to add another rule to the group, or **Add group** for a new group. **Remove group** deletes a group, and the × removes a rule.
:::

![A criteria group with one rule: score at least 70% on every quiz](/images/certificates/conditional-certificates-02-rule.jpg)

*A group with one rule. **How this reads to a student** shows it in words: "Score at least 70% across every quiz."*

### What a rule can measure

- **Measure**: **score a percentage of**, **earn marks across**, **pass every one of**, or **pass a number of**.
- **Comparison**, for a percentage: **at least**, **more than**, **exactly**, **at most** or **less than**.
- **What it counts**: **Quizzes**, **Exams**, **Assignments**, **Quizzes, exams and assignments**, **Course grade**, **Checkpoints** or **Recall**.
- **Which items**: **all of them**, or **only the ones I pick**.
- **Attempt**: **best attempt**, **latest attempt** or **first attempt only**.

## Show the criteria to students

Tick **Show these criteria to students** to show the rules to students in words, as in **How this reads to a student**. Leave it off to keep the rules private.

## Choose the certificate design

Under **Certificate design for this course**, leave **Site default** to follow **Settings → Certificates**, or pick one of the published designs. The design you choose here applies to this course only. See [Certificate studio](/certificates/certificate-studio).

## Sign the certificate

The **Who signs this certificate** box lists the instructors who sign. A signer without a signature shows "you have not added yours yet" and an **Add your signature** button.

## Students who already finished

If students finished the course before it awarded certificates, the panel says, for example, "1 learner finished this course before it awarded certificates. Those who meet your criteria are issued one, and emailed it. Nobody else is changed." Click **Issue their certificates** to do that.

## Save the course

Click **Done** to close the panel, then **Update** in the top bar. The certificate rules are not live until you save.

## Messages you may see

- **"No criteria yet. Until you add one, nobody can earn this certificate."** Add at least one rule.
- **"Completing the course is not enough on its own — the rules below decide."** This note is shown under the option when rules decide the award. It is not an error.

## Related

- [Course builder](/courses/course-builder)
- [Certificate studio](/certificates/certificate-studio)
- [Grading and results](/quizzes/grading-and-results)
