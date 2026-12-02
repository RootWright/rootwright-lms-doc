---
title: RootWright LMS admin dashboard tour
description: "A tour of the RootWright LMS admin dashboard: the Waiting on someone queue, How the school is doing, Sales and Learning, Customise, and the five top tabs."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# RootWright LMS admin dashboard tour

The RootWright LMS admin dashboard is the first screen you see under **RootWright LMS** in the WordPress sidebar. It shows what is waiting on someone in your school, then how the school is doing over a period you choose. Five top tabs lead to every other screen.

![The RootWright LMS admin dashboard](/images/getting-started/dashboard-01-admin.jpg)

*The dashboard: the greeting, the **Waiting on someone** queue, and the **Sales** and **Learning** cards under **How the school is doing**.*

The admin dashboard is for administrators. Instructors and students have their own dashboard on the front end of the site. See [Admin access and the front-end dashboard](/settings/admin-access).

## The top bar

| Control | What it does |
|---|---|
| **Dashboard**, **Teaching**, **People**, **Commerce**, **Community** | The five tabs. A number next to a tab counts the items waiting in it. |
| Theme icon | Switches between system, light and dark. The tooltip shows the current one, for example **Theme: System**. |
| **Full view** | Hides the WordPress menu so the app fills the window. Click **Show WordPress menu** to bring it back. |
| **Settings** (gear) | Opens [Settings](/settings/overview). |

## The greeting

The date, a greeting and one line that sums up the school, for example "22 things are waiting on someone, and you earned $202.98 in the last 30 days."

- **Customise** rearranges the dashboard. See [Customise the dashboard](#customise-the-dashboard).
- **View site** opens your site in a new tab.
- **New course** starts a course. See [Add a course](/courses/add-a-course).

## Waiting on someone

The queue of work across the school, with a count of everything in it. Each tile is one queue: the area (**People**, **Teaching** or **Community**), how long the oldest item has waited, the count, a line of detail and a button that opens the screen to clear it.

| Tile | Button |
|---|---|
| **instructor applications** | **Review** |
| **submissions to grade** | **Grade**. The detail line names the courses, for example "2 in LD Photography Pro". |
| **reviews to moderate** | **Moderate**. The detail line gives the average rating. |
| **questions unanswered** | **Open** (Course Q&A) |
| **lesson comment to approve** | **Open** |
| **course to review** | **Open** (a course an instructor submitted for publishing) |

- Tiles are sorted **Oldest first**. The oldest one is flagged, for example **oldest 1035 days**.
- The **?** icon (**How this works**) explains the rule: "A tile shows up when its queue has something in it, and goes away when it's empty. The counts match the menu."
- The line under the tiles reads "Nothing waiting in N other queues". Click **Show which** to list them, for example "Certificate sign-offs · Payments · Renewals", and **Hide** to fold the list away.

When every queue is empty, the panel shows one calm line instead of tiles.

## How the school is doing

Pick the period at the top right: **7 days**, **30 days**, **This month**, **12 months** or **Custom**. The line under the heading gives the dates and the period it is compared with, for example "Nov 3 – Dec 2, compared with Oct 4 – Nov 2". Every card below follows the period.

### Sales

| Figure | What it counts |
|---|---|
| **Net revenue** | Revenue in the period, with the change against the previous period. |
| **Orders** | Orders placed. |
| **New students** | Accounts that joined, with the total. |
| **Enrolments** | New enrolments. |

Under the figures, **Net revenue per day** draws **This period** against **Previous**. **By store** splits revenue between the stores you sell through, such as WooCommerce, Easy Digital Downloads and Stripe. **All orders** opens **Commerce → Orders**. The table icon (**Show as table**) swaps the chart for a table.

### Learning

| Figure | What it counts |
|---|---|
| **Active students** | Students who did something in the period, with the share of everyone enrolled. |
| **Lessons finished** | Lessons completed, with the number per active student. |
| **Courses completed** | Course completions, with certificates issued. |
| **Quiz pass rate** | First attempts that passed. |

The **students at risk** line counts students who are still enrolled but have been inactive for 14 days or more. **People › At risk** opens that list. Change the number of days in [Settings → Students](/settings/students). **Active students per day** is counted once a night from each student's last activity.

### Why a number moved

Click **Why net revenue moved** (or **Why Lessons finished moved**, and so on) to open a side panel for that figure.

![The Why a number moved panel for Net revenue](/images/getting-started/dashboard-03-why-moved.jpg)

*The panel shows the figure, a **Per week** chart and **What moved it**, the courses sorted by size of change, with the **Biggest mover** marked.*

Use the arrows at the top to step through the other figures in the card ("1 of 4 in Sales"), and **As a table** to see the chart as numbers.

### Courses

The courses card lists courses for the period. Switch between **Top earning**, **Most active** and **Needs a look**. The columns are **Course**, **Revenue**, **New students**, **Completion**, **Rating**, **Trend** and **Worth a look**. **Show all** lists every course, and **All courses** opens **Teaching → Courses**.

### More cards

- **What just happened**: the latest enrolments, completions, sales, reviews and questions. Filter it with **All** or a type such as **Questions**. Names show as each person set them, never a username. **All students** opens **People → Students**.
- **Teaching team**: what is **Waiting on each** instructor, such as submissions to grade and questions. **Instructors** opens the instructor list.
- Add-ons can add cards of their own.

## Customise the dashboard

Click **Customise** to arrange the dashboard. Only you see your layout.

![The dashboard while arranging, with the Reset, Cancel and Done bar and the Add a card list](/images/getting-started/dashboard-02-customise.jpg)

*Arranging the dashboard. The bar counts the cards shown and the cards you can add.*

::: steps
1. Click **Customise**. A bar reads "Arranging your dashboard · only you see this layout".
2. Drag a card to move it. Drag its edges or corner to resize it. Double-click an edge to fit the card to its content.
3. Click a card to change it, or hide it.
4. To add a card, scroll to **Add a card**, search with **Search cards** if you need to, and click **Add**.
5. Click **Done** to keep the layout, **Cancel** to drop your changes, or **Reset** to go back to the default.
:::

The cards you can add are **Getting started**, **Top students**, **Catalogue mix**, **Reviews** and **Certificates issued**. With Pro, **Subscriptions & renewals** is listed under **From add-ons**. The **Getting started** card has a **Show** switch while you arrange: it folds away by itself once every setup step is done.

## The five tabs

| Tab | What it holds |
|---|---|
| **Dashboard** | This screen. |
| **Teaching** | **Courses** (with **Lessons**, **Topics**, **Categories** and **Tags**), **Assessments**, **Grading**, **Gradebook**, **Bundles**, **AI skills**, **Agent access**, **Certificate sign-off** and **Study plans**. |
| **People** | **Students** (with the **At risk** segment), **Instructors**, **Applications** and **Publish requests**. |
| **Commerce** | **Orders**, **Discounts**, **Subscriptions**, **Invoices**, **Transactions** and **Seat groups**. |
| **Community** | **Reviews**, **Lesson comments**, **Announcements** and **Q&A**. |

Each tab has its own side menu. Click **Expand sidebar** to show the labels next to the icons.

## Sidebar menu

The **RootWright LMS** menu in the WordPress sidebar lists **Courses**, **Students**, **Orders**, **Subscriptions** (Pro), **Course Bundles** (Pro), **Reviews**, **Teacher Permissions** and **Settings**. Each one opens the matching screen in the app. **Teacher Permissions** opens **Settings → Instructors & permissions**.

The menu shows to administrators only.

## Where each screen is documented

| Tab | Pages |
|---|---|
| Teaching | [The Courses screen](/courses/courses-screen), [Course categories](/courses/categories), [Grading and results](/quizzes/grading-and-results), [Course bundles](/commerce/course-bundles), [AI skills](/ai/ai-skills), [Agent access](/ai/agent-access), [Certificate sign-off](/certificates/certificate-signoff), [Study plans](/learning/study-plan) |
| People | [Enroll students](/students/enroll-students), [Instructors and publish requests](/students/instructors), [Instructor applications](/students/instructor-applications) |
| Commerce | [Orders and subscriptions](/commerce/orders-and-subscriptions), [Discounts](/commerce/discounts), [Invoices and transactions](/commerce/invoices-and-transactions) |
| Community | [Course reviews](/community/reviews), [Lesson comments](/community/lesson-comments), [Announcements](/community/announcements), [Course Q&A](/community/qa) |

## FAQ

**Why is a queue missing from Waiting on someone?**
It is empty. Tiles only show for queues with something in them. Click **Show which** to see the empty ones.

**Do other administrators see my dashboard layout?**
No. **Customise** saves a layout for you only.

**What counts as a student at risk?**
A student who is still enrolled and has had no activity for 14 days, or the number of days set in **Settings → Students → At risk after**.

**Can instructors see this dashboard?**
No. Instructors get their own dashboard at `/dashboard` on the front end, limited to their own courses.

## Related

- [Run the setup wizard](/getting-started/setup-wizard)
- [Admin access and the front-end dashboard](/settings/admin-access)
- [Settings overview](/settings/overview)
