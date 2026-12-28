---
title: How to connect Google Meet to RootWright LMS
description: "Connect Google Meet to RootWright LMS Pro: create a Google OAuth client, add the redirect URI, enter the Client ID and secret, click Connect, then add Meet links to lessons."
plan: Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-28
---

# How to connect Google Meet to RootWright LMS

Google Meet runs live classes inside a lesson. RootWright LMS Pro creates a Meet link through Google Calendar, using the Google account you connect. Students join from the lesson.

::: pro
Live meetings require RootWright LMS Pro.
:::

## Before you start

- A Google Cloud project with the **Google Calendar API** turned on.
- A Google Cloud **OAuth client** of type **Web application**.
- A Google account that will host the meetings. It must be able to create Google Meet video calls.
- A public website address. Google does not accept redirect addresses on `.test` or `.local` sites. See the warning below.

::: warning Local sites
Google refuses redirect URIs on `.test` and `.local` hosts. Connect Google Meet on a site with a public domain. A local test site cannot complete the connection.
:::

## Create the OAuth client

::: steps
1. In the Google Cloud Console, open your project and turn on the **Google Calendar API**.
2. Open **Google Auth Platform** (or **OAuth consent screen**, in older projects) and set up the consent screen. Choose **Internal** only if the account belongs to a Google Workspace organization and the app is for people in that organization. Otherwise, choose **External**.
3. If the consent screen is **External**, publish the app to **Production**. Google expires refresh tokens for apps left in **Testing** after seven days, and Meet links then stop working until you connect again.
4. Create an OAuth client ID of type **Web application**.
5. Copy the **Client ID** and **Client secret**.
:::

You can use the same OAuth client for YouTube and Google Drive. You still enter the Client ID and secret on each screen where you use them.

## Connect the account

::: steps
1. In WordPress, go to **Settings → Integrations → Meetings**, then click **Google Meet** in the sidebar.
2. Switch on **Enable Google Meet**. The fields below stay greyed out until it is on.
3. Click **Copy** next to the **Redirect URI**. It looks like `https://example.com/wp-json/rootwright-lms/v2/integrations/google/callback`, with your own domain. It is generated from your site address, so copy it again if you move the site.
4. In Google Cloud Console, open the OAuth client and add the copied address under **Authorized redirect URIs**. Click **Save**.
5. Back in WordPress, paste the **Client ID** and **Client secret** into the fields on the **Google Meet** screen.
6. Click **Save changes** in the bar at the bottom of the page.
7. Click **Connect Google account**. Google opens its sign-in page. Choose the account that will host the meetings.
8. On Google's consent screen, approve access to Google Calendar events. RootWright LMS asks for only this permission, `calendar.events`.
9. Google returns you to **Settings → Integrations → Meetings**. Click **Google Meet** in the sidebar and check that **Enable Google Meet** is switched on.
:::

![The Google Meet screen under Meetings, before connecting](/images/integrations/google-meet-01-meetings-google.jpg)

*Settings → Integrations → Meetings → Google Meet, before it is switched on. **Connect Google account** stays disabled until you save the Client ID and Client secret: "Enter the Client ID and secret above, then save."*

![Google's example consent screen asking for Google Calendar access](/images/integrations/google-meet-02-consent.jpg){width=360}

*Google's own example of a consent screen. Yours shows your app's name and one permission, for Google Calendar events. It does not ask for Gmail. Image: [Google](https://developers.google.com/identity/protocols/oauth2/resources/granular-permissions), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), cropped, with account details blurred.*

![The Google Meet screen after connecting](/images/integrations/google-meet-03-connected.jpg)

*The **Google Meet** screen once the account is connected, shown here with example values.*

RootWright LMS stores the refresh token that Google returns, as a secret setting.

::: tip Choose the account carefully
The **Google account** section says meetings are created on this account's calendar, and deleting a meeting deletes its calendar event. Connect an account that will still be there after the person who set up the site has left.
:::

## Disconnect the account

Click **Disconnect** on the **Google Meet** card. RootWright LMS revokes the token at Google and removes it from your site. Google Meet then stops working in lessons until you connect again. Meetings that already exist in Google Calendar stay there. Delete them from Google Calendar if you no longer need them.

![The Google account section with the Disconnect button](/images/integrations/google-meet-04-disconnect.jpg)

***Disconnect** is in the **Google account** row.*

## Add a Meet link to a lesson

::: steps
1. Open the lesson in the lesson builder. Next to **Add material**, click **Live meeting**.
2. Choose **Google Meet** as the provider. It appears only when the connection is complete and **Enable Google Meet** is switched on.
3. Enter the topic, the start time and the duration. Google keeps the first 250 characters of the topic. RootWright LMS sends the start time in UTC. The duration is 60 minutes by default.
4. Check **Meeting options**. They start from your defaults, and you can change them for this lesson.
5. Click **Create meeting**. The meeting is attached to the lesson as soon as it is created, so you do not need to save the lesson for it.
:::

![The Live meeting block with Google Meet selected](/images/integrations/google-meet-05-live-meeting-block.jpg)

*The **Live meeting** block with **Google Meet** as the provider, before you click **Create meeting**.*

When you add the meeting, RootWright LMS creates an event on the primary calendar of the connected account and attaches a Google Meet video call to it. The lesson then shows the Meet link to students. RootWright LMS does not invite students to the calendar event. Students join from the lesson.

Each lesson holds one meeting. To change its topic, time, duration or options, click **Edit** in the **Live meeting** block, then **Save changes**.

## Delete a meeting

In the lesson builder, click **Delete** in the **Live meeting** block.

- RootWright LMS deletes the calendar event. Google then retires the Meet link.
- If Google refuses the delete, RootWright LMS still removes the meeting from the lesson. The calendar event stays in Google Calendar. Delete it there too.
- Deleting a **lesson** removes the meeting from the lesson only. It does not delete the calendar event. Delete the meeting from the lesson before you delete the lesson.

## Who can join

Under **Settings → Integrations → Meetings → Google Meet**, **Who can join** sets the default for new Meet links. A lesson can change it under **Meeting options** in the **Live Meeting** block.

| Option | What happens |
|---|---|
| **Enrolled learners go straight in** | Each learner goes on the event's guest list the first time they press **Join**, hidden from the other guests and with no invitation email. If they are signed in to Google with the email they use on your site, they go straight in. Anyone else asks to join and the host decides. |
| **Everyone asks to join** | No one is added to the guest list. The host lets each person in. |

Recording: the host starts it from inside Meet, on Google Workspace plans that include recording. The settings screen says automatic recording and recordings in the lesson come in version 1.0.1.

## Meeting settings the plugin sets

| Setting | Value |
|---|---|
| Event time zone | UTC |
| Conference | Google Meet video call, created with the event |
| Calendar | The primary calendar of the connected account |
| Invitations | None. Students join from the lesson. |

## Messages you may see

- **"Add the Client ID and Client secret first, then save."** Paste both values into the **Google Meet** screen, click **Save changes**, then click **Connect Google account** again.
- **"No meeting provider is configured. An administrator can connect Zoom or Google Meet under RootWright LMS → Settings → Integrations."** The Live Meeting block shows this notice until Google Meet is connected and enabled.
- **"Google authentication failed — check the Client ID, Secret and refresh token in Settings → Integrations."** The saved connection no longer works. Click **Disconnect**, then **Connect Google account** again.
- **"Could not create the Google Meet: …"** Google returned an error. The text after the colon is Google's own message. Check that the Google Calendar API is turned on and that the connected account is still active.
- **"Google did not return a Meet link."** Try again. If it happens every time, check that the connected account can create Google Meet calls.
- **"That meeting provider is not configured on this site."** Connect the Google account and switch on **Enable Google Meet**.
- **Google shows "redirect_uri_mismatch".** The address in the Google Cloud Console does not match the Redirect URI on the **Meetings** screen. Copy the address again and save it in Google, character for character.
- **The connection returns to the screen without connecting.** Google did not return a refresh token. In your Google Account, remove RootWright LMS from third-party access, then connect again.

## Related

- [Zoom](/integrations/zoom) for the other live class provider.
- [YouTube](/integrations/youtube) for YouTube lesson videos. It uses its own Client ID and secret settings.
- [Video & storage](/integrations/video-storage) for lesson videos.
