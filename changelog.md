---
title: "Developer Changelog"
description: "Developer-facing changes to FluentPlayer — hooks, routes, and extension points added, changed, or removed per release."
---

# Developer Changelog

Changes to the **developer surface** — hooks, REST routes, and extension base classes — per plugin release. For the user-facing feature list, see the [user changelog](https://docs.fluentplayer.com/changelog).

## 1.3.0 — 22 July 2026 (free) · 23 July 2026 (Pro)

**Sixteen** hook names were added to free and **three** to Pro. **None were removed or renamed** in either tree.

### Added — free actions

| Hook | Where | Notes |
|---|---|---|
| `fluent_player/media_status_changed` | `app/Hooks/actions.php:38` · 3 args | Fires on a `fluent_player_media` post transition. `$post_id`, `$new_status`, `$old_status`. |
| `fluent_player/media_milestone` | `app/Hooks/Handlers/AbstractBehaviorHandler.php:156` · 1 arg | Emitted by the milestone behavior endpoint. FluentCRM required. See [Actions](/hooks/actions#fluent-player-media-milestone). |
| `fluent_player/layer_event` | `app/Hooks/Handlers/AbstractBehaviorHandler.php:156` · 1 arg | Emitted by the layer behavior endpoint. FluentCRM required. See [Actions](/hooks/actions#fluent-player-layer-event). |

### Added — free filters

| Hook | Where | Notes |
|---|---|---|
| `fluent_player/authoring_capability` | `app/Helpers/Helper.php:1113` | Default `'edit_others_posts'`. The single gate that opened media/layer/preset authoring to editors. See [Capabilities](/reference/capabilities). |
| `fluent_player/can_view_media` | `app/Models/Media.php:302` | Per-media visibility veto. Also consumed by Pro's playlist shortcode. |
| `fluent_player/default_media_status` | `app/Http/Controllers/MediaController.php:296` | Default `'draft'`. |
| `fluent_player/media_discoverable` | `app/Hooks/Handlers/FluentPlayerMediaCPT.php:107` | Default `false` — this is why media pages are excluded from search and sitemaps by default. |
| `fluent_player/media_page_noindex` | `app/Hooks/Handlers/FluentPlayerMediaCPT.php:120` | Default `true`. |
| `fluent_player/global_vars` | `app/Services/MediaRenderer.php:339` | The supported way to add a key to the `window.fluent_player` config object. |
| `fluent_player/page_builders` | `app/Services/PageBuilderService.php:72` | The Elementor/Divi adapter registry. See [Blocks & Page-Builder Widgets](/reference/blocks#the-registry-is-extensible). |
| `fluent_player/divi/is_visual_builder_request` | `app/PageBuilders/Divi/DiviPageBuilder.php:61` | Overrides Divi 5 Visual Builder detection. |
| `fluent_player/allowed_media_providers` | `app/Services/MediaService.php:21` | Whitelist behind `MediaService::ALLOWED_PROVIDERS`. |
| `fluent_player/audio_extensions` | `app/Helpers/Helper.php:115` | Extensions that make a source render as audio. Also read by Pro. |
| `fluent_player/behavior_can_report` | `app/Hooks/Handlers/AbstractBehaviorHandler.php:46` · 2 args | Per-visitor consent veto over **all** behavior reporting (automation and timeline). Default `true`. |
| `fluent_player/fluentcrm_timeline_event_payload` | `app/Integrations/FluentCrm/TimelineBridge.php:232` · 2 args | Last chance to reshape a FluentCRM contact-timeline entry before it is written. |
| `fluent_player/media_data_rate_limit` | `app/Blocks/FluentCommunityMediaBlock.php:774` | Default `60`. Guards the `nopriv` media-data AJAX action. |

### Added — Pro filters

| Hook | Where | Notes |
|---|---|---|
| `fluent_player/default_playlist_status` | `app/Http/Controllers/PlaylistController.php:169` · 2 args | Default `'publish'`. **Create-only**, and the result is accepted only if it is `publish`, `private`, or `draft`. |
| `fluent_player/playlist_discoverable` | `app/Hooks/Handlers/FluentPlaylistCPT.php:213` | Default `false` — the playlist mirror of `media_discoverable`. |
| `fluent_player/playlist_page_noindex` | `app/Hooks/Handlers/FluentPlaylistCPT.php:226` · 2 args | Default `true`. |

### Changed

- **Text domains diverged.** Pro moved every string to its own `fluent-player-pro` text domain in **1.0.7**. Free remains `fluent-player`. See [i18n](/getting-started/architecture#i18n-and-text-domains).

## 1.0.9 — 25 June 2026

### Added — free filters

The unlock surface landed here, not in 1.3.0: `fluent_player/unlock_token_ttl`, `fluent_player/unlock_rate_key`, `fluent_player/unlock_rate_limit`, and `fluent_player/unlockable_post_types`. See [Unlock hooks](/hooks/unlock).

Pro also began enforcing `FLUENT_PLAYER_PRO_MIN_CORE_VERSION` at `1.0.9` — an older free plugin now stops Pro from booting at all.

## 1.0.7

### Changed

- Pro adopted its own `fluent-player-pro` text domain for every string. A Pro-facing translation registered against `fluent-player` no longer resolves.
