---
title: How to sell team seats with seat packs in RootWright LMS
description: "Sell several seats of one course to a single buyer with RootWright LMS Pro seat packs: add a pack on the Launch step, set seats, price and limit, and let the buyer invite their team."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to sell team seats with seat packs in RootWright LMS

A seat pack sells several seats of one course to a single buyer, who then invites their team. In RootWright LMS Pro, turn on **Sell seat packs** in settings, then add packs to a course on the **Launch** step of the course builder, under **Seat packs**. Each pack has its own number of seats, price and sales limit.

::: pro
Seat packs need RootWright LMS Pro.
:::

## Turn on seat packs

Go to **Settings → Checkout & stores → Teams** and turn on **Sell seat packs**: "Let a buyer purchase a course for a team: they buy seats, then invite members." While it is off, "nothing changes and no seat data is stored." Turning it off later keeps the teams that already exist.

On the same card, **Give a removed member's seat to someone else** decides whether a buyer who removes a member gets the seat back. The default is **Only if they haven't started**, because "A member who has started the course has used it."

## Add a seat pack to a course

::: steps
1. Open the course in the course builder and go to **Launch**.
2. Click **Seat packs** under **Before you publish**. With none yet, it says "No seat packs yet".
3. Click **Add seat pack**.
4. Enter the number of **Seats**, the **Price**, and optionally a **Sale price**.
5. Optional: set **Packs available**, how many of this pack can be sold. Leave it blank for unlimited.
6. Optional: give the pack a **Name**. Without one it is called after its size, for example "Team of 5".
7. Click **Add pack**.
:::

![Adding a seat pack](/images/courses/seat-packs-01-add.jpg)

*Launch → Seat packs → Add seat pack. The pack starts at 5 seats.*

| Field | What it does |
|---|---|
| **Seats** | How many people one pack covers. |
| **Price** | What the buyer pays for the whole pack, in your store currency. It must be above zero. |
| **Sale price (optional)** | A lower price. It must be above zero and below the price. |
| **Packs available** | "How many of this pack can be sold. Leave blank for unlimited. Separate from the course's seat limit." |
| **Name (optional)** | The pack's name. Left empty, it shows as "Team of" and the seat count, such as "Team of 5". |

Team seats are separate from the course's **Maximum enrollments**. Each pack can have its own limit. Once packs exist, each one shows how many have sold, for example "2 of 10 sold" or "3 sold, unlimited". Removing a pack asks first; buyers who already bought it keep their seats.

The pack was not saved on the test site, so the list of saved packs is described from the plugin code.

## What the buyer does

These steps are from the plugin code. No seat pack was bought on the test site.

- The buyer gets a **My team** page in their dashboard, with "*n* of *m* seats used".
- **Invite by email** takes "One or more addresses, separated by commas or new lines. Each person gets a link to join." Then **Send invitations**.
- **Use one seat for myself** lets the buyer take the course too.
- For each member, the team page shows progress ("*n* of *m* lessons done"), score, certificate and last activity. The buyer can **Resend** or **Cancel invitation**, and **Remove** a member.
- When every seat is used, the page says "Every seat is in use. Remove a member or cancel an invitation to free one."

## FAQ

**Do seat packs count against Maximum enrollments?**
No. "Team seats are separate from the course's seat limit."

**Can I sell more than one pack size?**
Yes. Add a pack for each size, for example 5 and 20 seats.

**What happens to buyers if I remove a pack?**
"Buyers who already bought it keep their seats."

**Can a removed member's seat be reused?**
By default only if the member had not started the course. Change it under **Settings → Checkout & stores → Teams**.

## Related

- [Course settings and access](/courses/course-settings)
- [Orders and subscriptions](/commerce/orders-and-subscriptions)
- [Payment gateways](/commerce/payment-gateways)
