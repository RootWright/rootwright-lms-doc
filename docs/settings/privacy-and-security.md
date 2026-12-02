---
title: Privacy & security settings in RootWright LMS
description: "Set how long RootWright LMS keeps IP addresses, ask students and buyers to agree to your privacy policy, and rate-limit how many course files one account can download."
plan: Free
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Privacy & security settings in RootWright LMS

**Settings → Privacy & security** in RootWright LMS controls what the site keeps about people, the privacy policy they agree to, and how hard downloads can be pulled. It has three sections: **Privacy**, **Privacy consent** and **Rate limit**.

## Privacy

![The Privacy section](/images/settings/privacy-security-03-privacy.jpg)

*Settings → Privacy & security → Privacy.*

**IP address retention** sets how many days IP addresses are kept. The default is 90 days.

- IP addresses are recorded at signup and on public instructor applications, and used only to limit automated abuse.
- They are erased automatically once they pass this age.
- Set 0 to keep them indefinitely. Under GDPR you would need a documented reason to do that.

## Privacy consent

A box people must tick to agree to your privacy policy before they go on. The date they agree is kept.

![The Privacy consent section](/images/settings/privacy-security-04-consent.jpg)

*Settings → Privacy & security → Privacy consent. **Ask at sign-up** is off by default.*

| Setting | What it does |
|---|---|
| **Policy page** | The page the box links to. The default is **WordPress privacy policy page**, the one set under **Settings → Privacy** in WordPress. Only published pages are listed. |
| **Checkbox text** | The label next to the box. Words in `{curly braces}` become the link to the policy page, as in `I agree to the {privacy policy}.` Leave it empty for the default. |
| **Ask at sign-up** | New students must tick the box to create an account. |
| **Ask at checkout** | Buyers must tick the box before they pay. The date is kept on each order. |

::: steps
1. Go to **Settings → Privacy & security → Privacy consent**.
2. Pick the **Policy page**, or keep the WordPress privacy policy page.
3. Switch on **Ask at sign-up**, **Ask at checkout**, or both.
:::

## Rate limit

How many files one account may download before it has to wait.

![The Rate limit section](/images/settings/privacy-security-02-rate-limit.jpg)

*Settings → Privacy & security → Rate limit.*

| Setting | Default | What it does |
|---|---|---|
| **Limit file downloads** | Off | Caps how fast a single account can pull course files. It does not change who may download what, which is checked on every request. It limits how much a shared or stolen login can take before it is stopped. |
| **Downloads allowed** | 120 files | Per account, per window. A student working through a course opens a handful of attachments per lesson, so 120 is far above normal reading and far below what an automated download would want. |
| **Window** | 60 minutes | How long the allowance lasts before it resets. Once an account uses up its allowance, it is refused until the window ends and is told how long to wait. |

::: warning Do not set the limit too low
If **Downloads allowed** is too low, real students see errors they cannot interpret.
:::

## Related

- [Performance](/settings/performance) for how protected files are delivered.
- [Settings overview](/settings/overview)
