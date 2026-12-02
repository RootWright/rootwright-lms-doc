---
title: RootWright LMS REST API reference
description: "The RootWright LMS REST API: the rootwright-lms/v2 namespace, how requests are authenticated with cookies and nonces or bearer tokens, and the main route groups for courses, lessons, students and commerce."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# RootWright LMS REST API reference

RootWright LMS exposes its admin and learner screens through a REST API at `/wp-json/rootwright-lms/v2/`. Use it to read and change courses, lessons, students and settings from your own code or from an AI agent.

::: warning Coverage
This page lists the route groups and the authentication rules. Free and Pro together register about 600 routes under `rootwright-lms/v2` on the test site. Per-route parameter tables are not written yet. Read the controller for the route you need.
:::

## Base URL and namespace

- Core routes: `https://yoursite.com/wp-json/rootwright-lms/v2/`.
- Fast lane routes for the learner player: `https://yoursite.com/wp-json/rootwright-lms/fast/v1/`.

## Authentication

**Logged-in admin or learner (default).** Send the WordPress REST nonce in the `X-WP-Nonce` header along with the logged-in cookie. The site sends the nonce to its own screens, so the browser does this for you. Requests with an invalid nonce are rejected.

**Public routes.** Some routes need no login, such as listing public courses (`public/courses`), public profiles (`public/profiles/{type}`), course reviews and ratings, checking a certificate (`public/certificates/verify`) and Open Badges documents (`public/open-badges/...`, Pro). Gateway webhooks and email links that carry a signed token are public too, and check the signature or token themselves.

**Bearer tokens for AI clients (Pro).** RootWright LMS Pro exposes a Model Context Protocol endpoint at `/wp-json/rootwright-lms/v2/mcp`. Create a token under **Teaching → Agent access**, then send it as `Authorization: Bearer <token>`. Tokens are stored as hashes, expire after 30, 90 or 365 days, and carry scopes (`courses:read`, `courses:write`, `students:read`). `courses:write` does not imply `courses:read`. Each token is limited to 120 calls a minute. The endpoint needs HTTPS unless you set the `rootwright_lms_mcp_allow_insecure` filter, and it answers only while **Enable agent access** is on. See [Agent access](/ai/agent-access).

Application passwords work through WordPress's default REST authentication. The plugin does not turn them off.

## Permission levels

| Level | Who can call it |
|---|---|
| Public | Anyone. |
| Authenticated | Any logged-in user. |
| Student | Users with the student role, or a super admin. |
| Instructor | Instructors, or a super admin. Calling an instructor route also updates the instructor's last-active time. |
| Admin | Super admins (the `manage_options` capability). |
| AI (Pro) | Administrators, and instructors while **Let instructors use AI** is on and their role has **Use AI tools** (`rootwright_lms_use_ai`). Used by the routes that spend the site's AI key. |

Object-level checks, such as whether an instructor owns a course, run inside the controller.

## Route groups

Paths are relative to `/wp-json/rootwright-lms/v2/`. The level is the route's policy; object checks run inside the controller.

| Group | Examples | Level |
|---|---|---|
| Public catalogue | `public/courses`, `public/profiles/{type}`, `public/profiles/{type}/{slug}`, `public/courses/{id}/reviews`, `public/courses/{id}/rating`, `public/certificates/verify` | Public |
| Public account | `public/auth/login`, `public/auth/lost-password`, `public/auth/reset-password`, `public/register-user`, `public/instructor-applications`, `public/validate-coupon`, `public/email-unsubscribe` | Public |
| Courses | `courses`, `courses/{id}`, `courses/{id}/duplicate`, `courses/{id}/instructors`, `courses/{id}/skill-map` | Instructor |
| Lessons | `lessons`, `lessons/{id}`, `lessons/{id}/video`, `lessons/{id}/quiz-settings`, `lessons/{id}/recall-items` | Instructor |
| Topics and taxonomy | `topics`, `categories`, `tags` | Instructor (read), Admin (write) |
| Students and people | `students`, `students/bulk/enroll`, `admin/people/add`, `admin/students/{uid}/overview`, `admin/instructors`, `admin/instructor-applications` | Admin |
| Student learning | `student/courses`, `student/lessons/{c}/{l}/progress`, `student/quiz-attempts`, `student/today`, `student/grades`, `student/notes`, `student/recall`, `student/study-plans` | Student |
| Enrollment | `enrollments/courses/{id}` | Authenticated |
| Grading | `submissions/{id}/grade`, `quiz-attempts/{id}/answers/{q}/grade` | Instructor |
| Announcements and Q&A | `announcements`, `student/announcements`, `student/channels`, `course-qa`, `lesson-comments` | Instructor, Authenticated |
| Certificates | `certificates/generate`, `certificates/course/{cid}`, `certificates/{issuanceId}`, `certificate-studio`, `certificate-signoffs` | Authenticated with object checks; studio is Admin |
| Commerce (Admin) | `admin/orders`, `discounts`, `admin/course-products`, `admin/currency` | Admin |
| Settings and site | `admin/settings/panel/{panel}`, `settings`, `admin/emails`, `admin/pages`, `admin/teacher-permissions`, `admin/setup`, `admin/migrator` | Admin |
| Media and video | `upload`, `storage/browse/{driver}`, `stream/videos`, `stream/providers` | Instructor; provider settings are Admin |
| Payments (Pro) | `payments/intents`, `payments/{uuid}/complete`, `payments/{uuid}/return`, `webhooks/{gateway}` | Authenticated; return and webhooks are public |
| Subscriptions, invoices and transactions (Pro) | `subscriptions`, `invoices`, `admin/subscriptions`, `admin/invoices`, `admin/transactions`, `admin/webhook-events`, `admin/tax-rates` | Authenticated, Admin |
| VAT correction (Pro) | `GET` and `POST admin/orders/{id}/vat-correction` | Admin |
| Bundles (Pro) | `admin/bundles` | Instructor |
| Seat packs (Pro) | `courses/{course_id}/seat-packs`, `seat-groups`, `seat-groups/{course}/invites`, `seat-groups/{course}/members/{member}`, `seat-membership/{course}`, `seat-invites/{token}/accept`, `public/seat-invites/{token}`, `admin/seat-groups` | Instructor (packs), Authenticated (buyer and member), Admin (list) |
| Study plans (Pro) | `study-plans`, `student/study-plans`, `study-plan-calendar` | Instructor, Student; the calendar feed is public |
| Meetings (Pro) | `meetings/providers`, `meetings/{lesson_id}`, `integrations/google/callback` | Instructor; callback is public |
| CRM (Pro) | `crm` | Admin |
| AI (Pro) | `ai/providers`, `ai/courses/generate`, `ai/jobs/{uuid}`, `ai/assistant`, `ai/agent`, `ai/skills`, `ai/submissions`, `ai/usage` | AI, Instructor, Admin |
| Agent access (Pro) | `mcp` | Bearer token |
| Open Badges (Pro) | `public/open-badges/issuer`, `public/open-badges/achievements/{courseId}`, `public/open-badges/credentials/{code}` | Public |
| Fast lane (learner player) | `fast/v1/access.check`, `fast/v1/lesson.read`, `fast/v1/position.write` under `rootwright-lms/` | Student |

## Example: list public courses

```bash
curl "https://yoursite.com/wp-json/rootwright-lms/v2/public/courses?per_page=5"
```

The route needs no authentication. Replace `yoursite.com` with your domain.

## Example: create a course as an admin

```bash
curl -X POST "https://yoursite.com/wp-json/rootwright-lms/v2/courses" \
  -u "admin:APPLICATION_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"course_name":"Intro to Watercolor Painting","status":"draft"}'
```

`course_name` and `status` are required. The caller must be an administrator or have the teacher role. Create an application password under **Users → Profile** in WordPress.

## Errors

Errors use the standard WordPress REST error shape with a `code`, a `message` and a `data.status`. Common ones:

- `403` when the caller's role does not include the permission for the route.
- `404` when a course, lesson or student ID does not exist.
- `422` when a validation rule fails. The message names the field.
- `429` when a rate limit applies, such as bulk CSV imports.

## Related

- [Hooks and filters](/developers/hooks-and-filters).
- [Shortcodes and blocks](/developers/shortcodes-and-blocks).
- [Agent access (MCP)](/ai/agent-access).
