---
title: How to accept instructor applications in RootWright LMS
description: "Let people apply to teach in RootWright LMS: add the application form shortcode to a page, then approve or decline applications from People → Applications."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to accept instructor applications in RootWright LMS

RootWright LMS can take applications from people who want to teach. Put the application form on a page, and review what arrives under **People → Applications**. Admins get an email when a new application comes in.

![The Applications inbox with nothing waiting](/images/students/applications-01-inbox.jpg)

*People → Applications. The list is on the left and the selected application opens on the right, with its answers, the applicant, and what approving does.*

## Put the form on a page

::: steps
1. Go to **People → Applications**.
2. Under **Where people apply**, click the copy icon next to the shortcode `[rootwright_lms_instructor_application]`.
3. Paste it on any page, for example a "Teach with us" page, and publish the page. The form only exists where it is placed.
4. Leave **Visitors without an account can apply** on to let anyone apply. Turn it off to accept applications from signed-in users only.
:::

Switch off **Accepting applications** at the top of the inbox to stop taking new ones.

## Review applications

::: steps
1. Go to **People → Applications**. The **Pending** tab lists new applications.
2. Click an application to open it.
3. To accept, click **Approve as instructor**. Click **Add a note** first to put a note in the approval email. Approving gives the existing account the instructor role on top of its WordPress role, and sends "Application approved".
4. To refuse, click **Decline…**, give a reason, and click **Decline and email** (the button ends with the applicant's first name). The applicant reads your reason in the email.
:::

Keyboard shortcuts: **J** and **K** move to the next and previous application, **A** approves and **D** declines.

The **Approved**, **Declined**, **Withdrawn** and **All** tabs list past applications. An applicant can withdraw their own application.

Applicants and admins are emailed at each step. Edit the emails under **Settings → Emails → Templates**, in the **Instructor applications** group.

## Related

- [Instructors](/students/instructors)
- [Approve course publish requests](/students/publish-requests)
- [Roles and permissions](/ai/roles-and-permissions)
