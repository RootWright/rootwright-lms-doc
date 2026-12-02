---
title: "Course builder: modules, lessons and lesson types"
description: "Build a RootWright LMS course curriculum on the Curriculum step: create modules, add lessons of each type, insert lessons from your library and reorder items."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Course builder: modules, lessons and lesson types

In RootWright LMS, you build a course's outline on the **Curriculum** step of the course builder. Group lessons into modules, add lessons of any type, insert lessons you already have, and drag items into order. Each new lesson opens in the lesson builder.

![The Curriculum step with two modules](/images/courses/course-builder-04-curriculum.jpg)

*Curriculum for "Intro to Watercolor Painting": two modules, each lesson's type under its title, and the **This course** summary on the right.*

## Modules and lessons

A course has two kinds of items:

- **Modules** group related lessons. A module has a title and an optional description of up to 255 characters. Modules are optional.
- **Lessons** hold the content. Lessons can sit inside a module or under **Not in a module**, which students see after the modules. A course with no modules lists its lessons under **Lessons**, "Attached to the course directly, in this order."

The **This course** panel counts modules and lessons, with a line per lesson type. **Change how lessons open** jumps to the drip schedule on **Launch**. See [Drip course content](/courses/drip-schedule).

## Add a module

::: steps
1. Open the course and click **Curriculum** in the step bar.
2. Click **Add module**.
3. Enter a **Module title** and, optionally, a **Description**.
4. Click **Create module**. The message "Module created!" appears.
:::

![The Create module dialog](/images/courses/course-builder-02-module-created.jpg)

*The Create module dialog. The description is "Optional, 255 characters max."*

The button with the download icon next to **Add module** imports a module from another course.

## Add a lesson

::: steps
1. In the module, find the field **New lesson title — press Enter to create and open it**.
2. Choose the lesson type from the dropdown next to it.
3. Type the title and press **Enter**, or click **Create**. The lesson opens in the lesson builder.
:::

To reuse a lesson you already have, click **Insert Lesson**: "Insert an existing lesson from your library into this module."

## Lesson types

![The lesson type dropdown](/images/courses/course-builder-03-lesson-types.jpg)

*The lesson type dropdown with RootWright LMS Pro active. **SCORM package** comes from Pro.*

| Type | Use it for | Plan |
|---|---|---|
| **Text and Media** | Written lessons with images and embedded media. | Free |
| **Video with Caption** | A lesson built around one video. See [Video & storage](/integrations/video-storage). | Free |
| **Quiz** | Questions students answer. See [Create a quiz](/quizzes/create-a-quiz). | Free |
| **Question and Answer** | A lesson where students answer a prompt. | Free |
| **Assignment** | Work students submit for grading. See [Assignments](/quizzes/assignments). | Free |
| **SCORM package** | A course exported from Storyline, Rise, iSpring or similar. See [SCORM packages](/courses/scorm). | Pro |
| **Exam** | An assessment with an exam window. See [Exams](/quizzes/exams). | Free |

## Reorder and manage items

- Drag a module or lesson by its handle (**Drag to reorder**) to move it.
- The pencil icon renames a module or opens a lesson.
- The **⋮** button opens **Module actions** or **Lesson actions**, such as **Remove from module** or deleting the item.

Removing a lesson from a module keeps the lesson: "The lesson itself is kept, and stays in any other course that uses it." Deleting a module keeps its lessons in the library.

## The lesson builder

Clicking a lesson opens the lesson builder. The course outline stays on the left, so you can move between lessons or **Add lesson** and **Add module** from there. Across the top of the lesson are its settings: the lesson type, **Who can open it** (for example **Enrolled students only**), whether it is needed to move on (**Optional to move on**), and **Selling** (**Included with course**). Below are **Lesson content**, **Recall** and **Summary**. Click **Save** to keep your changes. See [Lessons](/learning/lessons).

## FAQ

**Do I have to use modules?**
No. "Modules are optional." Lessons can sit directly on the course.

**Can one lesson be in two courses?**
Yes. Lessons live in one library. Use **Insert Lesson** to add an existing lesson to another course.

**Where is the SCORM package type?**
It needs RootWright LMS Pro. Without Pro, the dropdown lists six types.

## Related

- [The Lessons and Topics screens](/courses/lessons-and-topics)
- [Course page lists and learning options](/courses/course-details-options)
- [SCORM packages](/courses/scorm)
