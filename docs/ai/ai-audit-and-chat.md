---
title: Improve a course with AI audit and AI chat in RootWright LMS
description: "Use AI audit and AI chat in the RootWright LMS Pro course builder: free structural checks, an AI outline audit, Fix with AI, bulk jobs, and chat-based edits."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Improve a course with AI audit and AI chat in RootWright LMS

RootWright LMS Pro has two AI tools in the course builder. **AI audit** checks a course and fixes what it finds, one finding at a time or in bulk. **AI chat** talks small edits through with you. Neither deletes or publishes anything.

::: pro
AI audit and AI chat are part of RootWright LMS Pro. Both need an AI provider connected under **Settings → AI**. See [Connect your AI provider](/ai/connect-ai-provider). Instructors see them only while **Let instructors use AI** is on and their role has **Use AI tools**. See [Roles and permissions](/ai/roles-and-permissions).
:::

## Open the AI tools

In the course builder, click **Ask AI** at the bottom right. The menu offers:

- **Chat here**: ask for a change without leaving this page.
- **Audit this course**: free checks on every change, and an AI pass over the outline.
- **Open AI workspace**: full-screen chat, and big changes across the whole course.

![The Ask AI menu in the course builder](/images/ai/ai-audit-02-ask-ai-menu.jpg)

*Any step of the course builder (Basics · Curriculum · Launch) → **Ask AI**. **Audit this course** opens the AI audit page, and **Open AI workspace** opens the AI chat page.*

AI audit and AI chat open as full pages of their own, outside the three steps. Click **← Basics** at the top left, or a step name, to go back.

## AI audit

![The AI audit page with free structural findings](/images/ai/ai-audit-01.jpg)

*Course builder → **Ask AI** → **Audit this course**. The **Findings** list starts with the free structural checks, here "3 worth fixing" and "2 minor".*

The **Findings** list runs free structural checks without AI, for example a lesson that is very short or a quiz with only one question. Each finding has a level, **Worth fixing** or **Minor**, and a **Fix with AI** button.

| Tool | What it does |
|---|---|
| **Fix with AI** | Fixes one finding. |
| **Audit with AI** → **Run AI audit** | Reads the outline and flags sequence, coverage and pacing problems. It adds to the free checks. It reads the outline only, not lesson text. |
| **Improve in bulk** → **Start a bulk job** | Describe one big job, such as new topics, several lessons or rewrites. It runs in the background, so you can leave the page. It never deletes or reorders. |
| **AI settings** | Course instructions and skills that apply to every AI request on this course. |

## AI chat

![The AI chat page with suggested prompts](/images/ai/ai-chat-01.jpg)

*Course builder → **Ask AI** → **Open AI workspace**. The control under the box shows the course instructions and skills in use.*

::: steps
1. Open the course, click **Ask AI**, then **Open AI workspace**. For a quick edit on the current page, click **Chat here** instead.
2. Under **What should change?**, pick a suggestion such as "Make the lesson titles in topic 2 more specific.", or type your own in the box, for example "add a quiz to topic 3".
3. Press **Enter** to send. Use **Shift+Enter** for a new line.
:::

AI chat changes the course with you and never deletes or publishes anything. For a big job in one go, use **Improve in bulk** under **AI audit**.

## Course instructions and skills

The **AI settings** control shows what the AI uses, for example "No course instructions · no skills". Course instructions are standing rules for every AI request on this course, such as tone, audience and conventions. Skills are reusable instructions you manage under [AI skills](/ai/ai-skills).

## Related

- [Generate a course with AI](/courses/generate-with-ai)
- [AI skills](/ai/ai-skills)
- [Connect your AI provider](/ai/connect-ai-provider)
- [AI settings](/ai/ai-settings)
- [Agent access (MCP)](/ai/agent-access)
