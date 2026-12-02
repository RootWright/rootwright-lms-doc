---
title: RootWright LMS hooks and filters for developers
description: "The actions and filters RootWright LMS fires: enrollment, progress, certificates, email, payments and settings hooks, with the arguments they pass and examples to extend the plugin."
plan: Free + Pro
tested_with: RootWright LMS 1.0.0 (Free), 1.0.0 (Pro)
last_verified: 2026-12-02
---

# RootWright LMS hooks and filters for developers

RootWright LMS fires WordPress actions (`do_action`) and filters (`apply_filters`) at the moments that matter to a learning site: enrollment, progress, certificates, email and payments. Every hook name starts with `rootwright_lms_`. Most Pro hooks start with `rootwright_lms_pro_`; the seat-pack hooks use `rootwright_lms_seat_`.

::: warning Coverage
Free fires about 290 distinct action and filter names, and Pro adds its own. This page lists the most useful ones by purpose. Check the call site for the full argument list, because not every hook has a doc block.
:::

## Enrollment and access

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_enrollment_created` | Action | The enrollment, the student ID and the course ID. |
| `rootwright_lms_enrollment_granted` | Action | The enrollment, the source and a reference. |
| `rootwright_lms_enrollment_revoked` | Action | Same as granted. |
| `rootwright_lms_enrollment_expired` | Action | The expired enrollment. |
| `rootwright_lms_course_enrollment_open` | Filter | Whether a course accepts new enrollments. |
| `rootwright_lms_lessons_in_course` | Filter | `[]`, the course ID and lesson IDs the outline does not have. Return the IDs an add-on attaches to the course, so the lesson policy lets them through. |

## Progress and grading

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_lesson_completed` | Action | The user ID, course ID and lesson ID. |
| `rootwright_lms_course_completed` | Action | The course completion record. |
| `rootwright_lms_quiz_graded` | Action | The quiz attempt. |
| `rootwright_lms_submission_graded` | Action | The assignment submission. |
| `rootwright_lms_course_lessons_changed` | Action | Fires when a course's lessons change. |

## Certificates

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_certificate_issued` | Action | The issuance, the user ID and the course ID. |
| `rootwright_lms_certificate_criteria_met` | Filter | Whether the criteria for a certificate are met. |
| `rootwright_lms_can_view_certificate` | Filter | Whether the viewer may see a certificate. |

## Accounts

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_user_registered` | Action | The new user. |
| `rootwright_lms_user_logged_in` | Action | The user. |
| `rootwright_lms_login_failed` | Action | The attempt. |
| `rootwright_lms_password_reset_requested` and `_completed` | Action | The user. |
| `rootwright_lms_profile_updated` | Action | The WordPress user ID and the list of shared profile fields that changed. Fires once per save. |
| `rootwright_lms_role_opens_wp_admin` | Filter | Whether a teacher or learner may stay in the rest of wp-admin (default: they can `edit_posts`), and the user ID. Without it they are sent to the dashboard from all of wp-admin. Administrators are never redirected. |
| `rootwright_lms_screen_caps` | Filter | The capabilities that open an admin screen. Pro adds `rootwright_lms_use_ai`. |

## Email

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_email_sent` | Action | The message. |
| `rootwright_lms_email_failed` | Action | The message and the error. |
| `rootwright_lms_email_should_send` | Filter | Whether to send an email. |
| `rootwright_lms_email_recipients` | Filter | The recipient list. |
| `rootwright_lms_email_subject` and `rootwright_lms_email_body` | Filter | The subject and body text. |

## Announcements and grades

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_announcement_default_channels` | Filter | `[]`. Return the channel keys a new announcement starts with switched on (API 2.67.0). |
| `rootwright_lms_student_grades_overview` | Filter | The courses listed on the learner's **Grades** page, and the signed-in learner's ID. |

## Lesson payload and video

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_lesson_payload` | Filter | The lesson data sent to the player. |
| `rootwright_lms_allowed_embed_hosts` | Filter | Hostnames allowed in lesson embeds. |
| `rootwright_lms_upload_max_bytes` | Filter | The upload limit. |
| `rootwright_lms_bunny_embed_url` | Filter | The Bunny.net player URL. |
| `rootwright_lms_video_playback_descriptor` | Filter | The playback details, including the watermark. |

## Payments and purchase (Pro)

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_pro_payment_completed` | Action | The payment. |
| `rootwright_lms_pro_payment_failed` | Action | The payment. |
| `rootwright_lms_pro_refund_recorded` | Action | The refund. |
| `rootwright_lms_pro_subscription_renewed` | Action | The subscription. |
| `rootwright_lms_fluentcart_purchase_url` | Filter | The purchase link for a FluentCart product. |
| `rootwright_lms_fluentcart_price_label` | Filter | The price text shown for a FluentCart product. |
| `rootwright_lms_single_course_buy_options` | Filter | `''`, the course and the page state. Return extra markup for other ways to buy, shown under the enrol control on the course page. Pro uses it for **Buy for your team**. |
| `rootwright_lms_discount_item_course` | Filter | `0`, the order-line item type and item ID. Return the course a non-course line counts as, so course coupons apply to it. |
| `rootwright_lms_discount_course_line_types` | Filter | `['course']`. Order-line types whose item counts toward a coupon's **Uses per course**. |
| `rootwright_lms_order_line_is_post` | Filter | `true` and the item type. Return `false` for an add-on line whose item ID is not a WordPress post. |
| `rootwright_lms_store_product_item_types` | Filter | Post types that can link to a store product, mapped to their item type. |
| `rootwright_lms_pro_student_nudged` | Action | The student ID and the ID of the person who sent the nudge. |

## Seat packs (Pro)

A team is the pair (buyer user ID, course ID). The read filters are registered while seat packs are on.

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_seat_team` | Filter | `null`, owner ID, course ID. Returns `{owner, course_id, name, course_title, state, member_ids}`, where `state` is `active`, `orphaned` or `ended`. |
| `rootwright_lms_seat_teams` | Filter | `[]`. Returns every team as `{owner, course_id}`. |
| `rootwright_lms_seat_team_progress` | Filter | `[]`, owner ID, course ID. Returns active members as `{user_id, name, done, total, finished, last_active}`. No scores or grades. |
| `rootwright_lms_seat_team_url` | Filter | `''` and the course ID. Returns the learner's **My team** page for that course. |
| `rootwright_lms_seat_notice` | Filter | The text telling a member what their team can see, the team, owner ID and course ID. Add to it if your plugin shows the team more. |
| `rootwright_lms_seat_group_changed` | Action | Owner ID and course ID, after a pack is bought or refunded. |
| `rootwright_lms_seat_group_renamed` | Action | Owner ID and course ID, after the buyer saves a team name. |
| `rootwright_lms_seat_member_joined` | Action | Owner ID, course ID and the member's user ID. |
| `rootwright_lms_seat_member_left` | Action | Owner ID, course ID and the member's user ID, after they leave or are removed. |

## Translations and secrets

| Hook | Type | Passes |
|---|---|---|
| `rootwright_lms_translation_created` | Action | The new translation's post ID and the original's ID, once WPML or Polylang links them. |
| `rootwright_lms_seal_stored_secrets` | Action | How many core settings were encrypted at rest. Seal your add-on's own stored credentials here. |

## Extension registries

These actions let add-ons register their own pieces. Pass a registry or class object.

- `rootwright_lms_register_addons`
- `rootwright_lms_register_settings_panels`
- `rootwright_lms_register_stream_providers`
- `rootwright_lms_register_storage_drivers`
- `rootwright_lms_register_purchase_providers`
- `rootwright_lms_pro_register_gateways`
- `rootwright_lms_pro_register_purchasables` registers an item type the Pro checkout can sell. An item type from another plugin, whose items are not LMS posts, implements `AddonPurchasable`: `handleFor()` and `idForHandle()` for an unguessable, uuid-shaped checkout handle, `purchaseUrl()` for where the buyer lands after paying, `noun()` for the checkout summary's first word, and `fromLine()` to rebuild the item from a paid order line.

## Admin and learner app slots

Add-ons extend the React screens through named slots on `window.RootWrightLMS`. Check `RootWrightLMS.apiVersion` before using a newer one. The current extension API is 2.68.0.

| Version | Added |
|---|---|
| 2.64.0 | HeroUI's `TimeField` on the published component list. |
| 2.65.0 | Lesson comment slots: `lesson-comments/actions`, `lesson-comments/footer`, the `lesson-comments/body` replacement, and a composer slot between the text box and **Post**. |
| 2.66.0 | `student-settings/profile`: a card in the learner's **Settings**, above the Study section. Entries get the `GET profile` payload as `profile`. |
| 2.67.0 | `top-navbar/student-actions`: a control in the learner's top bar, before the theme switcher, such as a notification bell. Entries get no props. Also the `rootwright_lms_announcement_default_channels` filter. |
| 2.68.0 | `setContentLanguage` on `ui`, so an add-on editor opened on a translated post sends that language with its requests. Question editors registered on `quiz-builder/question-types` are told when the lesson is a translation. |

## Example: react when a course is completed

```php
add_action( 'rootwright_lms_course_completed', function ( $completion ) {
	// Your code, such as posting to a Slack channel.
}, 10, 1 );
```

## Example: change the Bunny.net player URL

```php
add_filter( 'rootwright_lms_bunny_embed_url', function ( $url ) {
	return $url;
} );
```

## Example: set the Google redirect URI on a local site

Google accepts redirect URIs only on public domains. A filter can point the Google connection at a public staging domain:

```php
add_filter( 'rootwright_lms_pro_google_redirect_uri', function () {
	return 'https://staging.example.com/wp-json/rootwright-lms/v2/integrations/google/callback';
} );
```

## Related

- [REST API reference](/developers/rest-api).
- [Templates and overrides](/developers/templates).
