---
title: The course page students see in RootWright LMS
description: "What visitors and students see on a RootWright LMS course page: the course header, About this course, the curriculum, and the price box with Log in to Enroll or Continue Learning."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# The course page students see in RootWright LMS

Each published course in RootWright LMS has a public course page at `/course-catalogue/` followed by the course slug, for example `/course-catalogue/intro-to-watercolor-painting/`. Visitors use it to decide whether to enroll, and enrolled students use it to get back into the course.

![The public course page for a visitor](/images/courses/course-page-01-public.jpg)

*The course page of a free course, seen by a visitor who is not logged in. The price box offers **Log in to Enroll**.*

The screenshots use the block theme on the test site. Fonts and colours follow your theme, and you can change the layout for every course at once. See [Course page layout](/courses/course-page-layout).

## What the page shows

- **Breadcrumbs** back to the home page and the course list.
- The **level** (for example "Beginner"), the **title** and the **short description**.
- The **instructor**, the **lesson count** and the **duration** in a row under the description.
- **About this course**: the course description.
- **Curriculum**: the count of topics and lessons, for example "2 topics · 4 lessons", then each module. Open a module to see its lessons and each lesson's type.
- A **price box** with the price (for example **Free**), the enroll button, and the **Lessons**, **Duration**, **Level**, **Certificate**, **Last updated** and **Format** of the course.
- **Your instructor**: the course's instructor.

The lists you fill under **On the course page** in the course builder also appear here. See [Course page lists and learning options](/courses/course-details-options).

## The enroll button

What the button says depends on who is looking:

| Visitor | Button |
|---|---|
| Not logged in | **Log in to Enroll** |
| Logged in, enrolled | **Continue Learning**, which opens the course player |
| An instructor of the course | No button. The box says "You are an instructor for this course." |

![The course page for an enrolled student](/images/courses/course-page-02-enrolled.jpg)

*The same page for Maya Chen, who is enrolled. The price box shows **Continue Learning**.*

The player shows the course outline, progress and each lesson's content. See [What students see](/students/student-experience).

## FAQ

**Why does a visitor see "Log in to Enroll" on a free course?**
Enrolling needs an account, so visitors log in first. Free courses then enroll them without payment.

**Can I change the order of the sections?**
Yes, for every course at once. Edit the **Single Course** template. See [Course page layout](/courses/course-page-layout).

## Related

- [Course settings and access](/courses/course-settings) controls the price and schedule.
- [Enroll students](/students/enroll-students)
- [Course page layout](/courses/course-page-layout)
