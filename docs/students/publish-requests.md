---
title: How to approve course publish requests in RootWright LMS
description: "Review courses instructors submit for publishing in RootWright LMS: open People → Instructors → Publish requests, then publish the course or decline it with a reason."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to approve course publish requests in RootWright LMS

When publishing needs approval, an instructor's **Publish** button submits the course for review instead of putting it live. In RootWright LMS, the submitted courses wait under **People → Instructors → Publish requests**. Click **Publish** to make a course live, or **Decline** to send it back to the instructor as a draft with a reason.

![The Publish requests screen with one course waiting](/images/students/publish-requests-01.jpg)

*People → Instructors → Publish requests. Each row shows the course, who submitted it, how long it has waited, and any notes.*

## Before you start

- You need to be an administrator. Instructors can see their own requests, but cannot approve them.
- Approval must be required. Under **Settings → Courses & lessons → Publishing**, **Who can publish a course** is set to **Require admin approval**, the default. The other choice is **Instructors publish directly**. A single course can override the site setting.

## Publish a course

::: steps
1. Go to **People → Instructors** and click the **Publish requests** tab. The tab shows a count while courses are waiting.
2. Click the course title to open it in the course builder and check it.
3. Click **Publish** on its row.
4. Optional: write a **Note (optional)** for the instructor.
5. Click **Publish** in the **Publish course** dialog.
:::

![The Publish course dialog](/images/students/publish-requests-03-publish.jpg)

*"Watercolor Skies at Dusk goes live. Leave a note for the instructor if you want to."*

The course goes live and the instructor gets the **Course approved** email, with your note.

## Decline a course

::: steps
1. On **Publish requests**, click **Decline** on the course's row.
2. Under **Reason**, write what needs to change before the course can go live. The reason is required.
3. Click **Decline**.
:::

![The Decline publish request dialog](/images/students/publish-requests-02-decline.jpg)

*The course goes back to draft. The **Decline** button stays disabled until you write a reason.*

The instructor gets the **Course changes requested** email with your reason, and sees it in **Reviewer notes** on their own Publish requests screen.

## What the instructor sees

Instructors have a **Publish requests** page in their front-end dashboard. It lists their courses that are waiting on an administrator, or not yet submitted, with a **Status** of **Awaiting review** or **Not submitted**, your **Reviewer notes** and an **Open** button.

![The instructor's Publish requests page with nothing waiting](/images/students/publish-requests-04-instructor.jpg)

*The instructor's view, at `/dashboard/#/publish-requests`. With nothing waiting it reads "Nothing awaiting review."*

## Emails

| Email | Sent to | When |
|---|---|---|
| **Course submitted for review — admin notice** | Admins | An instructor submits a course. |
| **Course approved** | The instructor | You publish the course. |
| **Course changes requested** | The instructor | You decline the course. |

Edit them under **Settings → Emails → Templates**, in the **Course publishing** group.

## FAQ

**Where did Publish requests move?**
It is a tab on **People → Instructors**, next to **Instructors**. Its address is `#/publish-requests` in the admin app.

**Can an instructor approve their own course?**
No. The instructor's Publish requests page is read-only, because the author must not be the approver.

**What happens to a declined course?**
It goes back to draft. The instructor edits it and submits it again.

**Can one course skip approval?**
Yes. A course can override the site-wide **Who can publish a course** setting.

## Related

- [Instructors](/students/instructors)
- [Instructor applications](/students/instructor-applications)
- [Courses & lessons settings](/settings/courses-and-lessons)
- [Email settings](/settings/emails)
