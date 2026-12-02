---
title: How to sell courses with FluentCart
description: "Sell RootWright LMS courses through FluentCart: link a course to a FluentCart product, choose FluentCart as the payment store, and understand which billing intervals and events grant or remove access."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to sell courses with FluentCart

FluentCart is a WordPress store plugin. RootWright LMS can sell courses through it: a FluentCart order grants access, and a refund or ended subscription removes it. You do not need a separate checkout.

## Before you start

- Install and activate **FluentCart**. RootWright LMS detects it automatically.
- Have at least one course published in RootWright LMS.

## Link a course to a FluentCart product

::: steps
1. Open the course in the course builder. On **Basics**, find **Store** under **Price** and click **Manage**.
2. Under **How this course is sold**, in **Link a product**, choose **FluentCart** as the **Store**. Then type at least two characters in **Product** to find an existing product, or click **Create FluentCart product** to make one from the course.
3. Click **Done**, then **Update** to save the course.
:::

Under **Settings → Commerce → Checkout & stores**, the **Default store** setting decides which store sells courses when more than one is connected. Choose **Automatic (store priority)** to keep the built-in order, or pick FluentCart to always sell through it. Courses FluentCart cannot sell still fall through to the other stores. While FluentCart is not active, the option reads **FluentCart (plugin inactive)**.

![The How this course is sold panel with Linked products and Link a product](/images/integrations/fluentcart-02-link-product.jpg)

*Course builder → Basics → Price → Store → **Manage**. Until a product is linked, the course can't be purchased. Pick FluentCart in **Store** once the plugin is active.*

![Checkout & stores with the Default store setting highlighted](/images/integrations/fluentcart-01-default-store.jpg)

*Settings → Commerce → Checkout & stores → Checkout. A change shows a **Save changes** bar. Click **Discard** to undo a change you have not saved.*

## What grants and removes access

| FluentCart event | RootWright LMS action |
|---|---|
| Order paid, or order completed | Grants access. |
| Order refunded | Removes access. |
| Subscription renewed, reactivated or resumed | Grants access. |
| Subscription expired | Removes access. |
| Subscription ended | Ends the plan. |
| Subscription canceled | RootWright LMS does not change access on this event. |

## Billing limits

FluentCart can bill only on these intervals: daily, weekly, monthly, every 3 or 6 months, or yearly. Courses on another interval cannot be sold through FluentCart. The plugin says so with an error naming the course.

## Thank-you page

After checkout, a student goes to the course thank-you page only when every item in the order is a course.

## Related

- [Payment gateways](/commerce/payment-gateways) for selling through Stripe or PayPal instead.
- [Orders and subscriptions](/commerce/orders-and-subscriptions).
