---
title: How to run the RootWright LMS setup wizard
description: "Run the RootWright LMS setup wizard: choose what you are setting up, create or reuse the required pages, set the essentials, add payments and a first course."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to run the RootWright LMS setup wizard

The setup wizard walks you through the first settings of RootWright LMS in six short steps. It takes about five minutes. Every choice has a sensible default, and you can change any of it later in **Settings**.

The wizard opens after you activate RootWright LMS.

## Before you start

- RootWright LMS Free is active. See [Install RootWright LMS Free](/getting-started/install-free).
- You can sign in as an administrator.

## The six steps

| Step | What it does |
|---|---|
| **1. Welcome** | Asks what you are setting up. Your answer picks the defaults for the rest of the wizard. |
| **2. Pages** | Creates the pages RootWright LMS needs, or uses the pages you already have. |
| **3. Essentials** | Sets the currency, sign-up, sign-in screens and support email. |
| **4. Payments** | Optional. Connects the store you already use, or keeps the site free for now. |
| **5. First course** | Optional. Creates a course from a title. |
| **6. Done** | Shows what the wizard set up and where to go next. |

The top of the wizard shows the six steps, the current one, and the time left, for example **About 5 min left**. The Welcome screen counts five steps, because **Done** is not a step you fill in. Click **Save & exit** at any point to leave. Your place is saved, and you can pick up from the dashboard.

## Step 1: Welcome

::: steps
1. Under **What are you setting up?**, choose one option:
   - **Sell courses**: paid courses, bundles and subscriptions. Payments are switched on, and sign-up is open.
   - **Free courses for a community**: anyone can sign up and learn.
   - **Train a team or members**: only people you add can take courses.
2. Click **Start setup**.
:::

![The Welcome step with Sell courses selected](/images/getting-started/setup-wizard-02-welcome.jpg)

*Step 1. **Sell courses** shows what it switches on: **Payments step on** and **Open sign-up**.*

The right-hand panel lists what the wizard will do. It also says that pages and settings you already have are left exactly as they are.

Click **Skip for now** to leave the wizard. You can pick up where you left off from the dashboard.

## Step 2: Pages

The Pages step shows a plan before anything changes. It lists each page RootWright LMS uses, the address it gets, and whether it reuses one of your pages.

![The Pages step with the plan for each page](/images/getting-started/setup-wizard-01-pages.jpg)

*Step 2 of the wizard. Each row shows a page, its address, and which existing page it will use.*

Two pages are required:

- **Dashboard**: where students and instructors land after signing in. Address: `/dashboard`.
- **Course catalogue**: the public list of courses. Address: `/course-catalogue`.

The other pages are optional. They include **Sign in**, **Create account**, **Reset password**, **Verify a certificate**, **Certificate**, **Student profiles**, **Instructor profiles** and **Bundles**.

::: steps
1. Check the plan. A page marked **Using your page** already exists and keeps its content. "It already has its block" means the page is ready.
2. If the plan marks pages as new, click the create button. It shows how many pages it will create, for example **Create 1 page**.
3. To pick pages yourself, click **Choose pages myself**.
4. Click **Continue**. If a required page is still missing, the button reads **Continue anyway**.
:::

In **Choose pages myself**, each page has a **Change** link. **Change** switches the row to a page picker: leave it on the suggested name to create a new page, or pick a page you already have. When the site has no checkout page yet, **Checkout** is not included until you tick it. Click **Done choosing** to close the list.

![The Choose pages myself view with the Bundles picker open](/images/getting-started/setup-wizard-03-choose-pages.jpg)

*After **Change** on **Bundles**, the row reads "New page · Created when you press the button above". Pick your existing page in the menu to keep using it.*

::: warning Check each row before you continue
A row you opened with **Change** is set to create a new page. If you only wanted to look, pick your existing page again in the menu, or leave the wizard and start it again.
:::

Each page holds one RootWright LMS block. Do not remove the block from a page, or the page stops working.

## Step 3: Essentials

The Essentials step sets four things:

- **Currency**: the currency course prices are shown in. The row shows an example, such as "Prices show as $1,234.56".
- **Sign-up**: **Let students create their own accounts**. Off means only you can add learners.
- **Sign-in screens**: **Use the plugin's own sign-in screens** sends `wp-login.php` to the sign-in page. It stands down by itself if the sign-in page goes missing, so it cannot lock you out.
- **Support email**: optional. The wizard keeps it with your settings for your records. Learners don't see it anywhere yet.

![The Essentials step](/images/getting-started/setup-wizard-04-essentials.jpg)

*Step 3. The **What learners see** panel previews the choice you are on: **Price**, **Sign-up** or **Sign-in**.*

The defaults follow your Welcome choice. With **Sell courses**, **Let students create their own accounts** is on, with the note "On because you're selling courses". Click **Save and continue** to save only what you changed, or **Skip this step** to keep your current settings.

These match the screens in **Settings → Currency & locale**, **Settings → Students** and **Settings → Site & pages**. Change them there later if you need to.

## Step 4: Payments

The Payments step is optional. You can use the store you already have, or keep the site free for now.

![The Payments step with Rootwright checkout with Stripe or PayPal selected](/images/getting-started/setup-wizard-05-payments.jpg)

*Step 4. The wizard detects the store plugins on your site and recommends one. Here the Pro checkout is selected, with its note about the Checkout page.*

The choices are:

- **Use WooCommerce**, **Use SureCart** or another store plugin that is active on the site. The one the wizard recommends is marked **Recommended**. Pick it to see **What happens**: each paid course gets a product in that store, buying it enrolls the student, and a fully refunded order ends access to that course.
- **Rootwright checkout with Stripe or PayPal** (Pro): RootWright LMS's own checkout page, with no store plugin, using API keys you paste from your Stripe or PayPal dashboard. Continuing creates your Checkout page unless you already have one. Checkout starts in sandbox, so no real money moves until you switch it to live.
- **I'll only offer free courses for now**: courses stay free until you give one a price.

A line under the choices names the stores RootWright LMS also works with that are not on your site, for example "Also works with Easy Digital Downloads and FluentCart — none of them found on this site." Nothing is charged or created until you price a course. Click **Continue**, or **Skip this step**.

::: pro
**Rootwright checkout with Stripe or PayPal** needs RootWright LMS Pro. Add your keys afterwards in **Settings → Payment gateways**. The wizard calls this screen **Settings → Payments**.
:::

If you skip payments, you can connect a store later in **Settings → Checkout & stores** and **Settings → Payment gateways**. See [Payment gateways](/commerce/payment-gateways).

## Step 5: First course

The First course step is optional. A title is enough to start. The course stays a draft that only you can see until you publish it.

![The First course step with a title entered](/images/getting-started/setup-wizard-06-first-course.jpg)

*Step 5. **Start from scratch** shows a preview of the empty first module.*

- **Start from scratch** creates the draft. Open it in the course builder from the next screen to add sections and lessons.
- **Draft it with AI** (Pro) plans the course and writes its lessons from your description. See [Draft the first course with AI](#draft-the-first-course-with-ai).

Click **Create draft**, or **Skip this step**. The note "Nothing is published." is a reminder that the draft stays private.

### Draft the first course with AI

::: pro
**Draft it with AI** needs RootWright LMS Pro and a connected AI provider. See [Connect an AI provider](/ai/connect-ai-provider).
:::

::: steps
1. Enter a **Course title**.
2. Choose **Draft it with AI**.
3. Under **What should it teach?**, describe who it is for, what they will be able to do by the end, and the topics to cover. Once it is long enough, the field says "Good — that is enough to plan from."
4. Pick a **Size**: **Short** (9 lessons), **Standard** (20) or **In-depth** (40).
5. Click **Create draft**.
:::

![The First course step with Draft it with AI selected, a description and the Size choice](/images/getting-started/setup-wizard-08-ai-course.jpg)

*Draft it with AI. The course builds in the background, so you can keep going with setup.*

The step shows the draft's progress while it plans the course and writes the lessons. You get an email when it is ready, and **Open in builder** opens it. If no AI provider is connected, the option asks you to connect one first. See [Generate a course with AI](/courses/generate-with-ai).

You can build the course later from **RootWright LMS → Courses**. See [Add a course](/courses/add-a-course).

## Step 6: Done

The Done step lists what the wizard did, with a link for each item, and a preview of your course catalogue.

![The Done step](/images/getting-started/setup-wizard-07-done.jpg)

*Step 6. **What setup did** counts the finished items, for example "1 of 4 done". Steps you skipped are listed too, such as "Payments not chosen yet". **Your catalogue** previews the catalogue page.*

**Next up** suggests what to do next: create your first course, customise your emails, or add an instructor. Click **Go to my dashboard** to finish. You can run setup again at any time. It never overwrites what you have.

## After the wizard

Until every setup task is done, the dashboard shows a **Getting started** checklist. It lists the remaining tasks, such as creating your pages, choosing a store, creating a course, adding a lesson, setting a price, publishing and customising your emails, each with a button to the right screen. Until your first course is published it runs down the side of the dashboard; after that it shrinks to one line under the greeting. The checklist folds away by itself once every step is done, and you can hide it with **Customise**. See [Customise the dashboard](/getting-started/dashboard-tour#customise-the-dashboard).

![The dashboard Getting started checklist](/images/getting-started/dashboard-getting-started.jpg)

*The Getting started checklist, from an earlier version of the dashboard.*

## Messages you may see

- **A reminder on the admin screens**: the wizard is not finished and the required pages are still missing. Finish step 2 to remove it.
- **A reminder on the dashboard**: you left the wizard with **Skip for now**. Pick it up again from the dashboard. If you choose **Not now** on the reminder, it stays hidden for seven days.

## Related

- [Install RootWright LMS Free](/getting-started/install-free)
- [Dashboard tour](/getting-started/dashboard-tour)
- [Settings overview](/settings/overview)
