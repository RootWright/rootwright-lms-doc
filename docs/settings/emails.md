---
title: Email settings in RootWright LMS
description: "Manage RootWright LMS course emails: check delivery, turn templates on or off, instructor notices, one-click unsubscribe, the sender, the queue and the delivery log."
plan: Free
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Email settings in RootWright LMS

**Settings → Emails** controls the transactional email RootWright LMS sends for your school: what gets sent, to whom, and how it looks. It has five sections: **Delivery**, **Templates**, **Sender & branding**, **Queue & retries** and **Delivery log**.

## Delivery

Whether course email is getting out, and who it comes from.

![The Delivery section](/images/settings/emails-02-delivery.jpg)

*Settings → Emails → Delivery. The badge at the top right reads **Sending** while email is on.*

- **Send course emails** is the master switch. When paused, nothing is sent and nothing is discarded. Queued messages wait and go out when you switch it back on.
- The cards show **Sent · last 24 h**, **Failed · last 24 h** and **Waiting in queue**.
- **Send me a test** sends the welcome email to your own address. Use it to check delivery.
- **Sending as** shows the sender name and address. Change it in **Sender & branding**.

## Templates

Every email the school sends, grouped by what triggers it. The header counts how many are on, for example "69 of 78 on", and each group has its own count.

![The Templates section](/images/settings/emails-03-templates.jpg)

*Settings → Emails → Templates. Expand a group to see its emails.*

- Filter by audience: **Everyone**, **Students**, **Instructors** or **Admins**.
- **Find an email** searches by name.
- **Expand all** opens every group.
- **Edit** opens the email designer.

Each email shows who gets it (**Student**, **Instructor**, **Admins** or **Specific person**), what it is for, and its subject line. A **Queued** badge means it goes out through the background queue rather than at once.

The groups are **Accounts**, **Instructor applications**, **Enrollment**, **Progress & completion**, **Quizzes & assignments**, **Certificates**, **Messages**, **Reviews**, **Comments**, **Course publishing**, **Purchases**, **Announcements**, **Teams**, **AI**, **Course Q&A**, **Drip content** and **Learning reminders**.

### Emails to instructors

Two instructor notices are on by default and go to every instructor on the course, not only the lead:

| Email | Group | Subject |
|---|---|---|
| **New enrollment — instructor notice** | **Enrollment** | <code v-pre>{{student.name}} enrolled in {{course.title}}</code> |
| **Course completed — instructor notice** | **Progress & completion** | <code v-pre>{{student.name}} finished {{course.title}}</code> |

Both are **Queued**, so a purchase that enrolls a student in several courses never waits on your mail server. Switch either one off in **Templates** if your instructors do not want them. If you saved the course completed notice before this version, your own on or off choice is kept.

### One-click unsubscribe

Optional course emails, such as progress, review and announcement emails, carry an **Unsubscribe** link at the bottom. It turns off that kind of email for the person who got it, with one click and no sign-in, and they can turn it back on under **Settings** in their dashboard. The same emails carry `List-Unsubscribe` headers, so mail apps that support them can show their own unsubscribe button.

Account emails, such as the welcome and password reset emails, never get a link, because nobody can opt out of them. If you customised a template and removed the link, RootWright LMS adds an unsubscribe line to the footer anyway. Keep the <code v-pre>{{site.unsubscribe_url}}</code> tag in custom templates to place it yourself.

## Sender & branding

| Setting | What it does |
|---|---|
| **From name** | Shown as the sender in the inbox. Leave blank to use your site name. |
| **From address** | Use an address at your own domain. A Gmail or Yahoo address fails SPF and DMARC checks and lands your course mail in spam, because your web server is not authorised to send as that domain. |
| **Reply-to address** | Optional. Where replies go, if different from the sender. |
| **Logo** | Shown at the top of the built-in templates. Click **Upload logo**, or paste a URL. |
| **Brand colour** | Used for buttons and links in the built-in templates. |
| **Footer text** | Appears at the bottom of every email. Leave blank for the default "you have an account on …" line. |

## Queue & retries

One-to-one email, such as enrolled, graded or certificate issued, is sent immediately. Email to a group, such as a message to selected students or a deadline reminder, is queued and sent by a background job every five minutes.

| Setting | Example | What it does |
|---|---|---|
| **Messages per run** | 50 | How many queued emails each run sends. Lower it if your host rate-limits outgoing mail. |
| **Retry attempts** | 3 | How many times a message is retried before it is marked failed. |
| **Keep the log for** | 30 days | Delivered messages are pruned after this many days. Failed ones are kept twice as long. 0 keeps everything. |
| **Admin notifications go to** | Blank | Comma-separated addresses for the admin emails. Leave blank to use the site's admin email. |

The **Queue status** line counts messages waiting, sent and failed.

::: warning Quiet sites and WordPress cron
The background job is WordPress cron, which only runs when someone visits the site. On a quiet site, queued email can wait until the next visitor arrives. A real server cron that calls `wp-cron.php` fixes that.
:::

## Delivery log

The last messages the site tried to send, newest first. Filter by **All**, **Waiting**, **Sent** or **Failed**, and click **Refresh** to update. The columns are **Recipient**, **Subject** (with the email type under it), **Status** and **When**.

## FAQ

**Why do my instructors get an email for every enrollment?**
**New enrollment — instructor notice** is on by default. Turn it off under **Templates → Enrollment**.

**A student unsubscribed by mistake. How do they get the emails back?**
They turn the emails back on under **Settings** in their dashboard. The page they see after unsubscribing says so too.

**Can students unsubscribe from the welcome or password reset email?**
No. Account emails have no unsubscribe link.

## Related

- [Announcements](/community/announcements)
- [Settings overview](/settings/overview)
