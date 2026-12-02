---
title: How to add instructors and review publish requests in RootWright LMS
description: "Add instructors in RootWright LMS from an existing account, a new account or a CSV file, see their workload, and approve courses they submit for publishing."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to add instructors and review publish requests in RootWright LMS

In RootWright LMS, the **Instructors** screen lists who teaches at your school and how much each of them has on right now. Add instructors under **People → Instructors**. When publishing needs approval, their courses wait for you on the **Publish requests** tab.

![The Instructors screen](/images/students/instructors-01-list.jpg)

*People → Instructors in grid view. A banner such as "6 people applied to teach" links to the applications with **Review**.*

## Add an instructor

::: steps
1. Go to **People → Instructors** and click **Add instructor**. The **Add people** drawer opens with **Instructor** selected.
2. Choose how to add them:
   - **Existing WordPress user**: search by name, email or username.
   - **New account**: enter **Email**, **First name** and **Last name**. RootWright LMS creates their WordPress login.
   - **Import CSV**: upload a `.csv` file, one person per row, up to 2,000 rows.
3. Leave **Send welcome email** on to send the "Welcome — new instructor" email. **Edit template** opens it.
4. Click the add button. It shows how many instructors will be added, for example **Add 1 instructor**.
:::

![The Add people drawer with Instructor selected](/images/students/instructors-02-add.jpg)

*The **Add people** drawer. Switch **Add as** to **Student** to add students instead.*

## The instructor list

- **Search by name or email** finds an instructor.
- The count reads, for example, "3 instructors · 2 active".
- **+ Status** and **+ Course** filter the list. The sort menu starts on **Most to grade**. The two icons switch between list and grid views.
- Each instructor shows **Courses**, **Students** (with new ones), **To grade** (with the oldest waiting), **Rating**, **Commission** and **Last active**. **To grade** counts submissions waiting on their courses. **Students** counts everyone enrolled on a course they teach, in any role.
- A line such as "2 submissions waiting" has a **Grade** link. **View profile**, **Message** and **⋯** sit at the bottom of each card.

## Instructor emails

Every instructor on a course hears about their students by email:

- **New enrollment — instructor notice**: a student enrolled in their course. Subject: <code v-pre>{{student.name}} enrolled in {{course.title}}</code>. On by default.
- **Course completed — instructor notice**: a student finished their course. On by default.

Both go to every instructor on the course, co-instructors included. Turn them off or edit them under **Settings → Emails → Templates**.

## Publish requests

When **Who can publish a course** is set to **Require admin approval** under **Settings → Courses & lessons → Publishing**, an instructor's **Publish** submits the course instead. It then waits on the **Publish requests** tab next to **Instructors**. See [Approve course publish requests](/students/publish-requests).

## Related

- [Approve course publish requests](/students/publish-requests)
- [Instructor applications](/students/instructor-applications)
- [Roles and permissions](/ai/roles-and-permissions)
- [Courses & lessons settings](/settings/courses-and-lessons)
- [Co-instructors and course team](/courses/course-team)
