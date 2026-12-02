---
title: Student settings in RootWright LMS
description: "Control student sign-up in RootWright LMS, ask for a guardian's email, choose whether learner profiles are public, and set when a student counts as at risk."
plan: Free
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Student settings in RootWright LMS

**Settings → Students** in RootWright LMS controls how students sign up, who can see their profiles, and when an inactive student counts as at risk. It has one section, **Sign-up & profiles**.

![The Students settings](/images/settings/students-02-signup.jpg)

*Settings → Students → Sign-up & profiles.*

| Setting | What it does |
|---|---|
| **New student registration** | Lets new students create an account. While it is on, the help text gives the address, for example "Visitors create an account at https://yoursite.com/create-account/." It only works while WordPress's **Anyone can register** is on under **Settings → General**. When that is off, the setting says "Off for now" and links to it. |
| **Ask for a guardian's email** | Students must give a parent or guardian's address on their profile before they can save it. Instructors and admins are never asked. |
| **Profile visibility** | Whether learner profiles are reachable by visitors who are not logged in. |
| **At risk after** | Days without any activity before a student who is still enrolled counts as at risk. The default is 14 days, and you can set 1 to 365. The number drives **People › At risk**, the at-risk line on the [dashboard](/getting-started/dashboard-tour#learning) and the at-risk filter instructors see. |

::: tip Registration needs both switches
To let students sign up, switch on **New student registration** here and **Anyone can register** in **Settings → General** in WordPress.
:::

## FAQ

**Where do I see the students who are at risk?**
Open **People → Students** and pick the **At risk** segment, or click **People › At risk** on the dashboard.

**Does changing At risk after email anyone?**
No. It only changes who is counted as at risk.

## Related

- [Admin dashboard tour](/getting-started/dashboard-tour)

- [Instructors & permissions](/ai/roles-and-permissions)
- [Site & pages](/settings/site-and-pages) for the sign-in and create-account pages.
