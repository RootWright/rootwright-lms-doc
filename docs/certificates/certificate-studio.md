---
title: How to design certificates in RootWright LMS
description: "Set up RootWright LMS certificate designs: brand the built-in Sky templates, build your own in the Pro certificate studio, publish it, and pick it for a course."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to design certificates in RootWright LMS

A certificate is the document students receive when they complete a course. In RootWright LMS, certificate designs live under **Settings → Certificates → Designs**, in the **Learning** group of settings. The starred design is the site default, and each course can pick a different one.

![The Designs gallery](/images/certificates/designs-01-gallery.jpg)

*Settings → Certificates → Designs. Each card shows a live thumbnail, a **Studio** or **Built-in** badge, its status and how many times it was issued. The star marks the site default.*

## The built-in designs

RootWright LMS ships two designs:

- **Sky — Landscape**, a clean landscape layout. It is the default until you star another.
- **Sky — Portrait**, the same look in portrait, useful for printable wall certificates.

Click a built-in design to brand it. A drawer opens with these fields:

| Field | What it does |
|---|---|
| **Brand name** | Shown in the header and the verified seal. |
| **Brand logo** | A square or circular logo, about 80 by 80 pixels. |
| **Signer name** | Printed under the signature. |
| **Signer title** | The role of the person signing, for example "Head of Learning". |
| **Signature image** | A transparent PNG works best. |
| **Accent color** | The underline color beneath the course title. |

Click **Preview with sample data** to see it with placeholder text, then **Save changes**.

If the built-in designs are missing from the gallery, it reads "The built-in templates are missing. Reactivate the plugin to seed them."

![The Sky Landscape drawer](/images/certificates/designs-02-builtin-drawer.jpg)

*Clicking a built-in design opens its fields.*

To make a design the site default, click its star.

## Build your own design in the studio

::: pro
The certificate studio needs RootWright LMS Pro. Only site administrators can design certificates.
:::

### Start a design

::: steps
1. Go to **Settings → Certificates** and click **New design**.
2. In **New certificate design**, enter a **Name**, for example "Spring 2027 cohort".
3. Pick a layout to start from, or **Blank page** to start from scratch. Filter the layouts with **All**, **Classic**, **Modern**, **Formal** and **Fun**.
4. Click **Create and edit**. The studio opens at `#/certificate-studio/<design ID>`.
:::

To change a design you already have, click **Edit** on its card.

![The New certificate design window](/images/certificates/designs-08-new-design.jpg)

*New certificate design. **Create and edit** turns on once the design has a name.*

### The studio layout

The studio puts the certificate on a dotted canvas, with floating panels around it.

![The certificate studio with the Add panel and Page settings open](/images/certificates/designs-03-studio-add.jpg)

*The studio. Top left: the design name and its status. Top right: **Preview** and **Publish**. Left: the rail and its panel. Right: **Page settings**, or the settings of the selected element. Bottom: undo, redo and zoom.*

- **Top left**: the back arrow returns to the gallery. Next to the name, a chip says **Never published**, or which revision is live.
- **Top right**: "All changes saved" (or "Saving…"), **Preview** and **Publish**.
- **Left rail**: **Layouts**, **Add**, **Seals** and **Layers**. Each opens a panel next to it. The × closes the panel.
- **Right panel**: **Page settings** while nothing is selected, or the settings of the selected element.
- **Bottom toolbar**: **Undo**, **Redo**, **Zoom out**, the zoom percentage, **Zoom in** and **Fit**.

### The left rail

| Panel | What it holds |
|---|---|
| **Layouts** | "Starting points. Picking one replaces the page." Filter by **All**, **Classic**, **Modern**, **Formal** and **Fun**. The layouts are Sky Classic, Ledger, Academy, Studio, Diploma, Midnight, Minimal, Horizon, Botanical and High Five, each with a short description such as "Matches the free template". |
| **Add** | "Click anything to place it on the page." Search with **Search elements and fields**. **Text**: **Heading**, **Paragraph**, **Label**. **Images**: **Logo**, **Image**. **Signatures**: **Instructor**, **Site admin**, **Fixed**. **Verification and shapes**: **QR code**, **Rectangle**, **Line**. Then the learner and course fields. |
| **Seals** | Seal styles, and **Your saved seals**. To save a seal, select it on the page and use **Save to library** in its settings. |
| **Layers** | Every element on the page. Rename, hide, lock or unlock them. |

![The Layouts panel](/images/certificates/designs-04-studio-layouts.jpg)

*Layouts. Each one shows sample data and a short description.*

### Learner and course fields

These fields fill in for each student when the certificate is issued: **Student name**, **Course name**, **Completion date**, **Final grade**, **Grade letter**, **Grade percentage**, **Course hours**, **Instructor**, **Site admin**, **Certificate number**, **Credential code**, **Verify link**, **Site name**, **CE credits** and **Expiry date**. In the studio each shows a sample value, such as "Amara Okafor".

### Page settings

With nothing selected, the right panel shows **Page settings**, with the paper size and orientation under its title, for example "A4 · Landscape".

| Setting | Choices |
|---|---|
| **Paper size** | **A4** or **US Letter** |
| **Orientation** | **Landscape** or **Portrait** |
| **Paper color** and **Accent color** | A color swatch and a hex value |
| **Pattern** | **None**, **Guilloche**, **Dots** or **Fine lines** |
| **Border** | **None**, **Inset line**, **Double** or **Corners** |
| **Background** | Preview tiles: **None**, **Guilloche rosette**, **Waves**, **Soft glow**, **Low-poly**, **Botanical**, **Confetti**, **Marble** and **Paper grain**, or your own from **Media library** or **Upload** |
| **Background opacity** | How strongly the background shows |

### Text settings and fonts

Click a text element on the page to edit it. The right panel shows its **Wording**, **Insert a field**, **Show** (for example **Always**) and **Typography**: **Font**, **Size**, **Weight**, **Letter spacing**, **Line height**, **Alignment** and **Color**.

![A text element selected, with its settings on the right](/images/certificates/designs-07-element.jpg)

*The Student name text selected. Its wording is the `{student_name}` field.*

Click the **Font** row to open **Choose a font**:

- **Google Fonts** lists every Google font with a sample and its style. Use **Search fonts**, filter with **All styles** (**Serif**, **Sans serif**, **Display**, **Handwriting**, **Monospace**), and click **Load more** for the rest.
- **Site fonts** lists the fonts installed in the WordPress Font Library.

![The Choose a font window on the Google Fonts tab](/images/certificates/designs-06-font-picker.jpg)

*Choose a font. The note explains that Google Fonts share each visitor's IP address with Google.*

Google Fonts load from Google's servers. To keep visitors' IP addresses away from Google, install the font family into the WordPress Font Library, which copies the files to your site, and pick it under **Site fonts**.

### Preview a design

Click **Preview** to see the design filled in. The **Preview with** bar above the page has sample learners: **Amara Okafor (typical)**, **Long name, no grade** and **Kai Lin (short)**. **A real learner…** lets you search for a learner and a course to preview with real data. Click **Back to editing** to return.

![The studio preview with sample learners](/images/certificates/designs-05-studio-preview.jpg)

*Preview. Try the long name to check the layout still fits.*

### Save and publish

- The studio saves as you work. The top bar says "All changes saved".
- **Publish** makes the design available to courses. Until then the gallery card says **Draft** and "Not published yet". Each publish is a numbered revision, for example "Revision 1 published".
- After publishing, later edits are a draft until you click **Publish changes**. **Discard changes** throws the draft away and goes back to the published design.

A design with a **Site admin** signature cannot be published until someone is set under **Signing**. See below.

### Manage designs in the gallery

Each Studio card has **Edit**, **Duplicate** and **Delete**. A published design also has **Deactivate**, which hides it from courses, and **Activate** to bring it back. Use the star (**Make default**) to make a design the site default. Deleting asks "Delete this design?" and removes the design with its published revisions. It can't be undone.

## Signing

::: pro
Signing needs RootWright LMS Pro.
:::

![The Signing section](/images/certificates/signing-01-settings.jpg)

*Settings → Certificates → Signing.*

| Setting | What it does |
|---|---|
| **Who signs as site admin** | The person whose signature fills a **Site admin** signature on a design. Until it is set, the screen says "Nobody is set yet". Pick someone with **Search people**. |
| **Your signature** | **Manage signature** opens your signature, drawn, typed or uploaded once, and placed on any design that names you. |
| **Waiting for a signature** | **Open sign-off queue** opens the certificates held until a named signer approves them. See [Certificate sign-off](/certificates/certificate-signoff). |

## Award a certificate in a course

::: steps
1. Open the course in the course builder and click **Launch**, the third step at the top.
2. Under **Optional extras**, switch on **Certificate**, then click its gear. The **Certificate** panel opens on the right.
3. Under **Award a certificate**, choose **Automatically, on completion**, **Only when an instructor issues it** or **Automatically, if the student meets my criteria**. **No certificate** is the default. See [Conditional certificates](/certificates/conditional-certificates) for the criteria.
4. Under **Certificate design for this course**, leave **Site default** or pick a design for this course only. Only published designs are listed.
5. Under **Who signs this certificate**, each signer clicks **Add your signature** if they have not added one yet.
6. Click **Done**, then **Update** in the top bar to save the course.
:::

![The course Certificate panel with Automatically, on completion selected](/images/certificates/award-01-course-certificate.jpg)

*Course builder → Launch → Certificate. The row under **Certificate** sums up the choice, for example "Everyone who finishes".*

If students finished the course before it awarded certificates, the panel says, for example, "1 learner finished this course before it awarded certificates." **Issue their certificates** issues one to each of them and emails it. With criteria, only those who meet them get one.

Until each signing instructor adds a signature, approvals are refused. The sign-off queue is under **Teaching → Certificate sign-off**.

## Related

- [Open Badges](/certificates/open-badges)
- [Conditional certificates](/certificates/conditional-certificates)
- [Certificate sign-off](/certificates/certificate-signoff)
- [How students get certificates](/certificates/student-certificates)
