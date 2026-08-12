---
title: "Admin-AJAX Endpoints"
description: "FluentPlayer's admin-ajax.php actions — the public frontend entry points for email capture, unlock, behavior pings, and progression."
---

# Admin-AJAX Endpoints

Not everything FluentPlayer exposes is a REST route. The **frontend runtime talks to `wp-admin/admin-ajax.php`**, not to `/wp-json/fluent-player/v2/`. These actions are where email capture, password unlock, milestone/layer behavior reporting, analytics pings and course progression actually happen.

**Six of the seven are registered `nopriv`**, meaning logged-out visitors can call them; only `fluent_player_progression` is logged-in-only, and that is deliberate. They are the only public entry points most integrators need.

::: tip These are the endpoints behind the documented filters
[Email hooks](/hooks/email) and [Unlock hooks](/hooks/unlock) describe filters that fire *inside* `fluent_player_email_submit` and `fluent_player_unlock`. This page names the endpoints those filters run in.
:::

## Summary

All requests go to `POST <site>/wp-admin/admin-ajax.php` with an `action` field.

| Action | `nopriv` | Nonce action | Handler |
|---|---|---|---|
| `fluent_player_email_submit` | **yes** | per-target (see below) | `app/Hooks/Handlers/EmailCollectionHandler.php` |
| `fluent_player_unlock` | **yes** | `fluent_player_frontend` | `app/Hooks/Handlers/UnlockHandler.php` |
| `fluent_player_get_media_data` | **yes** | `fluent_player_frontend` | `app/Blocks/FluentCommunityMediaBlock.php` |
| `fluent_player_media_milestone` | **yes** | `fluent_player_behavior` | `MediaMilestoneHandler.php` |
| `fluent_player_layer_event` | **yes** | `fluent_player_behavior` | `LayerEventHandler.php` |
| `fluent_player_track_event` **(Pro)** | **yes** | per-media (see below) | Pro `app/Hooks/Handlers/AnalyticsHandler.php` |
| `fluent_player_progression` | **no — logged-in only by design** | `fluent_player_frontend` | `app/Hooks/Handlers/ProgressionHandler.php` |

### Nonce actions are not uniform

There is no single site-wide AJAX nonce. Four schemes are in play:

| Scheme | Used by | Value |
|---|---|---|
| `fluent_player_frontend` | unlock, media-data, progression | Minted with `wp_create_nonce('fluent_player_frontend')` and shipped in the localized player config. |
| `fluent_player_behavior` | milestone, layer-event | `AbstractBehaviorHandler::NONCE_ACTION`. |
| per-target email nonce | email submit | `fluent_player_email_submit:preset:<mediaId>:<presetSlug>` or `fluent_player_email_submit:layer:<mediaId>:<layerId>`. |
| per-media analytics nonce | track event **(Pro)** | `fluent_player_track_event:<mediaId>`. |

---

## `fluent_player_email_submit` (public)

Writes a row to the `flp_email_collections` table and fans the address out to the configured email providers. Registered at `app/Hooks/Handlers/EmailCollectionHandler.php`; the handler is `EmailCollectionHandler::submit()`.

### Parameters

| Param | Required | Notes |
|---|---|---|
| `action` | yes | `fluent_player_email_submit` |
| `nonce` | yes | Per-target — see the table above. Mismatch → *"Invalid request"*. **Verified last**, see below. |
| `email` | yes | Sanitized with `sanitize_email`; must pass `FILTER_VALIDATE_EMAIL`. |
| `media_id` | yes | Integer; empty → *"Media ID is required"*. |
| `type` | no | `preset` (default) or `layer`. Anything else → *"Invalid type"*. |
| `preset_slug` | when `type=preset` | Required; must resolve to a known preset, else *"Invalid preset"*. |
| `layer_id` | when `type=layer` | Required; must resolve to a layer on that media, else *"Invalid layer"*. |
| `video_time` | no | Float, stored on the submission. |

`user_id`, `ip_address`, `browser` and `device` are derived server-side and cannot be spoofed by the client.

::: warning The nonce is verified **last**, after every other validation
`validateRequestData()` runs the `fluent_player/validate_email_submission` filter, then checks the email, `media_id`, `preset_slug` and `layer_id` — and only then computes the expected nonce action and calls `wp_verify_nonce()`.

Two consequences for anyone building on this endpoint:

- A caller with a **garbage nonce still receives field-level validation messages** (*"Invalid email address"*, *"Media ID is required"*, …). Do not treat any specific error text as proof the nonce was accepted; only *"Invalid request"* means the nonce failed, and only success means it passed.
- The expected nonce action is **derived from the submitted `type` / `media_id` / `preset_slug` / `layer_id`**, so the target must already be well-formed for the comparison to be meaningful. That is why the order is this way round, but it does mean a `fluent_player/validate_email_submission` callback runs on **unauthenticated input**. Treat `$data` there as hostile.
:::

### Rate limiting

Guests only — logged-in users are exempt. Default **3 attempts per 5 minutes** per IP + target, both filterable via `fluent_player/email_submission_rate_limit_max_attempts` and `fluent_player/email_submission_rate_limit_window`. Exceeding it throws with code `429`.

The limiter runs **after** `resolveCaptureSettings()` and `findExistingSubmission()` — a preset/media-settings lookup and a `flp_email_collections` query. Every request that gets past validation therefore costs two reads before it can be throttled.

### Response

Success — `wp_send_json_success`:

```json
{ "success": true, "data": { "message": "Email collected successfully" } }
```

If any provider reported a pending double-opt-in confirmation, the message becomes *"Please check your inbox to confirm your email address."*.

A repeat submission of the same address for the same target does **not** re-run the providers: it refreshes the stored context, replays the last provider log, and returns the plain success message.

Failure — `wp_send_json_error` with the exception message and its code clamped into 400–599, defaulting to 500:

```json
{ "success": false, "data": { "message": "Invalid email address" } }
```

See [Email hooks](/hooks/email) for the filters that run inside this flow (`fluent_player/pre_process_email_submit`, `fluent_player/validate_email_submission`, `fluent_player/raw_request_data`, `fluent_player/email_providers`, `fluent_player/submission_data`, `fluent_player/email_collected`).

---

## `fluent_player_unlock` (public)

Verifies a media password and, on success, sets the **HttpOnly per-media unlock cookie**. No token or HTML is returned, so nothing sensitive is exposed to JavaScript — the frontend simply reloads and the server renders the real player once the cookie validates (`app/Hooks/Handlers/UnlockHandler.php:11-16`).

### Parameters

| Param | Required | Notes |
|---|---|---|
| `action` | yes | `fluent_player_unlock` |
| `nonce` | yes | `fluent_player_frontend`. |
| `id` | yes | Media post id, `absint()`. |
| `password` | yes* | Not required when the post no longer needs a password. |

### Responses

| Status | Code | When |
|---|---|---|
| `403` | `bad_nonce` | Nonce check failed. |
| `404` | `not_found` | No such post, or its post type is not in `fluent_player/unlockable_post_types`. |
| `400` | `password_required` | Empty password. |
| `429` | `rate_limited` | `UnlockService::isRateLimited()`. |
| `403` | `incorrect` | Wrong password; also bumps the rate limiter. |
| `200` | — | `wp_send_json_success()` with **no payload**. The cookie is set via `UnlockService::sendUnlockCookie()`. |

A media that is already unlocked (`post_password_required()` false) returns bare success without checking the password at all.

See [Unlock hooks](/hooks/unlock).

---

## `fluent_player_get_media_data` (public)

Returns render-ready media data for the FluentCommunity portal, where the player is mounted client-side rather than server-rendered. Registered at `app/Blocks/FluentCommunityMediaBlock.php`; handler.

### Parameters

| Param | Required | Notes |
|---|---|---|
| `action` | yes | `fluent_player_get_media_data` |
| `nonce` | yes | `fluent_player_frontend`. |
| `media_id` | yes | `intval()`; falsy → `{"error": "Invalid media ID"}`. |
| `access_key` | for private media | Render-issued token. Required when the media is `private` and the caller cannot `read_post` it — see below. |

### Access control

This route is `nopriv` and its nonce is visible in portal page source, so anyone can call it. Three guards apply:

1. **Private media need an access key.** `isPrivateFetchAllowed()` lets the request through only when the post is not private, or the caller can `read_post`, or `UnlockService::validateAccessToken()` accepts the supplied key — so sequential media ids cannot be enumerated. A failed private fetch returns `403 {"error": "Media not found"}` and counts toward a per-IP brake (default **60**/window, filterable via `fluent_player/media_data_rate_limit`) that returns `429 {"error": "Too many requests"}` when tripped. Successful and ordinary published loads never count.
2. **Password-protected media** return `{"error": "This media is password protected."}` unless the unlock cookie validates.
3. **Signed CDN / DRM URLs are gated on `edit_post`.** Only a caller who can edit the media gets `settings` through the `fluent_player/player_settings` filter; everyone else gets the payload stripped of provider `config` blocks.

### Response

`wp_send_json($mediaData)` — the raw array from `MediaService::prepareMediaForFrontend($media, 'fluent-community')`, **not** wrapped in the `{success, data}` envelope.

::: danger Most failures on this endpoint are HTTP **200**
`wp_send_json()` defaults to a `200` status. Only two of the five failure paths pass an explicit status code, so a client that branches on the HTTP status will read four different errors as success:

| Failure | Status | Body |
|---|---|---|
| Bad or missing nonce | **200** | `{"error": "Invalid nonce"}` |
| Falsy `media_id` | **200** | `{"error": "Invalid media ID"}` |
| Media not visible | **200** | `{"error": "Media not found"}` |
| Private media, access key rejected | `403` | `{"error": "Media not found"}` |
| Too many rejected private fetches | `429` | `{"error": "Too many requests"}` |
| Password-protected, not unlocked | **200** | `{"error": "This media is password protected."}` |

Always branch on the presence of an `error` key, never on `response.ok` or `success === false`. Note also that the two "not found" bodies are identical by design — a rejected private fetch is indistinguishable from a genuinely missing media, which is what stops id enumeration.
:::

---

## `fluent_player_media_milestone` and `fluent_player_layer_event` (public)

Both extend `AbstractBehaviorHandler`, which supplies registration, security, rate limiting and locking. They report watch milestones and layer interactions so FluentCRM automations can fire.

::: warning Registered only when FluentCRM is active
Both the behavior module and the handlers bail unless `FLUENTCRM` is defined. Without FluentCRM these two actions **do not exist**, and a request to them gets WordPress's generic `0` response, not a FluentPlayer error.
:::

### Shared contract

| Constant | Value |
|---|---|
| Nonce action | `fluent_player_behavior` |
| Rate limit | **60 requests per minute per IP** |
| Lock TTL | **15 seconds** |
| Anonymous cookie | `flp_bhv_anon`, 6 hours |

Shared parameters:

| Param | Required | Notes |
|---|---|---|
| `action` | yes | `fluent_player_media_milestone` or `fluent_player_layer_event` |
| `nonce` | yes | `fluent_player_behavior`. |
| `media_id` | yes | `absint()`; falsy → `422` *"Invalid media"*. |

Shared guards, in the order `process()` actually runs them:

1. Nonce → `403` *"Security check failed"*.
2. **Same-origin check** on `Origin`/`Referer` → `403`. The `nopriv` nonce is a shared public value, so this is the real CSRF defence; when neither header is present the check falls back to the nonce alone.
3. Per-IP rate limit → `429` *"Too many requests"*.
4. `fluent_player/behavior_can_report` consent veto → `403` *"Reporting is disabled for this visitor"*.
5. `media_id` must be a non-zero `absint()` → `422` *"Invalid media"*.
6. **`armedFor($mediaId)`** — falsy short-circuits to `{"fired": 0, "reached": []}`.
7. Media must resolve via `Media::findVisible()` → `404` *"Invalid media"*.

::: warning Steps 6 and 7 are in that order — the arming check comes first
An unarmed media **never reaches the 404 branch**. A request naming a trashed, draft or otherwise non-visible media id gets a `200` with `{"fired":0,"reached":[]}` as long as the site is not armed for it. Do not use this endpoint to probe whether a media exists.
:::

A **per identity + media mutex** (an atomic row in `wp_options`) then serialises load → evaluate → save → emit, so two concurrent pings cannot double-emit the same milestone. The lock-loser returns the already-stored state with `fired: 0` instead of erroring.

The unarmed short-circuit at step 6 skips the media lookup, the identity resolution, the lock and the state row — but it is **not** free of DB work: the arming check reads a transient and rebuilds the whole arming map from its sources on a cold cache.

### `fluent_player_media_milestone`

Additional parameters (`app/Hooks/Handlers/MediaMilestoneHandler.php:27-45`):

| Param | Notes |
|---|---|
| `segments` | JSON array of watched intervals. **Capped at 5000 entries**, silently truncated. |
| `duration` | Client-reported duration, cross-checked against the server-known duration. |
| `ended` | Boolean, parsed with `FILTER_VALIDATE_BOOLEAN`. |

Response:

```json
{
  "success": true,
  "data": { "fired": 1, "reached": ["started:x", "q25:0.2500", "q50:0.5000"], "coverage": 0.5231 }
}
```

`fired` counts emitted events (always `0` for a visitor with neither a FluentCRM contact nor a user id — the state is still recorded so events catch up on identification), `reached` lists every milestone id fired so far, and `coverage` is the watched fraction rounded to 4 decimals.

A milestone id is always `"<key>:<boundary>"`, where `key` is `started`, `q25`, `q50`, `q75` or `completed` and `boundary` is a 4-decimal fraction or the literal `x` when there is none. Parse it; do not pattern-match on substrings.

::: tip `coverage` is absent when the lock is lost
`coverage` comes from the `extra` key that `evaluate()` returns. A request that loses the identity+media mutex skips `evaluate()` and falls back to `extraFromState()`, which `MediaMilestoneHandler` does not override — so the base `[]` is used and the response has `fired` and `reached` only. Read `coverage` defensively.
:::

### `fluent_player_layer_event`

Additional parameters (`app/Hooks/Handlers/LayerEventHandler.php:28-29`):

| Param | Notes |
|---|---|
| `crossed` | JSON array of `"<layerId>:<event>"` claims. **Capped at 50 entries.** `event` must be one of `seen`, `completed`, `skipped`. |

Claims are plausibility-checked before they count: `completed` and `skipped` require a prior `seen`, and an ad layer's `completed` cannot arrive faster than its skip offset allows, capped at 30 seconds. Hotspot layers are excluded entirely.

Response:

```json
{
  "success": true,
  "data": { "fired": 2, "reached": ["layer-1:seen", "layer-1:completed"] }
}
```

Every error from these two handlers — including the `403`/`422`/`429`/`404` guards above — goes through `wp_send_json_error(['message' => …], $code)`, so the message is nested, not top-level. An unhandled throwable is caught and reported as HTTP `500`:

```json
{ "success": false, "data": { "message": "An unexpected error occurred" } }
```

Successes are `wp_send_json_success()`-wrapped in the same way, which is why the two response samples above have a `data` key.

---

## `fluent_player_track_event` (public) **(Pro)**

Records a playback visit into `flp_visits`. Registered at Pro `app/Hooks/Handlers/AnalyticsHandler.php`, but **only when analytics is enabled in settings** — otherwise the action is not registered at all.

### Parameters

| Param | Required | Notes |
|---|---|---|
| `action` | yes | `fluent_player_track_event` |
| `nonce` | yes | Per-media: `fluent_player_track_event:<media_id>`. A missing nonce is rejected *before* any input processing. |
| `media_id` | yes | `intval`, validated `required\|integer`. |
| `duration` | yes | `floatval`, validated `required\|numeric\|min:0`, **capped at 86400** (24 h). |
| `percentage` | no | `intval`, validated `integer\|min:0\|max:100`, capped at 100. |

### Responses

| Status | When |
|---|---|
| `403` | Missing nonce, or nonce does not match `fluent_player_track_event:<media_id>`. |
| `429` | More than **30 requests per minute per IP**. |
| `422` | Validation failed — includes an `errors` bag. |
| `404` | `Media::findVisible()` returned nothing. |
| `500` | Unhandled exception. |
| `200` | `{"success": true, "data": {"message": "Visit recorded successfully"}}`. |

Note the ordering: the nonce is checked for **presence** first, but its **value** is only verified after `media_id` is known, because the expected action is per-media.

---

## `fluent_player_progression` (logged-in only)

Receives raw watched segments and returns a completion verdict, then fires `fluent_player/watch_recorded` so an LMS adapter (LearnDash first) can mark a step complete. Registered at `app/Hooks/Handlers/ProgressionHandler.php`.

::: warning No `nopriv` variant — this is deliberate
Only `wp_ajax_fluent_player_progression` is registered — completion is always per-user. A logged-out caller gets WordPress's `0` response, not a FluentPlayer error.
:::

### Parameters

| Param | Required | Notes |
|---|---|---|
| `action` | yes | `fluent_player_progression` |
| `nonce` | yes | `fluent_player_frontend`. |
| `media_id` | yes | `absint()`; must be a `fluent_player_media` post. |
| `segments` | no | JSON array of watched intervals; non-arrays become `[]`. **Capped at 5000 entries**, silently truncated. |
| `duration` | no | Client-reported duration, reconciled with the server-known duration. External providers (Bunny/Mux/Gumlet) store theirs under `<provider>.duration`. |
| `ended` | no | Boolean via `FILTER_VALIDATE_BOOLEAN`. |
| `muted_autoplay` | no | Boolean; flags evidence gathered during muted autoplay. |
| `course_id` | no | `absint()`, passed to the adapter as context. |
| `step_id` | no | `absint()`, passed to the adapter as context. |

### Responses

| Status | Code | When |
|---|---|---|
| `403` | `bad_nonce` | Nonce check failed. |
| `401` | `not_logged_in` | No current user. |
| `404` | `not_found` | Media missing or wrong post type. |
| `200` | — | Verdict payload. |

```json
{
  "success": true,
  "data": {
    "verdict": { },
    "durationSource": "server"
  }
}
```

`durationSource` tells you which duration the verdict was computed against — useful when a client-reported duration disagrees with the stored one.
