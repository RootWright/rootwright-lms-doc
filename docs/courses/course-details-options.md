---
title: Course page lists and learning options in RootWright LMS
description: "Fill the four course page lists, feature a course, and set pass rules, recall and a Telegram group for a RootWright LMS course in the course builder."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Course page lists and learning options in RootWright LMS

Besides the title and description, a RootWright LMS course has optional lists for its course page and a few learning options. The lists are under **On the course page** on the **Basics** step. The learning options are **Pass rules**, **Recall** and **Telegram group** under **Optional extras** on the **Launch** step. Click **Update** (or **Publish**) at the top to keep your changes, unless an option says it is saved as soon as you change it.

For the main fields, such as the title, description, category and level, see [Add a course](/courses/add-a-course).

## On the course page

Click **On the course page** at the bottom of **Basics** to open it. The heading counts how many lists you have filled, for example "0 of 4 lists filled". Write one item per line.

![On the course page opened on Basics](/images/courses/course-details-01-marketing.jpg)

*Basics → On the course page. Each box takes one item per line.*

| List | What to write |
|---|---|
| **What will I learn?** | One outcome per line: what students can do by the end. |
| **Material includes** | One item per line, such as worksheets or videos. |
| **Requirements** | One requirement per line: what students need before they start. |
| **Targeted audience** | Who the course is for. |

## Listing options

| Option | Where | What it does |
|---|---|---|
| **Featured Course** | Basics → **Where it shows** | "Promoted in listings". The course also shows under **Featured** on the Courses screen. |
| **Pause enrolment** | Launch → **Who can join, and when** | Nobody can join or buy the course while it is on. |
| **Hide from catalogue** | Launch → **Who can join, and when** | The course stays published and keeps its link, but leaves course listings. |

See [Course settings and access](/courses/course-settings#who-can-join-and-when) for the joining options.

## Pass rules

**Pass rules** decides "What learners must answer or pass before a lesson counts as done." The switch on its row turns **Pass to complete** on or off. Click the gear icon for both options.

| Option | What it does | Default |
|---|---|---|
| **Answer quick checks to read on** | The rest of a lesson stays hidden until its quick check is answered. Any answer counts, right or wrong. | Off |
| **Pass to complete** | A lesson with a quiz or quick checks is complete only when the learner passes. A **Score needed** field appears (default 70%). It replaces each quiz's own pass mark in this course. | Off |

When pass rules are on, the row says so, for example "Pass 70% to complete · quick checks to read on".

## Recall

**Recall** brings "what learners met in this course back in their daily recall, so it sticks." The switch on its row turns recall on or off for the course. It is on by default, and the row reads "On · comes back in daily recall". Click the gear icon for the other options.

![The Recall panel](/images/courses/course-details-02-learning.jpg)

*Launch → Recall.*

| Option | What it does | Default | Plan |
|---|---|---|---|
| **Recall** | What learners meet in this course comes back in their daily recall. Turn it off for a course that is not meant to be memorised. See [Daily recall](/learning/daily-recall). | On | Free |
| **Ask learners how sure they are** | Shows **Guessing**, **Fairly sure** or **Certain** beside questions in this course's lessons, quizzes, recall and challenges. Optional for the learner. The **Confidently wrong** report is made from it. Saved as soon as you change it. | On | Pro |
| **Retention target** | How much of this course a learner should still remember when a recall item comes back, from 80% to 95%. Lower means fewer recalls; higher means more. Applies to items answered from now on. Saved as soon as you change it. | 90% | Pro |
| **Fit the schedule to this course's learners** | Each month the recall schedule is checked against this course's own answers, and adjusted only if that predicts them better. Off keeps the standard schedule. Saved as soon as you change it. | On | Pro |

A note under the options says which schedule the course uses. The schedule is only fitted once learners have given 5000 recall answers in the course within three months.

## Telegram group or channel

::: pro
Telegram groups need RootWright LMS Pro and a Telegram bot connected under **Settings → Today & recall → Telegram**.
:::

You can link a Telegram group or channel of your own to a course, for its learners only. In a group, learners talk together. In a channel, only admins post. Telegram does not let a bot create one, so you pick or create it in Telegram, and the site's bot joins it as an admin. "The site's bot lets them in when they enrol and out when they leave."

Until a bot is connected, the panel says "This site has no Telegram bot yet." To connect one, go to **Settings → Today & recall → Telegram**, create a bot with @BotFather in Telegram, paste its **Bot token**, and click **Connect bot**.

The steps below are from the plugin code. They were not walked on lab.test, because no Telegram bot is connected there.

::: steps
1. On **Launch**, under **Optional extras**, click the gear icon on **Telegram group**.
2. Click **Connect a group** or **Connect a channel**.
3. For a group: pick or create the group in Telegram and add the bot. The link works once, for 10 minutes.
4. For a channel: first connect your own Telegram by opening the bot and pressing **Start**. Then pick your channel in Telegram and add the bot as an admin within 10 minutes.
:::

The panel then says "Linked to *name*. Enrolled learners can ask to join from the course page." Enrolled learners see **Join the course group** or **Join the course channel** on the course page.

To unlink, click **Disconnect group** or **Disconnect channel**, then **Yes, disconnect**. The bot leaves and the course forgets the group. The people in it stay, because it is your group.

## FAQ

**Where did the Marketing details, Listing and sales and Learning groups go?**
The course page lists are under **On the course page** on **Basics**. **Featured Course** is in **Where it shows**. Pausing and hiding are under **Who can join, and when** on **Launch**. Pass rules, recall and Telegram are **Optional extras** on **Launch**.

**Does Pass to complete change my quizzes?**
It replaces each quiz's own pass mark, in this course only, with the **Score needed** you set.

**Can I turn recall off for one course?**
Yes. Turn off the switch on the **Recall** row and click **Update**.

## Related

- [Add a course](/courses/add-a-course)
- [Course settings and access](/courses/course-settings)
- [Daily recall](/learning/daily-recall)
