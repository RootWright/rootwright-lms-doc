---
title: The Courses screen in RootWright LMS
description: "The RootWright LMS Courses screen: switch between grid and list views, filter by status, search, sort, filter by category, author, price or date, and act on one course or many."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# The Courses screen in RootWright LMS

The Courses screen lists every course on your site. In RootWright LMS, open it from **Teaching → Courses**. Use it to find a course, see its status, price and sales, start a new course, or publish, duplicate and delete courses one at a time or in bulk.

![The Courses screen in grid view, searched for Watercolor](/images/courses/courses-01-list.jpg)

*Teaching → Courses in grid view, with a search for "Watercolor". The count under the status menu reads "3 courses".*

## Parts of the screen

- **Heading and count.** The count shows published courses and the total, for example "271 published · 313 total".
- **Search courses.** Type part of a course title to narrow the list. Click the **×** to clear it.
- **Grid view** and **List view.** The two icons next to search switch between cards and a table. The screen remembers your choice.
- **Generate.** Opens the AI course generator (Pro). See [Generate a course with AI](/courses/generate-with-ai).
- **Add a course.** Opens the course builder on a new course. See [Add a course](/courses/add-a-course).
- **Status**, **Sort** and **Filter.** Described below.

## Status

The **Status** menu shows one group of courses at a time, with a count beside each:

| Status | Shows |
|---|---|
| **Published** | Courses visible in the catalog. Administrators see this one first. |
| **All** | Every course, whatever its status. |
| **Featured** | Courses with **Featured Course** turned on. |
| **Draft** | Courses saved but never published, such as a fresh copy from **Duplicate**. |
| **Unpublished** | New courses that are not published yet, and courses taken down after publishing. |
| **Scheduled** | Published courses set to open at a later date. |

## Sort and filter

**Sort** orders the list by **Date**, **Name**, **Price** or **Sales**, then **Ascending** or **Descending**. In list view you can also click the **Course**, **Price**, **Sales** or **Created** column heading.

**Filter** opens four fields under the toolbar: **Category**, **Author**, **Price** (**Any price**, **Free** or **Paid**) and **Published between**. **Reset** clears them. **Author** is shown to administrators.

![The Filter fields open](/images/courses/courses-04-filter.jpg)

*Filter adds Category, Author, Price and Published between above the list.*

When nothing matches, the screen says "No courses match". Click **Clear filters** to start again.

## The list view

![The Courses screen in list view](/images/courses/courses-02-list-view.jpg)

*List view at full width: Course, Status, Author, Price, Sales, Rating and Created.*

On a wide screen (1280 px and up), each row shows:

| Column | What it shows |
|---|---|
| **Course** | The thumbnail, title and category. A **Featured** badge appears before the category on featured courses. |
| **Status** | **Published**, **Draft**, **Unpublished**, **In review** or **Scheduled**. |
| **Author** | The instructors on the course. |
| **Price** | **Free**, the price, or a summary such as "From 12 × $76.00 monthly". A course with several prices shows a **2 prices** button that lists them, and a tag such as **Sale on 1 price**. |
| **Sales** | How many times the course was sold, or for a free course, how many students enrolled. |
| **Rating** | The average review rating, or a dash. |
| **Created** | The date the course was created. |

On narrower screens the columns adapt. Between 768 px and 1280 px, status, author and date move under the title, and **Rating** and **Created** are hidden. Below 768 px, each course becomes a stacked row: title, then a status line, then the price with a count that says what it counts, such as "Free · 3 enrolled" or "From 12 × $76.00 monthly · 0 sales".

![The list view on a narrow screen](/images/courses/courses-03-narrow.jpg)

*Below 768 px, each row says whether its count is enrolments or sales.*

### The Languages column

A **Languages** column appears only when WPML or Polylang is active on the site. It shows each course's language and its translations as short codes. Without a multilingual plugin, as on most sites, the column and the codes on the cards are not shown. The test site has no multilingual plugin active, so the screenshots here show no languages.

## Each course card

In grid view, each card shows the category, the course title, the instructors, the rating, the price, and the count: "1 enrolled" on a free course, "0 sales" on a paid one.

Click the **⋮** (**Course actions**) button on a card or row to edit, view, duplicate, publish or unpublish, or delete the course. See [Duplicate, draft or delete a course](/courses/duplicate-draft-delete).

## Act on several courses

Tick the box on each course, or **Select all on this page**. A bar appears with **Publish**, **Unpublish**, **Duplicate**, **Delete** and **Clear**. **Duplicate** and **Delete** show only if your role allows them.

## FAQ

**Why is the Languages column missing?**
It only appears when WPML or Polylang is active. RootWright LMS hides it on single-language sites.

**Why do I see only my own courses?**
Instructors see the courses they teach. Administrators see every course, and only they get the **Author** filter.

**What does the number under the price count?**
Sales on a paid course and enrolments on a free one. Narrow screens spell it out, for example "3 enrolled".

## Related

- [Add a course](/courses/add-a-course)
- [Duplicate, draft or delete a course](/courses/duplicate-draft-delete)
- [Course categories](/courses/categories) and [course tags](/courses/tags)
