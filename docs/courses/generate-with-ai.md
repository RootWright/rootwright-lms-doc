---
title: How to generate a course with AI in RootWright LMS
description: "Generate a draft course with AI in RootWright LMS Pro: describe what to teach, pick a size and build mode, add skills, and get an email when the draft is ready."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to generate a course with AI in RootWright LMS

To generate a course with AI in RootWright LMS Pro, go to **Teaching → Courses**, click **Generate**, describe what you want to teach, pick a size and click **Generate course**. You review the outline, then the AI writes a draft course. Nothing is published, and you get an email when the draft is ready.

::: pro
Generating a course needs RootWright LMS Pro and a connected AI provider. See [Connect your AI provider](/ai/connect-ai-provider). Each generation is billed by your provider.
:::

## Before you start

- AI must be switched on under **Settings → AI**, with a provider and API key saved.
- You need to be an administrator. Instructors can generate courses only when **Let instructors use AI** is on under **Settings → AI** (off by default), and their role keeps **Use AI tools**. Every request they make is paid for with the site's AI key (from the plugin code; not checked on the test site).

## Generate a course

::: steps
1. Go to **Teaching → Courses** and click **Generate** next to **Add a course**.
2. Under **What do you want to teach?**, describe the course. Cover who it's for, what they'll be able to do by the end, and what it should cover. The three checks under the box tick as your brief covers each one.
3. Or click a starter under **OR START FROM** (**Excel for small businesses**, **Beginner watercolour** or **GDPR for support teams**) to fill in an example brief.
4. Choose a **Size**: **Short** (9 lessons), **Standard** (20 lessons), **In-depth** (40 lessons) or **Custom**.
5. Choose how to **Build**: **Guided** or **Agent**. See below.
6. Optional: open **Style** to pick skills, add course instructions, set **Thinking**, and choose whether to **Make a cover image**.
7. Check the summary bar at the bottom, for example "5 × 4 · 20 lessons" and "Guided · Balanced thinking · a draft, nothing is published".
8. Click **Generate course**. In Agent mode the button reads **Start the agent**.
9. Review the outline when it is ready. Edit, reorder, add or remove anything, then approve it. The lessons are written after you approve.
:::

![The Generate with AI screen with a brief filled in](/images/courses/generate-01-brief.jpg)

*Generate with AI with the **Beginner watercolour** starter. All three checks under the brief are ticked. The **Blueprint** on the right shows the planned size and how the build runs.*

## Guided or Agent

| Build | How it runs |
|---|---|
| **Guided** (Recommended) | 1. **Outline**: plans the topics and lesson titles. 2. **You review it**: edit, reorder, add or remove anything, then approve. If the size does not suit the subject, the AI says so. 3. **Writes** the lessons: several are written at once, in parallel. 4. **Draft ready**: "We email you. You can close this tab." |
| **Agent** (Slower) | 1. **Outline**: drafts the topics and lessons from your brief. 2. **You review it**: edit, reorder, add or remove anything, then approve. 3. **Builds step by step**: one model call at a time. 4. **Reviews and fixes**: checks its own work and repairs gaps, keeping to the outline you approved. 5. **Draft ready**: you get an email. "Slower and usually more expensive than Guided: each step is a model call, and nothing runs in parallel." |

You can close the tab while the course is built.

## Style options

| Option | What it does |
|---|---|
| **Skills** | "Saved writing rules the AI follows." Pick one or more, filtered by **All**, **Yours** or **Shared with you**. **Manage skills** opens [AI skills](/ai/ai-skills), and **+ Create a skill** starts a new one. With none picked, "The AI writes in its default style." |
| **Course instructions** | Rules for this course only, such as tone and audience: "Just for this course. Not saved as a skill." |
| **Thinking** | **Fast**, **Balanced** (the default), **Thorough** or **Maximum**. More thinking writes better lessons, slower and at a higher cost. Bars show **Quality**, **Speed** and **Cost per lesson** for your choice. |
| **Make a cover image** | Sets an AI cover on the new course when it is built. It never replaces a cover you added. |

## What you get

- A **draft** course with topics and lessons. It is not published.
- Recall questions for each lesson. See [AI-written recall questions](/ai/post-lesson-questions).
- An email titled "Your course "…" is ready to review" when the draft is ready.

Review the draft in the course builder, then publish it when you are happy with it. To improve it further, use [AI audit and AI chat](/ai/ai-audit-and-chat).

## Troubleshooting

- **The generation stops, or says "The server stopped this run".** Your host ended a long background request. RootWright LMS retries on its own and keeps what it built. Click **Write the missing lessons** to finish. If it keeps happening, see [AI generation stops partway: host limits](/help/troubleshooting#ai-generation-stops-partway-host-limits).
- **"Budget reached".** This month's **Monthly token budget** is used up. Raise it under **Settings → Integrations → AI → Cost & load**, or wait for the new month.

## Related

- [Connect your AI provider](/ai/connect-ai-provider)
- [AI skills](/ai/ai-skills)
- [Add a course](/courses/add-a-course)
