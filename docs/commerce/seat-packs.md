---
title: How team buyers use seat packs in RootWright LMS
description: "How a buyer purchases a seat pack in RootWright LMS Pro, invites their team from My team, follows progress and manages seats, plus the admin Seat groups list, refunds and coupons."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How team buyers use seat packs in RootWright LMS

A seat pack in RootWright LMS Pro sells several seats of one course to a single buyer, such as a manager buying for their team. The buyer pays once, then invites people by email from their **My team** page. Each member takes the course with their own account, and the buyer follows their progress. This page covers the buying and team side. To turn seat packs on and add a pack to a course, see [Sell team seats with seat packs](/courses/seat-packs).

::: pro
Seat packs are part of RootWright LMS Pro. They sell through the site's own checkout with Stripe or PayPal. See [Payment gateways](/commerce/payment-gateways).
:::

::: tip Setting up packs
Turning on **Sell seat packs**, adding packs under **Launch → Seat packs** and the seat-reuse setting are covered in [Sell team seats with seat packs](/courses/seat-packs).
:::

## What buyers see on the course page

When a course has a pack on sale, the price panel adds a line such as **Buying for a team? 40 seats for $99.99**. The link jumps to the **Buy for your team** section below the curriculum.

![The course price panel with the Buying for a team line](/images/commerce/seat-packs-01-price-panel.jpg)

*The course page price panel, with the team line highlighted.*

![The Buy for your team section with one pack and its price](/images/commerce/seat-packs-02-buy-for-your-team.jpg)

*Buy for your team lists each pack with its seats, price and a **Buy for your team** button.*

A sold-out pack disappears from the course page and checkout. A direct link to it says it is sold out.

## Checkout for a seat pack

The **Buy for your team** button opens the site's checkout with the pack in the order summary, for example "Watercolor Basics — team of 40" with **Team pack — 40 seats** under it.

![The checkout with a team pack in the order summary](/images/commerce/seat-packs-03-checkout.jpg)

*Checkout for a seat pack. The sale price shows beside the struck-through full price.*

- **Coupons** work on seat packs. The checkout shows the **Coupon code** box, and a coupon comes off the pack's whole price. A pack purchase counts toward a coupon's **Uses per course** limit. See [Discounts](/commerce/discounts).
- **Automatic discounts** do not apply to packs. The pack's own sale price is its discount.
- Buying a pack does not enrol the buyer. They can take a seat for themselves from **My team**.
- After payment the buyer lands on **My team** for that course.

If the last pack of a limited pack sells while a second buyer is checking out, that buyer sees "Sorry, this team pack just sold out. You have not been charged."

## Invite your team from My team

The buyer's learner dashboard shows **My team** in the sidebar. It lists every team they bought under **All teams**. With one team it opens that team directly.

![The My team page with team name, seat count and invite box](/images/commerce/seat-packs-04-my-team.jpg)

*Learner dashboard → My team. The bar shows seats used, and the count of people joined and invited.*

::: steps
1. Open your dashboard and click **My team**, then pick the course.
2. Optional: change the **Team name** and click **Save**. Members see this name.
3. Under **Invite by email**, enter one or more addresses, separated by commas or new lines.
4. Click **Send invitations**. Each person gets a link to join.
5. To take a seat yourself, click **Use one seat for myself**.
:::

Each invitation link works for 14 days and can be used once. A seat is held for an invitation until it is accepted, cancelled or expires. Whoever signs in with the link takes the seat, whatever their account's email. The link never opens registration on its own: it offers sign-up only when the site's normal sign-up is open.

For each invitation or member you can:

- **Resend** an invitation. This sends a new link with a new 14-day expiry.
- **Cancel invitation** to free its seat.
- **Remove** a member who joined. Their access from this team ends; access from anywhere else stays. Whether the seat frees up follows the site's seat-reuse setting.

When every seat is in use, the page says "Every seat is in use. Remove a member or cancel an invitation to free one."

### What the buyer can see

For members who joined, the buyer sees name, progress, lessons done, last active, scores and attempts, course grade (hidden if the course hides grades from learners), recall activity on the instructor's questions, and whether a certificate was earned. The buyer never sees teacher feedback, submitted answers or work, any other course, or the member's email.

## What team members see

A member sees a line in the course header, such as **via Acme's team**, with a **Leave team** link. Below it, a notice says what the team can see: "Acme's team can see your progress, grades and recall activity in this course." **Leave team** ends their access from the team.

## Seat groups for admins

![The Seat groups list with one team](/images/commerce/seat-packs-05-admin-seat-groups.jpg)

*Commerce → Seat groups.*

**Commerce → Seat groups** lists every team on the site: **Buyer**, **Course** with the team name, **Seats used** (for example "0 of 40"), **Orders** and **Members**, with a **Remove** action per member. A team whose buyer's account was erased shows **Account removed** and keeps working for its members until an admin removes them. With no sales yet, the list reads "No seat packs have been bought yet."

## Refunds and expiry

- **Full refund.** A full refund of the pack removes its seats. If the team now holds more people than it has seats, pending invitations go first, then the most recently joined members. A refunded pack goes back on sale.
- **Partial refund.** The pack stands and every seat stays.
- **Invitations** expire after 14 days. A daily check marks them expired and frees their seats.
- **Sold out after payment.** If a payment arrives for a pack that has already sold out, no team is made, the order is refunded in full, and the buyer and admin are emailed.

## Troubleshooting

- **The buyer has no My team link.** It shows only to someone who owns a team. Check under **Commerce → Seat groups** that the order created one.

## FAQ

### Does the buyer get a seat automatically?
No. Buying a pack does not enrol the buyer. They click **Use one seat for myself** on **My team** if they want to take the course too.

### Can a coupon be used on a seat pack?
Yes. Course coupons apply to the pack's whole price and count toward the coupon's per-course limit. Automatic discounts do not apply.

### What happens when a member is removed?
Their access from the team ends. Whether the seat can go to someone else depends on the seat-reuse setting. See [Sell team seats with seat packs](/courses/seat-packs).

### Can a buyer pick between pack sizes?
Yes. When a course has several packs, **Buy for your team** lists each one, and the buyer can switch between them at checkout.

## Related

- [Sell team seats with seat packs](/courses/seat-packs)
- [Discounts](/commerce/discounts)
- [Orders and subscriptions](/commerce/orders-and-subscriptions)
- [Payment gateways](/commerce/payment-gateways)
- [Course bundles](/commerce/course-bundles)
