---
title: How to add a SCORM package to a course in RootWright LMS
description: "Upload a SCORM 1.2 or 2004 package from Storyline, Rise or iSpring as a lesson in RootWright LMS Pro, preview it, and set the package size limit and web address."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to add a SCORM package to a course in RootWright LMS

RootWright LMS Pro plays SCORM packages as lessons. Add a lesson of the type **SCORM package** to your course, upload the .zip you exported from Storyline, Rise, iSpring or a similar tool, and students take it inside the course player. Their progress and score are saved as they go.

::: pro
SCORM packages need RootWright LMS Pro.
:::

## Before you start

- Export your course as a **SCORM 1.2** or **SCORM 2004** package. It is a .zip file with an `imsmanifest.xml` at its root.
- Check its size. A package may hold up to 500 MB once unzipped, unless you change **Largest package** in settings. Your server's upload limit also applies to the zip itself.

## Add a SCORM lesson

::: steps
1. Open the course in the course builder and go to **Curriculum**.
2. In the lesson type dropdown next to **New lesson title — press Enter to create and open it**, choose **SCORM package**.
3. Type the lesson title and click **Create**. The lesson opens in the lesson builder.
4. Under the lesson content, click **Upload package** and choose your .zip.
5. Wait while it says "Checking and unpacking the package…". The lesson saves on its own.
:::

![A new SCORM lesson before upload](/images/courses/scorm-01-upload.jpg)

*The lesson builder on a new SCORM lesson: "Upload a SCORM 1.2 or 2004 package (.zip) exported from Storyline, Rise, iSpring or a similar tool."*

When the package is in, the card shows its title and a line such as "SCORM 1.2 · 3 kB · opens wheel.html · 2 parts". If the package sets a pass mark, the line includes it, for example "pass mark 70%".

![The SCORM lesson after upload](/images/courses/scorm-02-uploaded.jpg)

*"Colour mixing basics", a demo package with two parts. **Replace package**, **Preview** and **Remove** are under the line.*

The lesson's other settings work as for any lesson: who can open it, whether it is needed to move on, and how it is sold. See [Course builder](/courses/course-builder#the-lesson-builder).

## Preview, replace or remove

- **Preview** plays the package in the lesson builder. A badge reads "Preview: progress not saved". **Close preview** hides it.
- **Replace package** uploads a new .zip in place of the current one.
- **Remove** asks "Remove this SCORM package?" first. "Learners' saved attempts are kept, but the lesson has nothing to play until a new package is uploaded."

![The SCORM player in preview](/images/courses/scorm-03-preview.jpg)

*Preview of part 1 of 2. The menu at the top jumps to a part; **Next part** and **Previous** move through them.*

## The player

The player shows one part at a time, with "Part 1 of 2" and the part's status above it, a menu to go to any part, a full screen button, and **Previous** and **Next part** below, with the title of the part **Up next**.

For students, the steps below are from the plugin code. They were not walked on the test site, because the demo SCORM course is not published.

- Progress saves as they go. The badge says "Saves as you go", then "Your progress is saved".
- A student who comes back sees "You can carry on where you left off." with **Continue where you left off**.
- At the end, the player says "You passed this lesson", "You did not pass this time" or "You finished this lesson", with the **Score** when the package reports one. **Start again** begins a new attempt.
- In the course outline, a package with several parts lists them under the lesson, each marked **Completed**, **In progress**, **Not passed** or **Not started**.

## SCORM settings

Go to **Settings → Courses & lessons → SCORM packages**: "Courses exported from Storyline, Rise, iSpring and similar tools, played as lessons."

![The SCORM packages settings](/images/courses/scorm-04-settings.jpg)

*Settings → Courses & lessons → SCORM packages.*

| Setting | What it does | Default |
|---|---|---|
| **Largest package** | "The most a package may hold once unzipped." From 1 to 2048 MB. Your server's upload limit also applies to the zip itself. | 500 MB |
| **Package web address** | Recommended. A second address for this site, such as `https://scorm.example.com`, set up to reach the same WordPress. Packages then run there, where your visitors' logins never go, so a harmful package cannot act as them. Leave it empty to serve packages from this site. | Empty |

## FAQ

**Which SCORM versions work?**
SCORM 1.2 and SCORM 2004 packages, exported as a .zip.

**Do students lose their progress if I replace the package?**
Removing a package keeps learners' saved attempts. Upload the new package to give the lesson something to play again.

**Why set a separate package web address?**
A SCORM package runs its own scripts. Serving it from a second address keeps those scripts away from your visitors' logins.

**Can I preview without counting as a student?**
Yes. **Preview** in the lesson builder plays the package and does not save progress.

## Related

- [Course builder: modules and lessons](/courses/course-builder)
- [Lessons](/learning/lessons)
- [Courses & lessons settings](/settings/courses-and-lessons)
