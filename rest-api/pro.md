---
title: "Pro REST Surface"
description: "The 102 REST routes FluentPlayer Pro adds — storage providers, analytics, playlists, licensing, and the three unauthenticated routes."
---

# Pro REST Surface

FluentPlayer Pro registers **102 REST routes**: 99 inside **11 prefixed groups**, plus **3 unprefixed public routes** declared at the top level of the routes file. They sit on the same base namespace as free — `/wp-json/fluent-player/v2/`. Together with the [45 free routes](/rest-api/#free-route-groups-45-routes-9-groups) that is **147 routes** in total.

The 11 prefixes and their route counts: `bunny/stream` 10, `bunny/storage` 5, `r2` 6, `cloudflare-stream` 6, `mux` 26 (two groups), `gumlet` 9, `media` 6 (two groups), `settings/license` 3, `presets` 3, `analytics` 17, `playlist` 8.

All routes below come from Pro `app/Http/Routes/api.php`.

::: danger Three of these routes have no policy — no capability is checked
They are declared outside any `withPolicy()` group, so **the router runs no authorization at all**. Anyone on the internet can reach them.

| Method | Path | Handler | Verification |
|---|---|---|---|
| `GET` | `bunny/storage/stream` | `BunnyCDNStorageController@streamVideo` | None — public by design |
| `POST` | `cloudflare-stream/webhook` | `CloudflareStreamController@handleWebhook` | `Webhook-Signature` header |
| `POST` | `mux/webhook` | `MuxController@handleWebhook` | `Mux-Signature` header |

`bunny/storage/stream` is intentional — it streams video bytes to ordinary site visitors, so it cannot require a capability.

The two webhooks are provider callbacks. They are not capability-gated because the caller is Cloudflare or Mux, not a WordPress user; their authenticity rests entirely on **signature verification inside the controller**, not on the router. If you fork or wrap either handler, that signature check is the only thing standing between the internet and your asset state.
:::

## Capability map

| Policy | Capability | Prefixes |
|---|---|---|
| `\FluentPlayer\App\Http\Policies\MediaPolicy` | `edit_others_posts` | `bunny/stream`, `bunny/storage`, `r2`, `cloudflare-stream`, `mux` (media ops), `gumlet`, `media` |
| `\FluentPlayer\App\Http\Policies\SettingsPolicy` | `manage_options` | `mux` (infrastructure), `settings/license` |
| `FluentPlayerPro\App\Http\Policies\AnalyticsPolicy` | `manage_options` | `analytics` |
| `FluentPlayerPro\App\Http\Policies\PlaylistPolicy` | `edit_others_posts` | `playlist` |
| `FluentPlayerPro\App\Http\Policies\PresetPolicy` | `manage_options` | `presets` (writes) |
| *(none)* | **no check** | the three public routes above |

Pro reuses the **free** `MediaPolicy` and `SettingsPolicy` classes by fully-qualified name, so a site that filters `fluent_player/authoring_capability` shifts every Pro `MediaPolicy` route at the same time. See [Authentication](/rest-api/#authentication).

::: warning The Mux capability split is a real trap
The `mux` prefix is registered **twice**, with two different policies:

- **Media operations** (assets, uploads, tracks, live-stream CRUD, delivery usage, captions) — `MediaPolicy`, so **`edit_others_posts`**. An Editor can create and delete Mux assets.
- **Sensitive infrastructure** (signing keys, playback restrictions, live stream-key reset) — `SettingsPolicy`, so **`manage_options`**.

The escalation is deliberate: signing keys sign playback tokens, a stream-key reset disrupts a live stream, and playback restrictions control who can play. Those must not fall under the editor-level authoring gate.

Because both groups share the `mux/` prefix, you cannot infer the capability from the URL. `GET mux/live-streams` needs `edit_others_posts`; `POST mux/live-streams/{id}/reset-stream-key` needs `manage_options`.
:::

---

## Bunny Stream — `bunny/stream`

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **10 routes**

| Method | Path | Handler |
|---|---|---|
| `GET` | `/libraries` | `BunnyCDNController@getLibraries` |
| `GET` | `/videos` | `BunnyCDNController@getVideos` |
| `POST` | `/videos` | `BunnyCDNController@createVideo` |
| `POST` | `/videos/upload` | `BunnyCDNController@uploadVideo` |
| `PUT` | `/videos/{id}` | `BunnyCDNController@updateVideo` |
| `DELETE` | `/videos/{id}` | `BunnyCDNController@deleteVideo` |
| `GET` | `/collections` | `BunnyCDNController@getCollections` |
| `POST` | `/collections` | `BunnyCDNController@createCollection` |
| `PUT` | `/collections/{id}` | `BunnyCDNController@updateCollection` |
| `DELETE` | `/collections/{id}` | `BunnyCDNController@deleteCollection` |

## Bunny Storage — `bunny/storage`

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **5 routes + 1 public**

| Method | Path | Handler |
|---|---|---|
| `GET` | `/videos` | `BunnyCDNStorageController@listVideos` |
| `POST` | `/videos/upload` | `BunnyCDNStorageController@uploadVideo` |
| `DELETE` | `/videos/delete` | `BunnyCDNStorageController@deleteVideo` |
| `GET` | `/video` | `BunnyCDNStorageController@getVideo` |
| `POST` | `/directories` | `BunnyCDNStorageController@createDirectory` |
| `GET` | `/stream` | `BunnyCDNStorageController@streamVideo` | **PUBLIC, no policy** |

`bunny/storage/stream` is declared standalone, outside the group — that is why it inherits no policy.

## Cloudflare R2 — `r2`

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **6 routes**

Server-proxied upload plus browse/CRUD over existing objects.

| Method | Path | Handler |
|---|---|---|
| `POST` | `/upload` | `R2Controller@uploadVideo` |
| `GET` | `/objects` | `R2Controller@listObjects` |
| `POST` | `/folder` | `R2Controller@createFolder` |
| `POST` | `/folder/rename` | `R2Controller@renameFolder` |
| `DELETE` | `/folder` | `R2Controller@deleteFolder` |
| `DELETE` | `/object` | `R2Controller@deleteObject` |

## Cloudflare Stream — `cloudflare-stream`

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **6 routes + 1 public**

Direct-creator upload, status poll, browse existing.

| Method | Path | Handler |
|---|---|---|
| `POST` | `/uploads` | `CloudflareStreamController@createUpload` |
| `POST` | `/upload` | `CloudflareStreamController@uploadFromWpMedia` |
| `GET` | `/videos` | `CloudflareStreamController@listVideos` |
| `GET` | `/videos/{id}` | `CloudflareStreamController@getVideoStatus` |
| `POST` | `/videos/{id}/rename` | `CloudflareStreamController@renameVideo` |
| `DELETE` | `/videos/{id}` | `CloudflareStreamController@deleteVideo` |
| `POST` | `/webhook` | `CloudflareStreamController@handleWebhook` | **PUBLIC, no policy** |

Note `POST /uploads` (plural) and `POST /upload` (singular) are different endpoints: the first creates a direct-creator upload URL, the second uploads an existing WordPress attachment server-side.

## Mux — media operations

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **18 routes**

| Method | Path | Handler |
|---|---|---|
| `GET` | `/assets` | `MuxController@getAssets` |
| `GET` | `/assets/{id}` | `MuxController@getAsset` |
| `POST` | `/assets` | `MuxController@createAsset` |
| `PUT` | `/assets/{id}` | `MuxController@updateAsset` |
| `DELETE` | `/assets/{id}` | `MuxController@deleteAsset` |
| `PUT` | `/assets/{id}/mp4-support` | `MuxController@updateMp4Support` |
| `POST` | `/uploads` | `MuxController@createUpload` |
| `POST` | `/uploads/from-attachment` | `MuxController@uploadFromAttachment` |
| `GET` | `/uploads/{id}` | `MuxController@getUploadStatus` |
| `POST` | `/assets/{id}/tracks` | `MuxController@createTrack` |
| `DELETE` | `/assets/{assetId}/tracks/{trackId}` | `MuxController@deleteTrack` |
| `POST` | `/assets/{assetId}/tracks/{trackId}/generate-subtitles` | `MuxController@generateSubtitles` |
| `GET` | `/live-streams` | `MuxController@getLiveStreams` |
| `POST` | `/live-streams` | `MuxController@createLiveStream` |
| `GET` | `/live-streams/{id}` | `MuxController@getLiveStream` |
| `DELETE` | `/live-streams/{id}` | `MuxController@deleteLiveStream` |
| `GET` | `/delivery-usage` | `MuxController@getDeliveryUsage` |
| `GET` | `/assets/{id}/captions` | `MuxController@getAssetCaptions` |

## Mux — sensitive infrastructure

**Policy:** `SettingsPolicy` · **Capability:** `manage_options` · **8 routes**

Same URL prefix, stricter gate. See the warning above.

| Method | Path | Handler |
|---|---|---|
| `POST` | `/signing-keys/generate` | `MuxController@createAndStoreSigningKey` |
| `GET` | `/signing-keys` | `MuxController@getSigningKeys` |
| `POST` | `/signing-keys` | `MuxController@createSigningKey` |
| `DELETE` | `/signing-keys/{id}` | `MuxController@deleteSigningKey` |
| `POST` | `/live-streams/{id}/reset-stream-key` | `MuxController@resetStreamKey` |
| `GET` | `/playback-restrictions` | `MuxController@getPlaybackRestrictions` |
| `POST` | `/playback-restrictions` | `MuxController@createPlaybackRestriction` |
| `DELETE` | `/playback-restrictions/{id}` | `MuxController@deletePlaybackRestriction` |

## Mux — webhook

**Policy:** none · **1 route**

| Method | Path | Handler |
|---|---|---|
| `POST` | `mux/webhook` | `MuxController@handleWebhook` | **PUBLIC, no policy**, verified via `Mux-Signature` |

## Gumlet — `gumlet`

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **9 routes**

| Method | Path | Handler |
|---|---|---|
| `GET` | `/assets` | `GumletController@getVideos` |
| `GET` | `/assets/{id}` | `GumletController@getVideo` |
| `GET` | `/assets/{id}/status` | `GumletController@getStatus` |
| `POST` | `/upload` | `GumletController@createUpload` |
| `POST` | `/assets/{id}/rename` | `GumletController@renameVideo` |
| `DELETE` | `/assets/{id}` | `GumletController@deleteVideo` |
| `POST` | `/live` | `GumletController@createLive` |
| `GET` | `/live/{id}` | `GumletController@getLiveStatus` |
| `DELETE` | `/live/{id}` | `GumletController@deleteLive` |

## `media` prefix extensions

**Policy:** `MediaPolicy` · **Capability:** `edit_others_posts` · **6 routes**

Pro extends the free [`media`](/rest-api/media) prefix with two separate groups.

**Subtitles** — 5 routes:

| Method | Path | Handler |
|---|---|---|
| `POST` | `/{id}/subtitles` | `SubtitleController@uploadSubtitle` |
| `DELETE` | `/{id}/subtitles/{subtitleId}` | `SubtitleController@removeSubtitle` |
| `GET` | `/{id}/youtube-captions` | `SubtitleController@getYouTubeCaptions` |
| `POST` | `/{id}/youtube-captions` | `SubtitleController@importYouTubeCaptions` |
| `POST` | `/{id}/youtube-storyboard` | `SubtitleController@generateYouTubeStoryboard` |

**Timed content** — 1 route:

| Method | Path | Handler |
|---|---|---|
| `PUT` | `/{id}/timed-content` | `TimedContentController@updateTimedContent` |

Timed content — not interactive layers — is the Pro-only part of the overlay stack. All `layer/*` routes are free; see [Layers](/rest-api/layers).

## License — `settings/license`

**Policy:** `SettingsPolicy` · **Capability:** `manage_options` · **3 routes**

| Method | Path | Handler |
|---|---|---|
| `GET` | `/` | `LicenseController@getLicenseDetails` |
| `POST` | `/` | `LicenseController@activateLicense` |
| `DELETE` | `/` | `LicenseController@deactivateLicense` |

## Presets — writes {#presets-writes}

**Policy:** `FluentPlayerPro\App\Http\Policies\PresetPolicy` · **Capability:** `manage_options` · **3 routes**

| Method | Path | Handler |
|---|---|---|
| `POST` | `/` | `PresetController@store` |
| `PUT` | `/{slug}` | `PresetController@update` |
| `DELETE` | `/{slug}` | `PresetController@delete` |

These sit on the **same prefix as the free read routes but require a stricter capability** — `manage_options` here versus `edit_others_posts` for `GET`. See [Presets](/rest-api/presets).

## Analytics — `analytics` {#analytics}

**Policy:** `AnalyticsPolicy` · **Capability:** `manage_options` · **17 routes**

Dashboard-level:

| Method | Path | Handler |
|---|---|---|
| `GET` | `/stats` | `AnalyticsController@getStats` |
| `GET` | `/top-videos` | `AnalyticsController@getTopVideos` |
| `GET` | `/top-users` | `AnalyticsController@getTopUsers` |
| `GET` | `/location-breakdown` | `AnalyticsController@getLocationBreakdown` |
| `GET` | `/new-returning-viewers` | `AnalyticsController@getNewReturningViewers` |
| `GET` | `/performance-over-time/{scope?}/{id?}` | `AnalyticsController@getPerformanceOverTime` |
| `GET` | `/retention` | `AnalyticsController@getRetention` |
| `GET` | `/devices` | `AnalyticsController@getDevices` |

Per-video:

| Method | Path | Handler |
|---|---|---|
| `GET` | `/video/{id}/stats` | `AnalyticsController@getVideoStats` |
| `GET` | `/video/{id}/retention` | `AnalyticsController@getVideoRetention` |
| `GET` | `/video/{id}/devices` | `AnalyticsController@getVideoDevices` |
| `GET` | `/video/{id}/location-breakdown` | `AnalyticsController@getVideoLocationBreakdown` |
| `GET` | `/video/{id}/top-users` | `AnalyticsController@getVideoTopViewers` |

Per-user:

| Method | Path | Handler |
|---|---|---|
| `GET` | `/user/{id}` | `AnalyticsController@getUser` |
| `GET` | `/user/{id}/stats` | `AnalyticsController@getUserStats` |
| `GET` | `/user/{id}/top-videos` | `AnalyticsController@getUserTopVideos` |
| `GET` | `/user/{id}/retention` | `AnalyticsController@getUserRetention` |

::: warning `{scope?}` and `{id?}` are optional — all three URL shapes are valid
`GET analytics/performance-over-time/{scope?}/{id?}` is the **only route in either plugin** that uses optional path parameters. Do not assume the segments are required.

The WPFluent route compiler strips the `?`, builds the usual named group, then wraps it in a **non-capturing optional group** — `fluent-player-dev/vendor/wpfluent/framework/src/WPFluent/Http/Route.php:862-863` — and records `required = false` in the route args. The framework ships only with the free plugin. All of these therefore match the same route:

```
GET /wp-json/fluent-player/v2/analytics/performance-over-time
GET /wp-json/fluent-player/v2/analytics/performance-over-time/video
GET /wp-json/fluent-player/v2/analytics/performance-over-time/video/12
```

Because the parameters are optional, `scope` and `id` may be absent from the request entirely — read them defensively.
:::

## Playlists — `playlist`

**Policy:** `PlaylistPolicy` · **Capability:** `edit_others_posts` · **8 routes**

Playlists are authored content, so they use the same **editor-level** gate as media rather than `manage_options`. `PlaylistPolicy` calls `Helper::authoringCapability()` when the free build provides it, falling back to a hard-coded `edit_others_posts` for older free builds.

| Method | Path | Handler |
|---|---|---|
| `GET` | `/` | `PlaylistController@get` |
| `POST` | `/do-bulk-action` | `PlaylistController@handleBulkActions` |
| `GET` | `/{id}` | `PlaylistController@find` |
| `POST` | `/` | `PlaylistController@store` |
| `PUT` | `/{id}` | `PlaylistController@update` |
| `PUT` | `/{id}/restore` | `PlaylistController@restore` |
| `DELETE` | `/{id}/force` | `PlaylistController@forceDelete` |
| `DELETE` | `/{id}` | `PlaylistController@delete` |

::: tip Handler strings appear in two styles
Pro wraps its entire routes file in an ambient controller namespace, so handlers may be written unqualified (`'PlaylistController@get'`) or fully qualified (`'FluentPlayerPro\App\Http\Controllers\MuxController@…'`). Both appear in the same file and mean exactly the same thing. Neither tells you anything about the group's policy.
:::

---

::: warning Scope
This page documents Pro's route **declarations** — method, path, prefix, policy and handler. Request parameters and response shapes are not covered; read the controller before depending on a payload.
:::
