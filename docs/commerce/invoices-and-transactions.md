---
title: Invoices, transactions and webhook events in RootWright LMS
description: "Find invoices and credit notes, filter payment transactions, and check gateway webhook events in RootWright LMS Pro under Commerce → Invoices and Transactions."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Invoices, transactions and webhook events in RootWright LMS

RootWright LMS Pro keeps an invoice for each payment, a credit note for each refund, and a record of every charge, renewal, refund and dispute from Stripe and PayPal. Find them under **Commerce → Invoices** and **Commerce → Transactions**.

::: pro
Invoices and transactions are part of RootWright LMS Pro. They cover payments taken by RootWright Checkout with Stripe or PayPal.
:::

## Invoices

![The Invoices screen before any payment](/images/commerce/invoices-01-list.jpg)

*Commerce → Invoices. The header reads "Invoices and credit notes issued for orders." Each row shows the **Number**, **Type**, **Date** and **Total**.*

To find an invoice, type its number in the **Find by number** box, for example `INV-2026-000001`, and click **Find**. Click a number to open the invoice or credit note. A [VAT correction](/commerce/vat-correction) adds one credit note per refunded charge, marked as reverse charge.

## Transactions

![The Transactions screen with its filter bar](/images/commerce/transactions-01-list.jpg)

*Commerce → Transactions. The header reads "Gateway payments, refunds and the webhook events behind them."*

The list shows each charge, renewal, refund or dispute with its **Date**, **Type**, **Amount**, **Status**, **Buyer**, **Course**, **Gateway** and **Reference**. A seat pack shows as the course name with the team size, for example "Watercolor Basics (drip test) — team of 40". Click a row to see the transaction details, with **View order** or **View subscription**.

Transactions share the filter bar used on **Orders**:

| Filter | Options |
|---|---|
| Search | **Buyer email or transaction ID** |
| **Date** | **All time**, **This month**, **Last month**, **Last 30 days** or **Custom range** with **From** and **To** |
| **Type** | **All types**, **Charge**, **Renewal**, **Refund**, **Dispute**, **Free ($0)** |
| **Status** | **All statuses**, **Pending**, **Processing**, **Completed**, **Failed**, **Refunded**, **Partially refunded**, **Disputed** |
| **Gateway** | **All gateways**, **Stripe**, **PayPal** |
| Environment | **All**, **Sandbox** or **Live**, on the right of the bar. The list opens on **Sandbox** while the gateways are in test mode. |

Click **+ Date**, **+ Type**, **+ Status** or **+ Gateway** to add that filter as a chip.

::: tip Checking a test purchase
If a test purchase does not appear, switch the environment to **Sandbox** or **All**.
:::

## Webhook events

The **Webhook events** tab lists every delivery from a connected gateway. Use it to check that Stripe or PayPal can reach your site.

- Filter by status: **Received**, **Processed**, **Ignored** or **Failed**.
- Filter by gateway: **Stripe** or **PayPal**.
- Search by event type, for example `charge.refunded`.
- Open an event to see its payload. **Replay** re-runs a stored event through the same steps a live delivery takes. Nothing is charged or refunded twice.

If the tab stays empty after a test payment, check the webhook URL and secret under [Payment gateways](/commerce/payment-gateways).

## Related

- [Orders and subscriptions](/commerce/orders-and-subscriptions)
- [Payment gateways: Stripe and PayPal](/commerce/payment-gateways)
- [Checkout, tax and access rules](/commerce/checkout-and-tax)
- [Correct VAT with a late VAT ID](/commerce/vat-correction)
