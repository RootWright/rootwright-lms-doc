---
title: Courses & lessons settings in RootWright LMS
description: "Site-wide course settings in RootWright LMS: who can publish, review and comment moderation, enrolment redirects, renewal reminders, catalogue, file limits and SCORM packages."
plan: Free
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Courses & lessons settings in RootWright LMS

**Settings → Courses & lessons** in RootWright LMS holds the site-wide rules for publishing, reviews, enrolment, the catalogue, course files and SCORM packages. It has six sections: **Publishing**, **Reviews & comments**, **Enrolment**, **Catalogue**, **Files** and **SCORM packages**.

## Publishing

Who can put a course live, and take it down again.

| Setting | Options | What it does |
|---|---|---|
| **Who can publish a course** | **Require admin approval**, **Instructors publish directly** | With approval required, an instructor's **Publish** submits the course to [Publish requests](/students/instructors#publish-requests). It goes live once an administrator approves it. Individual courses can override this. |
| **Creators can unpublish their courses** | On or off | Applies to the instructor who submitted the course. Off: only an administrator can take it off the catalogue. |
| **Creators can delete their courses** | On or off | Deleting removes the course with its enrolments and student progress, so this is off until you turn it on. |

![The Publishing section](/images/settings/courses-lessons-04-publishing.jpg)

*Settings → Courses & lessons → Publishing.*

## Reviews & comments

| Setting | Options |
|---|---|
| **Student review approval** | **Hold for moderation** or **Publish immediately**. See [Course reviews](/community/reviews). |
| **Lesson comments** | **Hold for approval**, **Publish immediately** or **Turn lesson comments off**. See [Lesson comments](/community/lesson-comments). |

## Enrolment

What happens once a student is in, and before their access runs out.

![The Enrolment section](/images/settings/courses-lessons-03-enrolment.jpg)

*Settings → Courses & lessons → Enrolment.*

| Setting | Options or format | What it does |
|---|---|---|
| **After enrolling in a free course** | **Stay on the course page**, **Start learning**, **Go to the dashboard** | Where a student goes once they enroll. |
| **After a successful purchase** | Same three options | Where a buyer goes once their payment goes through. A bundle always goes to the dashboard. |
| **Renewal reminders: days before** | Comma-separated days, for example `7,1,0` | Days before access ends. 0 is the day it ends. For subscription and payment-plan options sold through WooCommerce or Easy Digital Downloads, which students renew by hand. |
| **Renewal reminders: days after** | Comma-separated days, for example `3` | Days after access ends. Leave empty to send none. |

## Catalogue

| Setting | Example | What it does |
|---|---|---|
| **Thumbnail size** | 480 × 270 | Pixel dimensions used for course and category cards. |
| **Courses per page** | 12 | Inside category pages and search results. |

## Files

What course and lesson files may weigh. Other uploads use the defaults under [Quizzes & assessments](/settings/quizzes-and-assessments).

![The Files section](/images/settings/courses-lessons-02-files.jpg)

*Settings → Courses & lessons → Files. The help text shows your server's own limit, here 250 MB.*

| Setting | Example | What it does |
|---|---|---|
| **Course file size limit** | 25 MB | Applies to course cover images and downloadable assets, not the intro video, which only PHP's limit governs. 0 removes the plugin's own cap. |
| **Lesson attachment size limit** | 25 MB | Per file, across all lesson attachments. 0 removes the plugin's own cap. |
| **Max files per lesson** | 5 | How many attachments a single lesson can hold. |

The help text under each size limit shows the most your server accepts per upload, whatever the setting says.

## SCORM packages

Courses exported from Storyline, Rise, iSpring and similar tools, played as lessons. To add a package to a course, see [SCORM packages](/courses/scorm).

![The SCORM packages section](/images/settings/courses-lessons-05-scorm.jpg)

*Settings → Courses & lessons → SCORM packages.*

| Setting | Example | What it does |
|---|---|---|
| **Largest package** | 500 MB | The most a package may hold once unzipped. Your server's upload limit also applies to the zip itself. |
| **Package web address** | `https://scorm.example.com` | Recommended. A second address for this site, set up to reach the same WordPress. Packages then run there, where your visitors' logins never go, so a harmful package cannot act as them. Leave it empty to serve packages from this site. |

::: tip Use a separate address for packages
A SCORM package is someone else's HTML and JavaScript. Served from a second address, it cannot read your visitors' sign-in cookies.
:::

## Related

- [Course settings and access](/courses/course-settings) for per-course settings.
- [Settings overview](/settings/overview)
