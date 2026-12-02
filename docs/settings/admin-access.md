---
title: Admin access and the front-end dashboard in RootWright LMS
description: "In RootWright LMS, wp-admin is for administrators. Instructors and students are sent to the front-end dashboard. Learn who keeps wp-admin and how to change it."
plan: Free
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# Admin access and the front-end dashboard in RootWright LMS

In RootWright LMS, the admin app in wp-admin is for administrators. Instructors and students work from the front-end dashboard at `yoursite.com/dashboard`. When an instructor or a student opens a RootWright LMS screen in wp-admin, they are sent to the dashboard instead, and a link into the admin app opens the same screen there. There is no setting to switch this on: it applies as soon as RootWright LMS is active.

![The instructor's front-end dashboard with the Overview, Waiting on you and How your courses are doing](/images/settings/admin-access-01-instructor-dashboard.jpg)

*An instructor's dashboard at /dashboard. The side menu holds everything an instructor needs, from **Courses** to **Grading** and **Q&A**.*

## Who goes where

| Person | RootWright LMS screens in wp-admin | The rest of wp-admin |
|---|---|---|
| Administrator | Open | Open |
| Instructor whose WordPress role can edit posts (for example Author or Editor as well as Instructor) | Sent to the dashboard | Open: Posts, Media, Profile and other screens their role allows |
| Instructor with only the Instructor role | Sent to the dashboard | Sent to the dashboard |
| Student (Subscriber or Customer) | Sent to the dashboard | Sent to the dashboard, including their WordPress profile |
| Someone who is neither an instructor nor a student | Not shown | Left to WordPress |

A role "can edit posts" when it has WordPress's `edit_posts` capability: Contributor and up, and WooCommerce's Shop manager.

The **RootWright LMS** menu in the WordPress sidebar shows to administrators only.

## What the redirect keeps

- **The screen.** A link such as `admin.php?page=rootwright-lms#/courses`, from an email or a notice, opens `yoursite.com/dashboard/#/courses`.
- **The front end's own requests.** `admin-ajax.php`, `admin-post.php` and `async-upload.php` stay open, so forms, media uploads and other plugins' front-end features keep working.
- **Logged-out visitors.** They are left to WordPress, which shows its login screen.

The dashboard address is the **Dashboard** page under **Settings → Site & pages → LMS pages**. If that page is missing, people are sent to the home page.

## Check it on your site

::: steps
1. Sign in as an instructor, or open a private window and sign in with an instructor's account.
2. Go to `yoursite.com/wp-admin/admin.php?page=rootwright-lms`.
3. You land on `yoursite.com/dashboard/`, with the instructor menu on the left.
:::

In testing, an instructor with only the Instructor role was sent from `/wp-admin/` to `/dashboard/`. An instructor who was also an Author kept `/wp-admin/`, and was sent to `/dashboard/#/courses` from the RootWright LMS courses link. A student who opened `/wp-admin/profile.php` landed on `/dashboard/#/today`.

## The instructor dashboard

Instructors sign in and land on **Overview**. The side menu lists **Overview**, **Courses**, **Grading**, **Gradebook**, **Assessments**, **Comments**, **Reviews**, **Announcements**, **Publish requests**, **Students**, **Settings**, **Q&A** and **Study plans**. **Back to home** at the top returns to the site.

**Overview** works like the [admin dashboard](/getting-started/dashboard-tour), limited to the instructor's own courses:

- **Waiting on you** shows their own queues, "Only your courses · oldest first", such as submissions to grade or a course waiting for review.
- **How your courses are doing** has the same periods: **7 days**, **30 days**, **This month**, **12 months** and **Custom**.
- An instructor with a revenue share sees **Your earnings**, with **Your share**, **Sales**, **New students** and **Enrolments**.
- **Learning** counts their courses only, and the at-risk line reads "at risk in your courses".
- **Customise** and **New course** work as they do for administrators. What an instructor may do, such as publish without approval, follows [Instructors & permissions](/ai/roles-and-permissions).

Students land on their own dashboard. See [The student dashboard](/students/student-dashboard).

## Let another role keep wp-admin

A site with a role of its own that should keep wp-admin can say so with the `rootwright_lms_role_opens_wp_admin` filter. It receives whether the person can edit posts, and their user ID. Return `true` to let them keep the WordPress screens. RootWright LMS screens still send them to the dashboard.

```php
add_filter( 'rootwright_lms_role_opens_wp_admin', function ( $opens, $user_id ) {
    // 'school_manager' stands for your own role's slug.
    $user = get_userdata( $user_id );
    return $opens || ( $user && in_array( 'school_manager', $user->roles, true ) );
}, 10, 2 );
```

Administrators are never redirected, whatever the filter returns.

## FAQ

**Can an instructor still use the WordPress editor for blog posts?**
Yes, if their WordPress role can edit posts, such as Author. Only the RootWright LMS screens send them to the dashboard.

**Why is my student sent to the dashboard from their WordPress profile?**
A student's role cannot edit posts, so every wp-admin screen sends them to the dashboard. They change their details under **Settings** in the dashboard.

**Can I turn the redirect off?**
Not with a setting. Use the `rootwright_lms_role_opens_wp_admin` filter to let a role keep the WordPress screens.

**Does this affect people who are not in the LMS?**
No. Someone who is neither an instructor nor enrolled as a student is left to WordPress.

## Related

- [Admin dashboard tour](/getting-started/dashboard-tour)
- [Instructors and publish requests](/students/instructors)
- [Instructors & permissions](/ai/roles-and-permissions)
- [Site & pages](/settings/site-and-pages)
