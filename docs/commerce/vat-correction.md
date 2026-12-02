---
title: How to correct VAT on an order with a late VAT ID in RootWright LMS
description: "Refund the VAT on an EU order in RootWright LMS Pro when the buyer sends a valid VAT ID after paying: the Correct VAT dialog, reverse-charge credit notes, and renewals billed without VAT."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to correct VAT on an order with a late VAT ID in RootWright LMS

When an EU business buyer pays with VAT and sends you their VAT ID afterwards, RootWright LMS Pro can correct the order. Open the order, click **Correct VAT**, enter the VAT ID and the company details, and RootWright LMS checks the number with the EU's VIES service. It then refunds only the VAT on the first payment and on every taxed renewal, and bills future renewals without VAT. The course price, the learner's access and the billing schedule stay as they are.

::: pro
VAT correction is part of RootWright LMS Pro. It works on orders paid through RootWright Checkout with Stripe or PayPal, with **Charge tax** and **EU VAT numbers** on. See [Checkout, tax and access rules](/commerce/checkout-and-tax).
:::

## When an order can be corrected

The **Correct VAT** button shows on an order only when all of these are true. Otherwise the order has no button.

| Condition | Message when it fails |
|---|---|
| Paid through a built-in payment gateway (Stripe or PayPal) | "Only orders paid through a built-in payment gateway can have their VAT corrected." |
| Not already reverse-charged at checkout | "This order was already reverse-charged at checkout." |
| The buyer's tax country is in the EU | "The buyer is not in the EU, so a VAT ID cannot remove the VAT." |
| The buyer's country is not your own (**Your location** under Tax) | "The buyer is in your own country, so VAT stays on the order." |
| Some VAT is left to refund | "There is no VAT left to correct on this order." |

## Correct the VAT on an order

::: todo Screenshot to add
**What:** The **Correct VAT with a VAT ID** dialog on an order, with the VAT ID, country, company and address fields, and the table of charges with **Total to refund**.

**How to get there:** Commerce → Orders → an EU order paid through Stripe or PayPal with VAT charged, from a buyer outside your own country. Click **Correct VAT**. The test site has no order with VAT charged, so the button does not show there.
:::

::: steps
1. Go to **Commerce → Orders** and open the order.
2. Click **Correct VAT**. The **Correct VAT with a VAT ID** dialog opens.
3. Enter the buyer's **VAT ID**. **Country** shows the order's taxed country and cannot be changed.
4. Check **Company** and **Address**, both required, and the optional **Address line 2**, **City**, **Postcode** and **State or region**. They are filled in from the order's billing details.
5. Check the table. It lists each charge with VAT by **Date**, **Invoice** and **VAT**, and the **Total to refund**. On a subscription, a line reads "Future renewals will be billed without VAT."
6. Click **Correct VAT**. The button reads **Correcting…** while it runs.
:::

The result stays on screen in the dialog. Each charge shows **VAT refunded.**, or "VAT refund sent; the payment gateway is still confirming it." The subscription line reads "Future renewals will bill without VAT." Click **Close** to reload the order.

## What a correction does

1. **Checks the VAT ID with VIES.** Nothing is refunded unless VIES confirms the number. If VIES is down, the dialog says "VIES is not answering, try again." If the number is not valid: "VIES does not confirm this VAT ID, so the VAT stays on the order."
2. **Stops VAT on future renewals.** A live subscription is repriced at the gateway so later renewals bill without VAT. Their invoices print as reverse charge.
3. **Refunds the VAT on each past charge.** The first payment and every taxed renewal get their own tax-only refund, oldest first. Each one has a credit note that shows a VAT-only line and the reverse charge, with the corrected buyer details.
4. **Emails the buyer.** The **VAT refunded** email says "We refunded the VAT … because you supplied a valid VAT ID. Your access is unchanged." It is sent only while **Email receipts and refund notices** is on.

A tax-only refund never changes the course price, the learner's access or the subscription. It does not count as a full or partial refund of the course.

## Retry a failed step

If a gateway refuses part of the run, the dialog shows the failed lines in red and a **Retry** button. Retrying skips everything that already went through.

- "Future renewals still carry VAT: the payment gateway did not accept the change. Submit again to retry."
- "This subscription was made in sandbox mode; switch the gateway to that mode to remove VAT from its renewals." Switch the gateway's **Mode** to match the subscription, then retry. See [Payment gateways](/commerce/payment-gateways).

## FAQ

### Does the buyer lose access when the VAT is refunded?
No. Only the VAT is refunded. Access, the course price and the billing dates stay the same.

### Can I correct a buyer in my own country?
No. A VAT ID only removes VAT for a business buyer in another EU country (reverse charge). A buyer in your own country still pays VAT.

### What about renewals that are already paid?
Every past renewal with VAT gets its own tax-only refund and credit note in the same run.

### Can I correct the same order twice?
The correction is recorded on the order. Running it again only retries what did not finish. Once all VAT is refunded, the button disappears.

## Related

- [Checkout, tax and access rules](/commerce/checkout-and-tax)
- [Invoices and transactions](/commerce/invoices-and-transactions)
- [Orders and subscriptions](/commerce/orders-and-subscriptions)
