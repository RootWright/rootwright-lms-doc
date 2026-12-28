---
title: How to store course files in Bunny.net Storage
description: "Attach course files in RootWright LMS Pro from a Bunny.net storage zone: enter the storage zone name, zone access key and region, optionally add a CDN hostname, then switch the driver on."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-28
---

# How to store course files in Bunny.net Storage

Bunny.net Storage keeps the files you attach to lessons, such as PDFs, worksheets and slide decks. The files stay in your Bunny storage zone. RootWright LMS does not copy them onto your WordPress server.

This is separate from Bunny.net Stream, which hosts lesson videos. See [Bunny.net Stream](/integrations/bunny-stream) for videos.

::: pro
Bunny.net Storage is part of RootWright LMS Pro.
:::

## Before you start

- A Bunny.net **storage zone**, created in the Bunny dashboard at `dash.bunny.net/storage`.
- The zone's **Access Key**, the storage zone password. In Bunny, open the zone and click **Access**, then copy **Password** under **Access Key**. Do not use the read-only password: uploads need the full one. This is not your account API key. Bunny shows the screen in its [storage quickstart](https://bunny.net/docs/storage/quickstart).
- The region the storage zone was created in.
- Optional: a **pull zone** for the storage zone, if you want files served from Bunny's CDN.

![The Access page of a Bunny storage zone, with the Password field under Access Key](/images/integrations/bunny-storage-03-access-key.jpg)

*In Bunny, the zone's **Access** page. Copy **Password** with the copy button, and paste it into **Access Key** in RootWright LMS. The keys and the endpoint are hidden here.*

## Connection fields

| Field | Required | What it does |
|---|---|---|
| **Storage Zone** | Yes | The name of your storage zone. |
| **Access Key** | Yes | The zone password. The field is a password field. |
| **Region** | No | The region the zone was created in. Choose the same region, or requests are rejected as if the key were wrong. The default is Falkenstein, DE, which Bunny's dashboard now calls **Frankfurt, DE**. |
| **CDN Hostname** | No | A pull zone hostname, such as `my-zone.b-cdn.net`. Without one, files are still served through your site with an access check, but not from the CDN. |

Do not enter the storage endpoint that Bunny shows, such as `storage.bunnycdn.com/...`. That address only answers to an API key.

## Connect Bunny.net Storage

::: steps
1. In WordPress, go to **Settings → Integrations → Video & storage**, then click **File storage** in the sidebar.
2. On the **Bunny.net Storage** card, click **Set up**. After the first save, this button reads **Edit**.
3. In **Bunny.net Storage settings**, enter the **Storage Zone** and **Access Key**.
4. Choose the **Region** the zone was created in.
5. Optional: enter the **CDN Hostname** of the pull zone.
6. Click **Test connection** to check the values before you save them.
7. Click **Save**. The card now reads **Configured** and shows a switch.
8. Turn the switch on.
:::

![The File storage screen with three storage providers, all not configured](/images/integrations/file-storage-01-providers.jpg)

*Settings → Integrations → Video & storage → File storage. Each card shows **Not configured** and a **Set up** button until its settings are saved.*

## Attach a file to a lesson

::: steps
1. Open the lesson in the lesson builder. Next to **Add material**, click **File**.
2. In the **Attach File** block, click the **Bunny.net Storage** tab. The tab shows only while Bunny.net Storage is set up and switched on.
3. To add a new file, click **Upload files** or **Upload folder**. To use one that is already there, open its folder.
4. Click **Attach** on the file.
5. Click **Save**.
:::

The file stays in the storage zone. Enrolled learners can download it from the lesson.

![The Attach File block listing files in Bunny.net Storage](/images/integrations/bunny-storage-02-attach-file.jpg)

*The **Bunny.net Storage** tab lists the folders and files in your storage zone, shown here with example files.*

::: tip The notice under the file list
The picker says "Anyone with the link can open them". That applies to a file's public CDN address. The link learners get in the lesson checks enrolment.
:::

## Messages you may see

- **"Bunny Storage is not configured."** The card is not switched on, or a required field is empty. Fill in the **Storage Zone** and **Access Key**, save, and switch the card on.

## Related

- [Video & storage](/integrations/video-storage) for the other storage providers and the upload settings.
- [Bunny.net Stream](/integrations/bunny-stream) for lesson videos.
