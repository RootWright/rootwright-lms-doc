---
title: How to connect Claude or another AI agent to RootWright LMS (MCP)
description: "Connect Claude, Codex or another MCP client to RootWright LMS Pro: turn on Agent access, pick an access preset, create a token that expires, and paste the endpoint into your app."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to connect Claude or another AI agent to RootWright LMS (MCP)

Agent access lets an AI agent such as Claude, Codex or any other MCP client work with your courses in RootWright LMS Pro. An administrator switches on **Enable agent access** under **Settings → Integrations → AI → Agent access**. Then anyone who builds courses opens **Teaching → Agent access**, clicks **Connect an agent**, picks what the agent may do, and pastes the endpoint and token into their app.

::: pro
Agent access needs RootWright LMS Pro. It does not need an AI provider key: the connecting agent brings its own model. Only course covers use this site's AI credit.
:::

## Before you start

- Your site must use HTTPS. Without it, the page warns: "This site is not served over HTTPS, so agent access will refuse every request."
- Only accounts that can build courses can create a token. A token works only on the courses you can already edit. An administrator's token works on every course on the site.

## Turn on agent access (administrators)

![The Agent access section in AI settings with agent access on](/images/ai/agent-access-01-settings.jpg)

*Settings → Integrations → AI → Agent access.*

Go to **Settings → Integrations → AI → Agent access** and switch on **Enable agent access**. While it is off, the endpoint does not answer at all, and instructors see "Your site administrator has not turned on agent access." The same section lists the site's agents and has its own **Connect an agent** button.

## Connect an agent

![The Agent access page with one connected agent](/images/ai/agent-access-02-agents.jpg)

*Teaching → Agent access. Each agent shows its access preset, when it was last used and when its token expires.*

::: steps
1. Go to **Teaching → Agent access** and click **Connect an agent**.
2. Enter a **Name** you will recognise later, such as "Claude Desktop on my laptop".
3. Under **What may it do?**, pick a preset. See the table below.
4. Choose **Expires after**: **30 days**, **90 days** (the default) or **365 days**.
5. Click **Create token**.
6. Copy the token straight away. The drawer says "Copy this now. It will not be shown again." Only a hash is stored.
7. Under **Set up your app**, pick **Claude Desktop**, **Claude Code**, **Codex** or **Other clients**, and copy the setup. It already includes the token.
:::

![The Connect an agent drawer with the three access presets](/images/ai/agent-access-03-connect-drawer.jpg)

*The **Connect an agent** drawer. **Show what it can do** lists the tools each preset allows.*

### Access presets

| Preset | Label | What the agent can do |
|---|---|---|
| **Look only** | Safest | Reads and audits your courses. Changes nothing. 6 tools. |
| **Build courses** | Most common | Reads and writes courses, topics, lessons, quizzes and recall items. 16 tools. |
| **Build + learner progress** | Sees learner names | Everything in **Build courses**, plus who is enrolled and who is falling behind. Never email addresses. 18 tools. |

Click **Choose scopes yourself** to tick scopes one by one instead, or **Use a preset instead** to go back.

### Set up the client by hand

For a client not listed under **Set up your app**, add an MCP server with:

- **URL:** the **Endpoint** shown on the page, `https://your-site.com/wp-json/rootwright-lms/v2/mcp`. The copy button beside it copies the address.
- **Authentication:** an `Authorization: Bearer` header with your token. The endpoint never uses a cookie.

## What an agent can do

These are the tools the endpoint offers, from the plugin code.

| Tool | Preset | Notes |
|---|---|---|
| List courses, Get a course, Get a lesson | Look only | Drafts included. No student data. |
| Audit a course | Look only | Finds empty topics, stub lessons and quizzes with too few questions. No AI involved. |
| List skills, Get a skill | Look only | The [AI skills](/ai/ai-skills) this account may use. |
| Create a course | Build courses | Always created as a draft. A person publishes it. |
| Add a topic, Add a lesson, Update a lesson, Update a topic, Update a course | Build courses | Lesson content is simple HTML. Scripts and styles are stripped. |
| Add quiz questions | Build courses | Single choice, multiple choice and true/false. |
| Add recall questions, Fill in course details | Build courses | |
| Make a course cover | Build courses | Uses this site's AI credit. |
| Course progress | Build + learner progress | Counts only: no names, no email addresses. |
| At-risk students | Build + learner progress | Display names and why each was flagged. No email addresses. |

An agent can never publish a course, and never sees email addresses.

## Revoke a token

Click **Revoke** on the agent's row. "It stops working at once. This cannot be undone; make a new token if you need one." Revoked and expired tokens are hidden; click **Show 2 revoked or expired** (the count varies) to list them. To stop every agent at once, an administrator switches off **Enable agent access**.

## FAQ

### Does agent access use my AI provider key?
No. The agent brings its own model. Only **Make a course cover** uses this site's AI credit.

### Can an agent see student emails?
No. Even **Build + learner progress** shows display names and progress only.

### How long does a token last?
30, 90 or 365 days, as chosen in **Expires after**. The **Status** column shows the date it stops working.

### Can instructors connect their own agents?
Yes, once an administrator switches on **Enable agent access**. Their tokens only reach the courses they can edit.

## Related

- [Connect your AI provider](/ai/connect-ai-provider)
- [AI skills](/ai/ai-skills)
- [AI settings](/ai/ai-settings)
- [REST API](/developers/rest-api)
