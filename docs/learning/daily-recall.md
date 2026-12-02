---
title: How daily recall works in RootWright LMS
description: "Set up daily recall in RootWright LMS: turn on Today, set how many recall items learners get a day, add recall prompts to lessons, and see the learner's short day, study days and rating buttons."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How daily recall works in RootWright LMS

Daily recall helps learners remember what they studied. In RootWright LMS each learner gets a short **Today** session every day: the recall items that are due, then their next lesson. Each item comes back on a schedule that follows how well the learner remembered it last time.

You set it up in **Settings → Learning → Today & recall**, and you add the prompts to recall in each lesson.

## Turn the Today view on or off

::: steps
1. Go to **Settings → Learning → Today & recall**.
2. In the **Today** section, switch **Today view** on or off.
3. Under **Opens first**, choose what a learner sees when they open their dashboard, until they choose for themselves: **Today** or **Browse (the course overview)**.
:::

![The Today & recall settings with the Today view switched on](/images/learning/daily-recall-01-today-settings.jpg)

*Settings → Learning → Today & recall → Today. "Off removes Today for every learner. Courses and lessons are not affected."*

## Set how much learners recall

Open the **Recall** section. These settings apply to every learner.

| Setting | Default | What it does |
|---|---|---|
| **Show memory strength** | On | Shows learners a 0 to 100 score for how well they remember a course. Hiding it does not change what is scheduled. |
| **Most recall items a day** | 50 | Per learner, in the session Today builds. The rest waits; nothing is dropped. A learner who chooses to keep going can do more. |
| **Most new items a day** | 15 | How many never-answered items a learner meets in one day. A learner can choose fewer. |
| **Keep recall answers for** | 24 | Months. Older answers are deleted, and each learner's schedule is kept. 0 keeps every answer. |

![The Recall settings](/images/learning/daily-recall-02-recall-settings.jpg)

*Settings → Learning → Today & recall → Recall.*

## Turn on reminders (Pro)

Open the **Reminders** section. **Daily recall reminders** offers learners an email: one a day, at the time they choose, on days they have something due to recall. Each learner turns their own on and picks the time, on Today's first visit or in their settings. Off, no learner is offered a reminder and none is sent.

To change the message, edit **Learning reminders** under **Settings → Communication → Emails**.

![The Reminders settings](/images/learning/daily-recall-03-reminders.jpg)

*Settings → Learning → Today & recall → Reminders.*

## Connect Telegram (Pro)

Telegram sends learners their recall reminders in a Telegram chat, where they can answer them. You create the bot yourself.

::: steps
1. In Telegram, talk to **@BotFather** and send `/newbot`.
2. Follow the steps and copy the token BotFather gives you.
3. In RootWright LMS, open **Settings → Learning → Today & recall → Telegram**.
4. Paste the token into **Bot token** and click **Connect bot**.
:::

The token is checked with Telegram, the bot is pointed at your site, and the token is then kept encrypted. It is never shown again. Each learner connects their own chat from their study settings.

![The Telegram settings](/images/learning/daily-recall-04-telegram.jpg)

*Settings → Learning → Today & recall → Telegram. The token in this screenshot is hidden.*

The same settings page also holds **Testing out** (see [Mastery gating](/quizzes/mastery-gating)) and, in Pro, **Study plans** (see [Study plans](/learning/study-plan)).

## Add recall items to a lesson

Recall items are a prompt and its answer. Learners see them in Today when they are due.

::: steps
1. Open the lesson in the lesson builder. Save a new lesson once first.
2. Scroll to **Recall**, or click **Recall** under **On this page**.
3. Click **Add prompt**.
4. Enter the **Prompt** (a question to ask again later) and the **Answer** (what a learner should remember).
5. Click **Save**.
:::

With Pro, **Import CSV** adds many prompts at once: two columns, prompt and answer, up to 500 rows.

![The Recall section of the lesson builder with two prompts](/images/learning/daily-recall-05-recall-items.jpg)

*Lesson builder → Recall, "2 prompts · asked again later so learners remember". Each prompt has an edit and a remove icon.*

Removing a prompt asks **Remove this recall item?** first. Learners stop being asked it, and what they already answered is kept.

Quiz questions with **Also ask in recall** ticked and the student's own questions also come back in Today. See [Question types](/quizzes/question-types) and [My recall questions](/learning/my-recall-questions).

## What learners see in Today

The first time a learner opens **Today**, it asks **How long do you want to study each day?** They pick 5, 10, 15, 20 or 30 minutes and can switch on a **Daily recall reminder** email. **Start** builds the session. **Skip** leaves the goal for later.

![The Today goal picker a learner sees on first visit](/images/learning/daily-recall-06-goal.jpg)

*Today, first visit. "You can change it later in Settings."*

Today then shows one item at a time. The ring at the top right counts finished items, for example "0/2". For a recall item, the learner clicks **Show answer**, then answers **How well did you remember it?** with one of four buttons:

| Button | Hint shown on hover |
|---|---|
| **Forgot it** | It comes back in a few minutes |
| **Took effort** | It comes back soon |
| **Remembered** | It comes back later |
| **Knew it instantly** | It comes back much later |

A question the learner wrote shows as **Your question**.

![A recall card in Today with its answer shown and the four rating buttons](/images/learning/daily-recall-07-today-session.jpg)

*A recall card after **Show answer**. **Browse courses instead** leaves Today for the course list.*

### A 5-minute short day

When the session holds more than one item and would take longer than five minutes, Today offers **Short on time? Do 5 minutes**. It keeps recall first and fits the day into five minutes: "Five minutes it is. The rest waits for another day." Recall stays due and the next lesson stays next. Finishing what is kept finishes the session and counts the day. The lab account did not have enough waiting to show the link, so this is from the plugin code (`ui/Student/Components/Today/shortDay.js`).

### Study days and the streak

In their dashboard **Settings → Study**, a learner sets **Daily goal**, **Open on**, **Days I study** and **Time zone**, then clicks **Save study settings**. "A day you don't study on never breaks your streak." Only a missed study day counts against the streak. The study day and the streak turn over at midnight in the learner's time zone.

![The learner's Study settings with Days I study](/images/learning/daily-recall-08-study-settings.jpg)

*Dashboard → Settings → Study. All seven days are ticked by default.*

## Related

- [Lessons](/learning/lessons)
- [My recall questions](/learning/my-recall-questions)
- [Video questions](/learning/video-questions)
- [Retention reports](/learning/retention-reports)
- [Settings overview](/settings/overview)
