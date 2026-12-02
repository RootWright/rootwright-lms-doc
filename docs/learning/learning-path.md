---
title: What learners see on a course's learning path in RootWright LMS
description: "The learner's Learning path page in RootWright LMS: the Up next card, skills grouped in the order they open, skill states, pinning a skill to learn next, and testing out with Pro."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# What learners see on a course's learning path in RootWright LMS

When a course has a learning path, RootWright LMS gives each learner a **Learning path** page for it. The page shows the skill to learn next in an **Up next** card, the course's skills in groups in the order they open, and the lessons of the skill you pick. Learners open it with **Learning path** in the bar above any lesson of the course.

![The learner's Learning path page with the Up next card and two groups](/images/learning/learning-path-01-learner.jpg)

*Dashboard → a course → Learning path. "0 of 2 skills learned" at the top right, **Up next** below, the groups on the left and the selected skill on the right.*

You build the learning path in the course builder. See [Mastery gating](/quizzes/mastery-gating).

## Open the learning path

::: steps
1. Open the course from **Your Courses** in your dashboard and open any lesson.
2. Click **Learning path** in the bar above the lesson.
3. **Back to the course** at the top left takes you back.
:::

The page address is `#/my-courses/<course ID>/map` in the dashboard. A course without skills shows "This course has no learning path." and no **Learning path** button.

## The Up next card

The green card at the top names the skill to learn next, with its progress, for example "0 of 1 lessons". The whole card is a link: click it or **Continue** to open the next lesson of that skill.

If you have pinned a skill, the card reads **Pinned · learn this next** instead of **Up next**.

## The groups

Skills are grouped in the order they open: **Start here**, **Next**, **After that** and **Last**. A course whose skills are learned one after another shows "The skills of this course are learned in order, one after another." Each group shows how many of its skills you have learned, for example "0 of 1 learned".

Click **Hide** to fold a group. A folded group still lists its skills as small chips, so you can see what is in it. **Show** opens it again. A group where every skill is learned, or every skill is locked, starts folded.

![A folded group showing its skill as a chip](/images/learning/learning-path-02-folded.jpg)

*The **Last** group folded. Its skill, "Lay a graded wash", still shows as a chip.*

## Skill states

| State | Meaning |
|---|---|
| **Ready** | You can start it. |
| **In progress** | You have started its lessons. |
| **Learned** | You finished its lessons and, where it has recall items, still remember them. |
| **Tested out** | You passed its test instead of its lessons (Pro). |
| **Needs a refresh** | You learned it, but your recall has dropped: "You remember about N% of this." |
| **Later** | It is best learned after another skill, but you can start it now. |
| **Locked** | It stays closed until you have learned the skill it rests on. |

## A skill's lessons

Click a skill to see it on the right: its lessons, each marked once done, and a button into the next lesson. The button reads **Start**, **Continue**, **Start anyway** (for a skill best learned after another one) or **Review** (for a skill you have learned). Each lesson row is a link too.

A skill that is best learned after another shows a note, for example "Best learned after: Mix clean colours. You can start it now." A locked skill reads "Locked until you have learned: …".

![A skill that is best learned after another, with its note and Continue](/images/learning/learning-path-03-skill.jpg)

*"Lay a graded wash" selected. The course author left it open, so it can be started before "Mix clean colours".*

### Learn a skill next

Click **Learn this next** on an open skill you have not finished to pin it. It then shows in the top card as **Pinned · learn this next**, and the skill shows **Pinned** in its group. **Stop pinning** goes back to the order the course sets.

### Test out of a skill (Pro)

With RootWright LMS Pro, a skill the author offers a test for shows **Already know this?** with **Test out**. The test draws questions from the skill's own quiz and checkpoint questions: "Get N% right and this skill, and what it rests on, is passed. You can try a skill once a week." Testing out was not offered on the test course, so this is from the plugin code (`rootwright-lms-pro/ui/src/learning/TestOut.jsx`).

## FAQ

**Why can I not open a skill?**
The author locked it until you learn the skill it rests on. The skill names what you need first.

**Does the learning path change which lessons I can open in the course?**
Only for locked skills. Their lessons show a lock in the course outline until the skill they rest on is learned.

**What does pinning change?**
Only which skill the top card suggests next. It does not unlock anything.

## Related

- [Mastery gating](/quizzes/mastery-gating) for building the learning path.
- [Lesson completion](/learning/lesson-completion)
- [Daily recall](/learning/daily-recall)
