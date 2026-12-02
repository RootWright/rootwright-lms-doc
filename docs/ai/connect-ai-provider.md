---
title: How to connect an AI provider in RootWright LMS
description: "Connect an AI provider to RootWright LMS Pro: turn on AI features, choose a provider, enter the API key, set the model and test the connection before use."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to connect an AI provider in RootWright LMS

AI features in RootWright LMS Pro run on a model from one provider that you choose and pay for. Nothing is sent to a provider until you turn AI on, and the switch is off by default.

::: pro
AI features are part of RootWright LMS Pro.
:::

## Turn on AI

Go to **RootWright LMS → Settings → Integrations → AI** and open **Connection**. The panel shows **Not configured** until a key is saved, and **Ready** once AI is on and a key is saved.

![The Connection section with AI on and a Claude model set](/images/ai/connect-ai-provider-01-connection.jpg)

*Settings → Integrations → AI → Connection. **Enable AI features** is off by default. While it is off, nothing is scheduled and nothing is sent to a provider.*

::: steps
1. Switch on **Enable AI features**.
2. Choose a provider in **Provider**: **Anthropic (Claude)** (the default), **OpenAI**, **Google Gemini**, **DeepSeek**, **Z.ai (GLM)** or **WordPress AI (Connectors)**. One provider is used at a time, and the API key belongs to whichever is selected.
3. Paste your key into **API key**. The key is stored on your server and is never sent to the browser. Once saved, the field shows dots. Leave it alone to keep the key, or clear it to remove the key.
4. In **Model**, leave the field empty to use the provider's default (for Anthropic, `claude-opus-5`), or enter any model ID the provider accepts, including one newer than the plugin knows about.
5. Click **Save changes** in the bar at the bottom.
6. Click **Test connection**. It sends one tiny request to confirm the key works.
:::

### Model per feature

Under **Model per feature**, you can pick a different model for each kind of work: **Course generation & improvement**, **Agent mode**, **AI chat & Ask AI**, **AI audit**, **Grading**, and **Learner insights & digests**. Leave one empty to use the main **Model**. A cheaper model suits chat and audits, and a stronger one suits writing courses. Each provider keeps its own choices, so switching provider does not lose them.

For spending limits, automations, cover images, prompts and usage, see [AI settings](/ai/ai-settings).

## Where the key is used

Course AI tools open from the **Ask AI** button in the course builder: **AI audit** checks the course and offers one-click fixes, and **AI chat** makes small edits with you. See [AI audit and AI chat](/ai/ai-audit-and-chat).

Only administrators use AI until you switch on **Let instructors use AI** under **Cost & load**. Every request an instructor makes is paid for with this site's key. See [AI settings](/ai/ai-settings#cost-load) and [Roles and permissions](/ai/roles-and-permissions).

## Check the course structure for free

**AI audit** runs structural checks every time you open it, with no AI call. Findings such as "is very short" flag lessons under about 70 words. A paid AI review is an extra request you start yourself with **Run AI audit**.

![The AI audit page of a course with structural findings](/images/ai/ai-audit-01.jpg)

*Course builder → Ask AI → Audit this course. The findings are free structural checks.*

## Troubleshooting

- **Test connection fails.** Check the key, the model ID and that the provider account has credit.
- **AI features are off.** Turn on **Enable AI features**. Nothing runs while it is off.
- **Instructors do not see AI tools.** Switch on **Let instructors use AI** under **Cost & load**, and check that their role has **Use AI tools**.

## Related

- [AI settings](/ai/ai-settings)
- [Agent access (MCP)](/ai/agent-access)
- [Roles and permissions](/ai/roles-and-permissions)
