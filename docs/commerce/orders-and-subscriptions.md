---
title: How to view orders and subscriptions in RootWright LMS
description: "View and filter orders and subscriptions in RootWright LMS under the Commerce tab, export the order list to CSV, and see where invoices and transactions live."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to view orders and subscriptions in RootWright LMS

The **Commerce** tab in RootWright LMS lists every sale on the site. Orders from WooCommerce, Easy Digital Downloads, SureCart, FluentCart and RootWright Checkout are mirrored into one list. Click **Commerce** in the top bar, then **Orders** or **Subscriptions** in the sidebar. The Commerce sidebar also holds **Discounts**, **Invoices**, **Transactions** and **Seat groups**.

## Orders

![The Orders screen for the current month](/images/commerce/orders-01-list.jpg)

*Commerce → Orders. The list opens on the current month. Remove the month chip to see every order.*

- The summary line reads, for example, "$0 net from 0 orders in December".
- Status tabs show **All**, **Completed**, **Pending**, **Partially refunded**, **Refunded**, **Failed** and **Cancelled**, each with a count and total.
- Search by **Reference, coupon or email**.
- Add filters with the month chip (for example **December 2026**), **Store**, **Course** and **Needs attention**. Click **×** on the month chip to remove it.
- **Sorted: Date** changes the sort order.
- **Export CSV** downloads the list.
- **Stores** shows the connected stores.

## Subscriptions

::: pro
Subscriptions are part of RootWright LMS Pro.
:::

![The Subscriptions list with no subscriptions](/images/commerce/subscriptions-01-list.jpg)

*Commerce → Subscriptions. The header counts every subscription. A course sold on a recurring plan appears here.*

Filter by status: **All**, **Incomplete**, **Trialing**, **Active**, **Past due**, **Cancelled**, **Expired** or **Completed**. Search by **Coupon or gateway subscription ID**.

## Other Commerce screens

- [Discounts](/commerce/discounts) creates coupon codes and automatic discounts.
- [Invoices and transactions](/commerce/invoices-and-transactions) lists invoices, credit notes, payment events and gateway webhooks (Pro).
- [Seat groups](/commerce/seat-packs#seat-groups-for-admins) lists every team that bought a seat pack (Pro).

## Refunds

Refunds are issued from an order. The access rule under [Checkout, tax and access rules](/commerce/checkout-and-tax) decides when access ends. To refund only the VAT after a buyer sends a VAT ID, use **Correct VAT** on the order. See [Correct VAT with a late VAT ID](/commerce/vat-correction).

## Related

- [Payment gateways](/commerce/payment-gateways)
- [Course bundles](/commerce/course-bundles)
- [Seat packs for teams](/commerce/seat-packs)
