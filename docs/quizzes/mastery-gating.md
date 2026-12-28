---
title: How to lock skills until learners master the ones before them
description: "Use the Learning path in a RootWright LMS course to group lessons into skills, say which skill comes after which, and keep a skill locked until the learner has mastered what comes first."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-28
---

# How to lock skills until learners master the ones before them

In RootWright LMS, mastery gating keeps a skill closed until a learner has mastered the skills it comes after. You set it up in the course's **Learning path**: group lessons into skills, say which skill comes after which, and switch on **Lock until ready** for the skills that must wait.

This page covers building the learning path in the course builder and its gating rules. For what learners see, see [The learner's learning path](/learning/learning-path).

A course with no skills works as it always has. The learning path is optional.

## Before you start

- The course is saved and has lessons. A lesson belongs to one skill.

## Set up a skill and what it comes after

::: steps
1. Open the course in the course builder, go to **Launch**, and click **Learning path** under **Optional extras**.
2. On the **Skills** tab, click **Add a skill**, or click the arrow on a skill to open it.
3. In **Skill name**, enter what a learner will be able to do, such as "Lay a graded wash". Optionally add a line under it for learners.
4. Under **Lessons**, tick the lessons and modules that belong to this skill.
5. Under **Comes after**, click each skill a learner must master first.
6. Switch on **Lock until ready** if the skill must stay closed until then.
7. Click **Save learning path**.
:::

![The Learning path drawer with two skills](/images/quizzes/mastery-gating-01-skill-map.jpg)

*Course builder → Launch → Learning path. The second skill shows "after Mix clean colours" under its name.*

A lesson already used by another skill shows **In** *skill name* and cannot be ticked. Ticking a whole module also takes lessons you add to it later.

![A skill that comes after another, with Lock until ready switched on](/images/quizzes/mastery-gating-02-requires.jpg)

*"Lay a graded wash" comes after "Mix clean colours", with **Lock until ready** on. The bar at the foot reads "Not saved yet. The course's own Save does not save the learning path."*

## How gating works

| Setting | What a learner who is not ready gets |
|---|---|
| **Lock until ready** on | The skill's lessons show a padlock in the course outline and do not open. Hovering over one shows "This lesson opens once you have learned: *skill name*." |
| **Lock until ready** off | The lessons open. A notice reads "This lesson builds on *skill name*. You can read it now, but it is best learned after." with a **See the skill map** link. |

- A skill with nothing under **Comes after** is open from the start.
- If no skill comes after another, learners take the skills top to bottom, in the order listed.
- A skill cannot come after a skill that already comes after it. That skill shows crossed out, with "Crossed out: it already comes after this one."

![The notice a learner sees on a lesson whose skill comes after one they have not mastered](/images/quizzes/mastery-gating-05-learner-open-notice.jpg)

*With **Lock until ready** off, the exam opens and the notice reads "This lesson builds on Mix clean colours. You can read it now, but it is best learned after."*

![A locked lesson in the learner's course outline](/images/quizzes/mastery-gating-04-locked-lesson.jpg)

*With **Lock until ready** on, the exam has a padlock in the course outline. Opening it from a direct link shows the course overview and the message.*

## Check it as learners will see it

Click the **Learner preview** tab. It shows the path as a new learner sees it on the course page: each step, whether it is open from the start, and what it comes after. While you have unsaved changes, it reads "Showing your unsaved changes. Learners see them once you save."

![The Learner preview tab](/images/quizzes/mastery-gating-03-saved-map.jpg)

*Step 1 is "Open from the start". Step 2 reads "Best after Mix clean colours · can open early", because its lock is off.*

## Let learners test out of a skill

::: pro
Testing out needs RootWright LMS Pro.
:::

A learner who already knows a skill can take a short test instead of its lessons. A pass marks the skill, and everything before it, as mastered. Set it up on the **Testing out** tab.

![The Testing out tab](/images/quizzes/mastery-gating-06-testing-out.jpg)

*Testing out with 8 questions per test and an 80% pass mark, offered for both skills.*

| Setting | What it does |
|---|---|
| **Let learners test out** | Turns testing out on for the course. |
| **Questions per test** | How many questions a test draws from the skill's quiz and checkpoint questions. A skill with fewer uses all it has. A skill with fewer than three has no test. |
| **Pass mark** | From 50 to 100 percent. |
| **Offered for** | The skills that offer a test. |

Testing out is saved with the same **Save learning path** button.

## Order and remove skills

- Use the up and down arrows on a skill to change the order.
- Use the trash icon to remove a skill. The skill goes when you save, with what learners have reached in it. Its lessons stay in the course.

## Save the learning path

The learning path has its own **Save learning path** button, at the foot of the drawer while there are changes. The course's own **Update** does not save it. **Discard** drops your changes. A "Learning path saved." message confirms a save.

## FAQ

**Does a course need a learning path?**
No. Leave it empty and the course works as it always has.

**Can a lesson be in two skills?**
No. A lesson belongs to one skill.

**What counts as mastering a skill?**
Every lesson in the skill is done. If the skill's lessons have recall items, the learner must also still remember them well (on average about 85%), shown by a recall a week or more after they first met them. Passing the skill's test-out test in Pro also counts. A mastered skill whose recall later drops below 70% needs a refresh. This is from the plugin code (`app/Services/SkillMap/MasteryEvaluator.php`).

## Related

- [Course builder](/courses/course-builder)
- [The learner's learning path](/learning/learning-path)
- [Create a quiz](/quizzes/create-a-quiz)
- [Grading and results](/quizzes/grading-and-results)
