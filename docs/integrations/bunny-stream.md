---
title: How to connect Bunny.net Stream in RootWright LMS
description: "Connect Bunny.net Stream to RootWright LMS Pro: enter the API key and default library ID, switch the provider on, then upload lesson videos that students watch in Bunny's player."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-28
---

# How to connect Bunny.net Stream in RootWright LMS

Bunny.net Stream hosts lesson videos for RootWright LMS Pro. You upload a video from the lesson builder, Bunny encodes it, and students watch it in Bunny's player inside the lesson.

::: pro
Bunny.net is a video provider in RootWright LMS Pro.
:::

## Before you start

- A Bunny.net account with at least one **Stream** video library.
- The library's **API key**. In Bunny, go to `dash.bunny.net/stream`, open the library and click **API**, then copy **API Key**. Do not use the read-only key: uploads need the full one.
- The library's **Library ID**, shown as **Video library ID** on the same page. Bunny shows where both values are in [Stream authentication](https://bunny.net/docs/stream/authentication).
- Optional: the CDN hostname and Pull Zone ID for the library's pull zone.

![The API page of a Bunny video library, with the Video library ID and API Key fields](/images/integrations/bunny-stream-03-api-key.jpg)

*In Bunny, the library's **API** page has the **Video library ID**, the **CDN hostname** and the **API Key**. The values are hidden here.*

## Connection fields

| Field | Required | What it does |
|---|---|---|
| **API Key** | Yes | Lets RootWright LMS talk to Bunny. The field is a password field. |
| **Default Library ID** | Yes, for uploads | The library used when you upload a video and do not pick one. |
| **Default Player Library ID** | No | The library used for the player when a video does not record its own library. Leave it empty in most cases. |
| **CDN URL** | No | Your pull zone's hostname, for example `https://yourzone.b-cdn.net/`. Leave it empty to use the default. |
| **Pull Zone ID** | No | The pull zone used for CDN operations. |
| **Enable CDN Caching** | No | On by default. Turns on caching for faster playback. |

## Connect Bunny.net

::: steps
1. In WordPress, go to **Settings → Integrations → Video & storage**.
2. On the **Bunny.net** card, click **Set up**, or **Edit** if it already has settings.
3. In **Bunny.net settings**, enter the **API Key** and the **Default Library ID**. Fill in the optional fields if you need them.
4. Leave **Enable CDN Caching** on, and click **Save**.
5. Switch on the **Bunny.net** card.
:::

![The Stream providers screen with the Bunny.net, Cloudflare Stream and YouTube cards](/images/integrations/video-storage-02-providers.jpg)

*Settings → Integrations → Video & storage. On this test site the Bunny.net card is switched on but shows **Needs attention**: "Add the Library ID: without it no video can be listed, uploaded or played." It shows **Configured** once every setting is saved.*

The settings form has no **Test connection** button. To check the setup, upload a short test video in a lesson.

## Upload a lesson video

::: steps
1. Open the lesson in the lesson builder. Choose the **Video with Caption** lesson type, or click **Video** next to **Add material**.
2. In the **Video** block, click **Stream library**, then **Bunny Stream**.
3. Click **Upload video** to add a new video, or click a video that is already listed.
4. After an upload, wait for the upload to finish. Bunny then encodes the video. Students can watch it once encoding is done.
:::

The browser uploads the file straight to Bunny in chunks, using Bunny's upload endpoint. A large video does not pass through your WordPress server.

For the upload size limit and the accepted formats, see [Video & storage](/integrations/video-storage).

![The Stream library with Bunny videos listed](/images/integrations/bunny-stream-02-video-picker.jpg)

***Stream library** with **Bunny Stream** selected, shown here with example videos. The **Library** buttons switch between your Bunny libraries.*

## Choose a library for a course

The video picker lists the videos in one Bunny library at a time. To use a different library for a course, choose it in the picker. RootWright LMS remembers the library for that course, so later uploads for the course go to the same library. Other courses keep using the Default Library ID.

## How students watch

Students watch the video in Bunny's player, which runs from `iframe.mediadelivery.net`. The player uses the library the video was uploaded to. The **Default Player Library ID** applies only when that library is not recorded for the video.

## Messages you may see

- **"No Bunny Stream library selected. Set a Default Library ID in Settings → Integrations → Providers, or pick a library in the video picker before uploading."** Set the **Default Library ID** on the **Bunny.net** card, or choose a library in the video picker. The message names an older screen. The card is under **Settings → Integrations → Video & storage**.

## Related

- [Video & storage](/integrations/video-storage) for upload limits, watermarks and the other providers.
- [Cloudflare Stream](/integrations/cloudflare-stream) and [YouTube](/integrations/youtube) for the other video providers.
- [Zoom](/integrations/zoom) and [Google Meet](/integrations/google-meet) for live classes.
