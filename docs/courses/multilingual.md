---
title: How to translate courses in RootWright LMS
description: "Translate RootWright LMS courses with WPML or Polylang: add a language from the Courses screen, translate titles, modules, lessons and price names, and keep one set of learner records."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro), WPML 4.x
last_verified: 2026-12-02
---

# How to translate courses in RootWright LMS

RootWright LMS translates courses through WPML or Polylang. With either plugin active, each course on **Teaching → Courses** shows its language codes and a **+** button. Click **+**, pick a language, and RootWright LMS creates a draft translation and opens it in the course builder. You translate the words. The structure, prices and learner records stay with the original course.

## Before you start

- Install and set up **WPML** or **Polylang** with at least two languages. RootWright LMS has no language settings of its own. If both plugins are active, it uses WPML.
- Set the course's language in your translation plugin. A course with no language shows **No language** on the Courses screen and cannot be translated until it has one.
- You need permission to edit the course. A translation counts as the same course only when its author may edit the original (see [FAQ](#frequently-asked-questions)).

## Add a translation

::: steps
1. Go to **Teaching → Courses**. Each course card shows its language codes, for example **EN-US**, with a dashed **+** button next to them.
2. Click **+** on the course. A menu lists the languages the course is not in yet, for example **Add French** and **Add German**.
3. Pick a language. RootWright LMS creates a draft copy in that language and opens it in the course builder.
4. On **Basics**, translate the **Course title**, **Description** and **Short description**. The course link uses the language's URL, for example `lab.test/de/course-catalogue/`.
5. Go to **Curriculum** and translate the module names and descriptions. Click **Translate into German** (or your language) on each lesson to create and open its translation.
6. Click **Publish** when the translation is ready. Until then it is a draft, and learners browsing in that language see the original.
:::

![The Add a language menu on a course card](/images/courses/multilingual-01-add-language.jpg)

*The **+** menu on a course card lists the site's other languages: here **Add French** and **Add German**.*

![A course with an English original and a German draft](/images/courses/multilingual-02-languages.jpg)

*After adding German, the card shows **EN-US** and **DE**. A draft code shows in orange until you publish it.*

![The Courses screen in list view with the Languages column](/images/courses/multilingual-03-list-view.jpg)

*In list view, the **Languages** column holds the same codes and the **+** button. The column only appears while WPML or Polylang is active.*

## What you translate and what stays with the original

A translation shares everything except its words with the original course. The builder marks the parts you cannot change with **Set in English** (or the original's language).

| Part of the course | In a translation |
|---|---|
| Course title, description, short description, link | Translated. |
| Course card image, intro video, category, tags | Set on the translation itself. A new draft starts with these empty. |
| Level, format, duration, pace | Shown read-only, marked **Set in English**. |
| Modules | Names and descriptions are translated. Modules and lessons are added, moved and removed in the original only. |
| Lessons | Each lesson gets its own translation with **Translate into &lt;language&gt;**. Lesson text, video and attachments can differ per language; a lesson without its own video or file uses the original's. |
| Quiz questions and checkpoints | Question and answer wording is translated. Which answer is correct, points and structure come from the original. |
| Prices, discount, store | Set in the original. In a translation you only rename each price option ("Prices, discount and store are set in English. Here you translate each option's name."). |
| Enrolments, progress, grades, certificates | One set of records, stored on the original course. A learner who switches language keeps their progress. |
| Course bundles (Pro) | Bundles translate the same way. A translated course in a bundle links to its translation. |

![The Basics step of a German translation](/images/courses/multilingual-04-basics.jpg)

*Basics in a German draft. The link reads `lab.test/de/course-catalogue/`; level, format, duration and pace are marked **Set in English**.*

![The Curriculum step of a translation](/images/courses/multilingual-05-curriculum.jpg)

*Curriculum in a translation: "Modules and lessons are added, moved and removed in English. Here you translate each module's name and description." Each lesson has **Translate into German**.*

## What learners see

- Learners see courses, lessons, module titles, questions and price labels in the language they browse the site in. Course pages, the course catalogue, certificate and profile pages follow the current language.
- A translation that is still a draft, or password-protected, is hidden; learners get the original instead.
- Enrolling, paying and finishing in any language counts toward the original course, so reports and the gradebook show one course.

## Troubleshooting

**The Courses screen shows "No language" on a course.**
The course has no language in WPML or Polylang. Set its language in the translation plugin ("Set this course's language in your translation plugin to translate it."), then reload the Courses screen.

**"The translation could not be added."**
RootWright LMS could not create the copy. Check that you can edit the original and that the language is active in your translation plugin, then try again.

**A language row says "These enrolments are not shared with the original".**
That translation already had enrolments of its own from before records were shared. They stay on the translation and do not merge into the original.

**RootWright LMS will not delete the original course.**
An original that translations and learners depend on cannot be deleted. Delete its translations first, or keep the original.

## Frequently asked questions

**Which translation plugins does RootWright LMS support?**
WPML and Polylang. With both active, RootWright LMS uses WPML. With neither, there is no Languages column and no translation menu.

**Do learners lose their progress when they change language?**
No. RootWright LMS stores enrolments, progress, grades and certificates on the original course, so every language shares one set of records.

**Can I set a different price per language?**
No. Prices, discounts and the store are set on the original course. A translation can rename each price option but not change the amount.

**Can another instructor translate my course?**
Under Polylang, a translation counts as the same course only when the same author wrote it. Under WPML, a translator's copy counts when they may edit the original. A copy that does not meet the rule is listed as a separate course.

**Is the fast lane available on a multilingual site?**
No. Settings → Performance keeps the fast lane off while a multilingual plugin is active.

## Related

- [The Courses screen](/courses/courses-screen)
- [Course builder](/courses/course-builder)
- [Course bundles](/commerce/course-bundles)
- [Performance settings](/settings/performance)
