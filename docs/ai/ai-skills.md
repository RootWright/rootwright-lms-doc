---
title: How to use AI skills in RootWright LMS
description: "Create, import or paste AI skills in RootWright LMS Pro: reusable instructions like a house style, teaching method or marking rubric that the AI uses on courses."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to use AI skills in RootWright LMS

An AI skill is a set of instructions you write once, such as a house style, a teaching method or a marking rubric. In RootWright LMS Pro you pick skills whenever the AI builds, extends or marks a course. Manage them under **Teaching → AI skills**.

::: pro
AI skills are part of RootWright LMS Pro and need an AI provider. See [Connect your AI provider](/ai/connect-ai-provider).
:::

![The AI skills library with four course-building skills](/images/ai/ai-skills-01-list.jpg)

*Teaching → AI skills. Each card shows the description, the type, whether it is **Private**, its size in characters, its reference files and who wrote it.*

## Add a skill

- **New skill** writes a skill from scratch. Fill in the **Name**, **Description** (when to use it, shown in pickers and to AI agents), **Use it for** (generating, extending and auditing courses, or marking submissions with AI) and the **Instructions**.
- **Import** opens **Import skills**. Choose **Upload files** to drop `SKILL.md`, `.txt`, `.zip` or `.skill` files, several at once, or **Paste a SKILL.md** to paste the text. A skill's text reference files come with it. One file opens in the editor and nothing is saved until you press **Save**. Several files are each saved as a private course-building skill.

Keep the rules in the instructions and long material, such as case studies or rubrics, in **Reference files**. Every request that uses a skill sends all of it, so keep it lean.

## Manage skills

- **Search skills** filters the list. The tabs filter by **All**, **Course building**, **Grading**, **Shared** and **Made by me**, each with a count.
- Click a card to open the skill. **Save** keeps a new version. **Earlier versions** lists past saves, and **Restore** brings back an earlier version's instructions.
- **Share with every instructor** puts a skill in everyone's picker. Only the owner or an admin can change a shared skill. **Stop sharing** makes it private again.
- **Export** downloads the skill.
- The trash icon deletes a skill. Courses that used it keep what they were built with.

## Use a skill

Pick skills in the **Style** section of [Generate a course with AI](/courses/generate-with-ai), or in **AI settings** on a course's **AI audit** and **AI chat** pages. Grading skills apply when AI marks submissions. **Manage skills** in those places opens this screen.

## Related

- [Generate a course with AI](/courses/generate-with-ai)
- [AI audit and AI chat](/ai/ai-audit-and-chat)
