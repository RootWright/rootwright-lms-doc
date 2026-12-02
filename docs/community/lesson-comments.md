---
title: How to moderate lesson comments in RootWright LMS
description: "Approve, reply to, mark as spam or delete the comments students post under lessons in RootWright LMS, and choose whether comments need approval."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# How to moderate lesson comments in RootWright LMS

Enrolled students can discuss each lesson in the comments under it. In RootWright LMS, approve, reply to, or clean up those comments under **Community → Lesson comments**.

![The Lesson comments screen with one comment waiting](/images/community/lesson-comments-01-list.jpg)

*Community → Lesson comments. The label next to the title counts what is waiting, for example **1 waiting**, or reads **All caught up**.*

## Moderate comments

::: steps
1. Go to **Community → Lesson comments**. The **Pending** tab lists new comments that need your approval.
2. Pick a course in **All courses** to narrow the list.
3. Each row shows the author, the date, the lesson and course, and the comment. Its icons are **View**, **Approve** and **Trash**.
4. Click **View** to open the **Comment** window. It has **Open lesson**, which shows the comment in place, and the buttons **Approve**, **Reply**, **Spam** and **Trash**.
5. To reply, click **Reply**, write your answer and click **Send reply**. A "Reply posted" message confirms it.
:::

![The Comment window with Approve, Reply, Spam and Trash](/images/community/lesson-comments-02-detail.jpg)

*The **Comment** window. **Reply** and **Spam** are only here, not on the row.*

## The tabs

| Tab | Shows |
|---|---|
| **Pending** | New comments waiting for approval. |
| **Approved** | The comments learners see under each lesson. |
| **Spam** | Comments you marked as spam, kept in case you change your mind. |
| **Trash** | Comments you trashed, kept so you can restore them. |

Other actions appear where they apply: **Unapprove** hides an approved comment again, **Back to pending** restores a comment from spam or trash, and **Delete permanently** removes it. **Delete permanently** asks "Delete this comment permanently?" first. It can't be restored, and replies to it move up a level.

## Change how comments work

Go to **Settings → Courses & lessons → Reviews & comments** and set **Lesson comments**:

- **Hold for approval**: comments wait on the **Pending** tab. The default.
- **Publish immediately**: comments show as soon as they are posted.
- **Turn lesson comments off**: students cannot comment.

## What students see

Under each lesson, enrolled students see **Comments** with a box that reads "Ask or share something about this lesson…" and a **Post** button. Staff can always read and post. A student can read and post when they are enrolled in a course that contains the lesson, and the lesson is open to them.

::: info For developers
From RootWright LMS 1.0.0 (extension API 2.65.0), add-ons can add their own parts to the comment box: extra actions, a footer, items in the composer, or a replacement for the comment body. These spots are empty unless an add-on fills them.
:::

## Related

- [Course reviews](/community/reviews)
- [Course Q&A](/community/qa)
