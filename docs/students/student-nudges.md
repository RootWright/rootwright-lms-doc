---
title: How to nudge students who have stopped studying in RootWright LMS
description: "Send a one-click course reminder in RootWright LMS Pro from a student profile, the Students list or the dashboard, and find students at risk under People › At risk."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to nudge students who have stopped studying in RootWright LMS

A nudge is a one-click reminder email to a student about the courses they have not finished. In RootWright LMS Pro, click **Nudge** on a student's profile, in the **⋯** menu of a row on **People → Students**, in the bulk actions bar, or on the at-risk line of the dashboard. Each student gets at most one nudge a day.

::: pro
Student nudges are part of RootWright LMS Pro. The **At risk** view under **People → Students** is in the free plugin.
:::

![The Nudge button on a student profile](/images/students/student-nudges-01-profile.jpg)

*People → Students → a student. **Nudge** sits next to **Email** in the profile header.*

## Nudge one student

::: steps
1. Go to **People → Students** and click the student's name.
2. Click **Nudge** in the profile header.
3. Read the message in the top right corner. **Nudge on its way** means the email was sent.
:::

You can also nudge from the list: click **⋯** at the end of the student's row and choose **Nudge**.

![The row menu on the Students list with Nudge](/images/students/student-nudges-02-row-menu.jpg)

*The row menu has **View profile**, **Deactivate** and **Nudge**.*

## Nudge several students at once

::: steps
1. On **People → Students**, tick the students to remind.
2. Click **Nudge** in the bulk actions bar.
:::

The bar nudges up to 100 students at a time. The message reads, for example, "Nudged 3 students", and says how many were skipped.

## Find students at risk

A student is at risk when they are still enrolled in an unfinished course and have done nothing for a number of days. The default is 14 days.

::: steps
1. Go to **People → Students**.
2. Click the **At risk** tab. The number next to it is how many students are at risk now.
:::

![The At risk tab on the Students screen](/images/students/student-nudges-03-at-risk.jpg)

*People → Students → At risk. A student at risk also shows an **At risk** badge in the list.*

Change the number of days under **Settings → Students**, in **At risk after**. The same rule drives the dashboard's at-risk line.

## Nudge everyone at risk from the dashboard

The **Learning** card on the dashboard shows a line such as "2 students at risk · still enrolled, inactive 14+ days". **People › At risk** opens the list. The bell at the end of the line nudges everyone on it.

![The at-risk line on the dashboard with the Nudge bell](/images/students/student-nudges-05-dashboard.jpg)

*Dashboard → Learning. Hover the bell to see **Nudge**.*

::: steps
1. Go to **Dashboard** and find the at-risk line in the **Learning** card.
2. Click the bell.
3. The dialog asks, for example, "Nudge all 2 students at risk?". Click **Send nudges**.
:::

![The confirm dialog before nudging every student at risk](/images/students/student-nudges-06-confirm.jpg)

*Each student gets one email about their unfinished courses. Anyone nudged in the last day is skipped.*

These nudges go out from a background job, so the message reads "Nudges are on their way" rather than a count.

## The "Students who need a nudge" card

When the overnight AI progress check is on, the dashboard also shows a **Students who need a nudge** card with up to five students. Each student shows:

- A word for how worried to be: **High risk** or **Watch**. Hover it to see the score out of 100.
- The course, and every reason that added to the score.
- A **Nudge** button.

Click **How is this worked out?** to read the rule. Every night RootWright LMS checks each enrolment for three warning signs and adds up points:

| Sign | Points |
|---|---|
| Days away: after a week without opening the course | Up to 50 |
| Behind pace: less progress than the time they have had suggests | Up to 35 |
| Failed quizzes or assignments in the last 14 days | Up to 20 |

**High risk** is 60 or more. **Watch** is 30 to 59. Students with the same score are listed longest away first.

This card was not shown on the test site, because the AI progress check was off. The wording above is from the plugin code.

## What the student receives

The nudge uses the **Student nudge** email, in the **Progress & completion** group under **Settings → Emails → Templates**. Its subject is "Your courses are waiting for you". It names up to three of the student's unfinished courses and has a **Continue learning** button. Keep the <code v-pre>{{nudge.url}}</code> placeholder in the message if you edit it.

## Who can nudge

- Admins can nudge any student about any published course.
- Instructors can nudge only students they can see, and only about courses they teach.

Unpublished or deleted courses are never named in a nudge.

## Troubleshooting

**"Nobody was nudged" with "1 has no unfinished course to nudge about."** The student has finished every course, or their unfinished courses are not published. On the test site this happened for a student whose only course was not published.

![The Nobody was nudged message on a student profile](/images/students/student-nudges-04-sent.jpg)

*The message when there is nothing to remind the student about.*

Other messages, from the plugin code:

- **"1 was nudged in the last day already."** Wait a day before nudging that student again.
- **"Nudges cannot be sent: the Student nudge email is switched off in Settings → Emails."** Turn the template back on.
- **"That is a lot of nudges. Try again in a while."** One person can press **Nudge** up to 60 times an hour.
- **"Background jobs are not running on this site, so a nudge to everyone cannot be sent."** The dashboard bell needs WordPress background jobs. Nudge students one by one instead.

## FAQ

**Can a student be nudged twice in a day?**
No. A student nudged in the last 24 hours is skipped, whoever pressed the button.

**Does a nudge go to students who finished every course?**
No. A nudge only goes out when the student has an active, unfinished, published course.

**Can I change the reminder text?**
Yes. Edit the **Student nudge** template under **Settings → Emails → Templates**.

**Where do I set how long before a student counts as at risk?**
Under **Settings → Students → At risk after**. The default is 14 days.

## Related

- [Student profile and progress](/students/student-progress)
- [Import and enroll students in bulk](/students/groups)
- [Email settings](/settings/emails)
- [Students settings](/settings/students)
