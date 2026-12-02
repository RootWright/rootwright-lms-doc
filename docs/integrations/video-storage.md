---
title: Video hosting and storage in RootWright LMS
description: "Host lesson videos in RootWright LMS Pro with Bunny.net, Cloudflare Stream or YouTube, set upload limits, completion threshold and watermarks, and choose the default provider."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Video hosting and storage in RootWright LMS

RootWright LMS Pro hosts lesson videos through a streaming provider. Three providers are available: **Bunny.net**, **Cloudflare Stream** and **YouTube**. Set them up under **Settings → Integrations → Video & storage**.

::: pro
Video hosting is part of RootWright LMS Pro.
:::

![The Video & storage settings with the three stream providers](/images/integrations/video-storage-02-providers.jpg)

*Settings → Integrations → Video & storage → Stream providers. Each card shows its status (**Configured** or **Needs attention**, with the reason), a switch to turn it on, and **Edit**.*

## Choose a provider

Each provider card has an **enable** switch and an edit button. Set up the credentials first, then turn the switch on. A course can use a different provider from the site default. If no default is set, Bunny.net is used.

| Provider | Setup guide |
|---|---|
| Bunny.net | [Bunny.net](/integrations/bunny-stream) |
| Cloudflare Stream | [Cloudflare Stream](/integrations/cloudflare-stream) |
| YouTube | [YouTube](/integrations/youtube) |

## Playback and uploads

Under **Playback & uploads**:

- **Max upload size** defaults to 2000 MB. Set 0 to remove the plugin's own cap. PHP's upload limit still applies.
- **Completion threshold** defaults to 90%. A student has finished the video when they watch that share of it.
- **Vimeo access token** lets the player resolve private Vimeo files. Leave it empty if you don't embed Vimeo videos.
- **Watermark videos** draws the student's identity over lesson videos, so a screen recording can be traced. Off by default. **Watermark shows** **Email + user ID**, **Name + user ID** or **User ID only**, with a **Watermark opacity** and how often it **Moves every**. It is not shown to guests on preview lessons, to admins or course instructors, or over YouTube.

Accepted video formats are MP4, WebM, OGG and MOV.

::: warning
Watermarks are not shown to guests, to YouTube videos, or to staff who can edit the course. Turn on watermarks only where the student identity matters, such as paid content.
:::

## File storage

The **File storage** page sets where course files, such as attachments and assignment uploads, are kept.

Three providers store files outside your server. Each has its own page:

- [Bunny.net Storage](/integrations/bunny-storage)
- [Cloudflare R2](/integrations/cloudflare-r2)
- [Google Drive](/integrations/google-drive)

## Related

- [Video with Caption lessons](/courses/course-builder).
- [Zoom and Google Meet](/integrations/zoom) for live classes.
