---
title: How to store course files in Cloudflare R2
description: "Attach course files in RootWright LMS Pro from a Cloudflare R2 bucket: enter the account ID, bucket, and an R2 API token, optionally add a public URL, then switch the driver on."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-28
---

# How to store course files in Cloudflare R2

Cloudflare R2 keeps the files you attach to lessons, such as PDFs, worksheets and slide decks, in an R2 bucket. The files stay in your bucket. RootWright LMS does not copy them onto your WordPress server.

This is separate from Cloudflare Stream, which hosts lesson videos. See [Cloudflare Stream](/integrations/cloudflare-stream) for videos.

::: pro
Cloudflare R2 is part of RootWright LMS Pro.
:::

## Before you start

- A Cloudflare account with **R2** enabled.
- Your **Account ID**, a 32-character value shown on the R2 page of the Cloudflare dashboard.
- An R2 bucket for course files.
- An R2 API token for that bucket. The next section shows how to create one.

![Cloudflare's Account Details box with the copy button next to Account ID](/images/integrations/cloudflare-account-id-01.jpg){width=420}

*Cloudflare also shows the **Account ID** on the **Workers & Pages** overview page. Click the copy button next to it. Image: [Cloudflare](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with the ID blurred.*

## Create the R2 API token

::: steps
1. In the Cloudflare dashboard, go to **Storage & databases → R2 → Overview**.
2. Next to **API Tokens**, click **Manage**.
3. Click **Create Account API token** or **Create User API token**.
4. Choose the **Object Read & Write** permission, then **Apply to specific buckets only**, and select your course files bucket.
5. Click **Create API Token**.
6. Copy the **Access Key ID** and **Secret Access Key**. Cloudflare shows the secret once.
:::

Cloudflare documents these screens in [R2 authentication](https://developers.cloudflare.com/r2/api/tokens/).

## Connection fields

| Field | Required | What it does |
|---|---|---|
| **Account ID** | Yes | Identifies your Cloudflare account. |
| **Bucket** | Yes | The name of the R2 bucket. |
| **Access Key ID** | Yes | The access key from the R2 API token. |
| **Secret Access Key** | Yes | The secret from the R2 API token. The field is a password field. Cloudflare never shows it again, so create a new token if you lost it. |
| **Public URL** | No | The `r2.dev` address or custom domain, if the bucket has public access turned on. Leave it empty for a private bucket. |

Lesson links to these files go through your site with an enrolment check, whether the bucket is public or private. If you turn on public access in Cloudflare, anyone who has a file's `r2.dev` or custom domain address can also open it there, without that check. Keep the bucket private for paid material.

## Connect Cloudflare R2

::: steps
1. In WordPress, go to **Settings → Integrations → Video & storage**, then click **File storage** in the sidebar.
2. On the **Cloudflare R2** card, click **Set up**. After the first save, this button reads **Edit**.
3. In **Cloudflare R2 settings**, enter the **Account ID**, **Bucket**, **Access Key ID** and **Secret Access Key**.
4. Optional: enter a **Public URL**. Leave it empty for a private bucket.
5. Click **Test connection** to check the values before you save them.
6. Click **Save**. The card now reads **Configured** and shows a switch.
7. Turn the switch on.
:::

![The Cloudflare R2 settings form with example values](/images/integrations/cloudflare-r2-01-settings.jpg)

*The **Cloudflare R2 settings** form, filled in with example values.*

![The Cloudflare R2 card switched on and configured](/images/integrations/cloudflare-r2-02-configured.jpg)

*The **Cloudflare R2** card once it is set up and switched on.*

## Attach a file to a lesson

::: steps
1. Open the lesson in the lesson builder. Next to **Add material**, click **File**.
2. In the **Attach File** block, click the **Cloudflare R2** tab. The tab shows only while R2 is configured and switched on.
3. To add a new file to the bucket, click **Upload files** or **Upload folder**. To use one that is already there, open its folder.
4. Click **Attach** on the file.
5. Click **Save**.
:::

The file stays in the bucket. Enrolled learners can download it from the lesson. If you delete the file from the bucket, the lesson's link stops working.

![The Attach File block listing files in a Cloudflare R2 bucket](/images/integrations/cloudflare-r2-03-attach-file.jpg)

*The **Cloudflare R2** tab lists the folders and files in your bucket, shown here with example files.*

![An Attach File block with a PDF attached from Cloudflare R2](/images/integrations/cloudflare-r2-04-attached.jpg)

*The attached file, with **Download** and delete buttons.*

::: tip The notice under the file list
The picker says "Anyone with the link can open them". That applies to a file's public bucket address. The link learners get in the lesson still checks enrolment.
:::

Uploads from your site go in a single request, so PHP's upload limit on your host applies to each file.

## Messages you may see

- **"Cloudflare rejected the request (403) — check the access key, the secret and that the token covers this bucket."** Check the **Access Key ID** and **Secret Access Key**, and that the token has **Object Read & Write** on this bucket.

## Related

- [Video & storage](/integrations/video-storage) for the other storage providers and the upload settings.
- [Cloudflare Stream](/integrations/cloudflare-stream) for lesson videos.
