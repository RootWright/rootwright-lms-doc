---
title: RootWright LMS settings overview
description: "A map of every RootWright LMS settings area: School, Learning, People, Commerce, Communication, Integrations, Advanced and Migrate, with what each one controls."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# RootWright LMS settings overview

All RootWright LMS options live under **Settings**: the gear in the top bar of the admin, or **Settings** under **RootWright LMS** in the WordPress sidebar. The overview opens first. It lists what needs your attention, then every settings area with the value it is set to now. Changes save as you make them, and the header shows **All changes saved**.

![The Settings overview with Needs attention and All areas](/images/settings/settings-01-overview.jpg)

*Settings → Overview. **Needs attention** comes first, then **All areas · 21 sections**.*

## Needs attention

**Needs attention** lists "things that are costing you right now, each one click from fixed". The count shows next to the title and next to **Overview** in the menu. Each row has a status, the area it belongs to, a line on what is wrong, and a button:

| Example | Status | Button |
|---|---|---|
| "Stripe is in test mode — real cards are declined" (and the same for PayPal) | **Test mode** | **Go live** opens **Commerce › Payment gateways** |
| "Email is sending", with the sent and failed counts for the week | **OK** | **Delivery** opens **Emails › Delivery** |

## All areas

**All areas** shows the 21 sections in groups, each with a one-line summary of its current value, for example "USD · 1,234.56 · symbol before" for **Currency & locale**. Click a row to open that section. A **Test mode** badge marks a section that needs attention.

| Group | Sections | What they control |
|---|---|---|
| School | Site & pages, Currency & locale, Search & AI visibility | The school identity, the LMS pages and front-end design, the currency, and structured data and `/llms.txt`. |
| Learning | Courses & lessons, Quizzes & assessments, Certificates, Today & recall | Publishing, reviews, enrolment, catalogue, files and SCORM packages; quiz features and defaults; certificate templates; the daily Today session and recall. |
| People | Students, Instructors & permissions | Student sign-up, profiles and the at-risk threshold; how instructors join and what each teaching role may do. |
| Commerce (Pro) | Checkout & stores, Payment gateways, Tax, Access & webhooks | The default store and receipts, Stripe and PayPal, tax rates and EU VAT numbers, and access after a cancellation or refund. |
| Communication | Emails | Whether course email is sent, the templates, the sender, the queue and the delivery log. |
| Integrations (Pro) | Meetings, CRM, Video & storage, AI | Zoom and Google Meet, FluentCRM, video and file storage, and AI: **Connection**, **Cost & load**, **Automations**, **Images**, **Prompts**, **Usage this month** and **Agent access**. |
| Advanced | Performance, Privacy & security | The fast lane and file delivery; IP retention, privacy consent and download rate limits. |
| Migrate | Migrate | Moving courses in from another LMS plugin. Shown when the RootWright LMS — Migrator add-on is active. |

## The settings menu

The menu on the left lists the same sections under the group names. **Back to Dashboard** returns to the admin dashboard.

- Type in **Search settings**, or press **/**, to jump to a setting.
- The panel icon next to **Settings** collapses the menu to icons. Click **Expand sidebar** to bring the labels back.
- A section with more than one part, such as **Emails**, lists its parts under it when it is open.

## Settings pages

| Section | Page |
|---|---|
| Site & pages | [Site & pages](/settings/site-and-pages) |
| Currency & locale | [Currency & locale](/settings/currency-and-locale) |
| Search & AI visibility | [Search & AI visibility](/settings/search-and-ai-visibility) |
| Courses & lessons | [Courses & lessons](/settings/courses-and-lessons) |
| Quizzes & assessments | [Quizzes & assessments](/settings/quizzes-and-assessments) |
| Certificates | [Certificate studio](/certificates/certificate-studio), [Open Badges](/certificates/open-badges) |
| Today & recall | [Daily recall and the Today view](/learning/daily-recall), [Study plans](/learning/study-plan) |
| Students | [Students](/settings/students) |
| Instructors & permissions | [Instructors & permissions](/ai/roles-and-permissions) |
| Checkout & stores, Tax, Access & webhooks | [Checkout, tax and access](/commerce/checkout-and-tax) |
| Payment gateways | [Payment gateways](/commerce/payment-gateways) |
| Emails | [Emails](/settings/emails) |
| Meetings | [Zoom](/integrations/zoom), [Google Meet](/integrations/google-meet) |
| CRM | [FluentCRM](/integrations/fluentcrm) |
| Video & storage | [Video & storage](/integrations/video-storage) |
| AI | [Connect an AI provider](/ai/connect-ai-provider), [AI settings](/ai/ai-settings), [Agent access](/ai/agent-access) |
| Performance | [Performance](/settings/performance) |
| Privacy & security | [Privacy & security](/settings/privacy-and-security) |
| Migrate | [Migrate to RootWright LMS](/migration/migrate-to-rootwright) |

Who can open wp-admin at all is not a setting. See [Admin access and the front-end dashboard](/settings/admin-access).

## FAQ

**Who can open Settings?**
Administrators only. Instructors have a **Settings** item in their front-end dashboard for their own profile and preferences.

**Do I need to click Save?**
No. Each change saves on its own, and the header shows **All changes saved**.

**Why does Payment gateways say Test mode?**
Stripe or PayPal is still on sandbox keys. Only test payments go through. See [Payment gateways](/commerce/payment-gateways).

## Related

- [Admin dashboard tour](/getting-started/dashboard-tour)
- [Run the setup wizard](/getting-started/setup-wizard)
