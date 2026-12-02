---
title: Course settings and access in RootWright LMS
description: "Set a RootWright LMS course's price, instructors, open and close dates, enrollment cap and prerequisites, and turn on the Launch step's extras before you publish."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Course settings and access in RootWright LMS

Course settings control who can take a course, when, and at what price. In RootWright LMS they live in two places in the course builder: the **Price** and **Instructors** cards on **Basics**, and everything about joining and finishing the course on **Launch**.

## Price

The **Price** card on **Basics** appears after the first save. It starts on **Free**: "Students enrol for free. Choose Paid to add a price."

::: steps
1. On **Basics**, click **Paid** in the **Price** card. The **Price option** panel opens.
2. Optional: give the option a **Name**, for example "Regular price".
3. Enter the **Price**. "0 means this option is free." Add a **Sale price** if you want one.
4. Under **How they pay**, choose **Once** ("One payment for access") or **Subscription** ("Billed again and again").
5. Set the **Access length**, for example **Lifetime**.
6. Click **Done**. The top of the panel shows what students will see, for example "One-time · lifetime access".
:::

![The Price option panel](/images/courses/course-settings-01-pricing.jpg)

*Basics → Price → Paid. **More options** holds an enrolment fee.*

Click **Add a price option** to offer more than one price, for example a one-time price and a monthly plan. **Remove this option** deletes the one you are editing.

Under the prices:

- **Discount.** Pick a discount for this course, such as **First Time Buyer**, or **+ New discount** to create one. See [Discounts](/commerce/discounts).
- **Store.** Shows whether the course is linked to a store product. **Manage** opens the link. See [FluentCart](/integrations/fluentcart).

::: pro
Paid prices are charged through Stripe or PayPal, or through a connected store. See [Payment gateways](/commerce/payment-gateways).
:::

## Instructors

![The Instructors card on Basics](/images/courses/course-settings-02-instructors.jpg)

*The **Instructors** card lists the **Lead Instructor**. The adjust icon opens their permissions on this course.*

- The person who created the course is the **Lead Instructor**.
- **Add Instructor** adds a co-teacher from existing accounts.

For roles, commission and per-course permissions, see [Add co-instructors to a course](/courses/course-team).

## The Launch step

**Launch** is the last step of the builder. It has two lists:

- **Before you publish**: rows that open in place, one at a time.
- **Optional extras**: rows that open a side panel. Extras that are either on or off have a switch, and a gear icon for their settings.

![The Launch step](/images/courses/course-settings-03-launch.jpg)

*Launch on a course with RootWright LMS Pro. **How lessons open** and **Seat packs** come from Pro.*

| Row | What it sets | Plan | More |
|---|---|---|---|
| **Who can join, and when** | Dates, enrollment cap, pausing, hiding, prerequisites. | Free | Below |
| **How lessons open** | The drip schedule. | Pro | [Drip course content](/courses/drip-schedule) |
| **Seat packs** | Several seats sold to one buyer. | Pro | [Seat packs](/courses/seat-packs) |
| **Certificate** | Who earns a certificate. | Free | [Certificates](/certificates/certificate-studio) |
| **Pass rules** | Pass to complete, quick checks. | Free | [Learning options](/courses/course-details-options#pass-rules) |
| **Gradebook** | Whether students see their own grades. | Pro | [Gradebook and grading](/courses/gradebook-and-grading) |
| **Grading** | How the course percentage is worked out. | Pro | [Gradebook and grading](/courses/gradebook-and-grading) |
| **Q&A** | Student questions on the course. | Pro | [Course Q&A](/community/qa) |
| **CRM** | FluentCRM lists and tags. | Pro | [FluentCRM](/integrations/fluentcrm) |
| **Learning path** | Skills and the order they open in. | Free | [Mastery gating](/quizzes/mastery-gating) |
| **Mock exams** | Practice exams from the course's questions. | Pro | [Mock exams](/quizzes/mock-exams) |
| **Recall** | Daily recall for this course. | Free | [Learning options](/courses/course-details-options#recall) |
| **Telegram group** | A Telegram group or channel for learners. | Pro | [Learning options](/courses/course-details-options#telegram-group-or-channel) |

Three Pro tools open as full pages instead of rows. The **Ask AI** button at the bottom right offers **Audit this course** and **Open AI workspace**, which open [AI audit and AI chat](/ai/ai-audit-and-chat). **Insights → Open reports** on **Basics** opens the course's [retention reports](/learning/retention-reports) once there is enough learner data.

## Who can join, and when

Click **Who can join, and when** on **Launch** to open it. Its summary line reads, for example, "Opens when published · no seat limit".

![Who can join, and when, opened](/images/courses/course-settings-04-who-can-join.jpg)

*Launch → Who can join, and when.*

| Setting | What it does |
|---|---|
| **Opens to students** | "Leave empty to open the moment it is published. Until it opens, nobody can enroll or start it." |
| **Closes to new students** | "Leave empty to keep enrollment open." After this time nobody new can enroll, and students already in the course keep their access. |
| **Maximum enrollments** | Caps the number of students. "Leave empty for unlimited." The line under it says how many are enrolled so far. |
| **Pause enrolment** | "Nobody can join or buy this course while this is on, free or paid." |
| **Hide from catalogue** | The course stays published and keeps its link, but stops appearing in course listings. |
| **Courses to finish first** | Prerequisites. See [Course prerequisites](/courses/prerequisites). |

## Launch check

The **Launch check** button at the top of **Launch** shows how many things are left to look at, for example "Launch check · 1 to look at". Click it to see the list.

![The Launch check](/images/courses/course-settings-05-launch-check.jpg)

*The Launch check: a title, lessons and a description are there; a card image is missing, with **Fix** to add one.*

Under **Someone who joins today**, it says what a new student gets, for example "Joins for free", "Can start straight away" and "4 lessons to work through". **View the course page** opens the public page.

## Save your changes

Launch settings save with the course. Click **Update** (or **Publish**) at the top. While you have unsaved changes, the top bar shows a count such as "1 change not live yet".

## FAQ

**Where did Pricing & Access go?**
The price is on **Basics**. Dates, the enrollment cap and prerequisites are under **Who can join, and when** on **Launch**.

**What is the difference between Pause enrolment and Hide from catalogue?**
**Pause enrolment** stops anyone joining or buying. **Hide from catalogue** only removes the course from listings; people with the link can still join.

**Do current students lose access when the course closes?**
No. **Closes to new students** stops new enrollments only.

## Related

- [Add a course](/courses/add-a-course)
- [Course prerequisites](/courses/prerequisites)
- [Add co-instructors to a course](/courses/course-team)
