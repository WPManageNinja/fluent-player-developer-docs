---
title: "Getting Started"
description: "Orientation for developers extending the FluentPlayer WordPress plugin."
---

# Getting Started

This site documents the **developer surface** of FluentPlayer: the WordPress hooks, REST API, extension base classes, and JS API you use to customize or build on top of the plugin. For end-user, click-through documentation, see the [user docs](https://docs.fluentplayer.com).

## What you can extend

| You want to... | Start here |
|---|---|
| Change what the player renders, or gate access to media | [Hooks & Filters](/hooks/) |
| Call the plugin's admin endpoints from your own code | [REST API](/rest-api/) |
| Call a frontend `admin-ajax.php` action | [AJAX actions](/rest-api/ajax) |
| Send captured emails to a new service | [Custom Email Provider](/extending/custom-email-provider) |
| Add a hosted-streaming or third-party integration | [Custom Integration](/extending/custom-integration) |
| Resolve a media source dynamically (URL, post meta, filter) | [Dynamic Media Sources](/hooks/dynamic-sources) |
| Embed a player from a template or another plugin | [Shortcode reference](/reference/shortcodes) |
| Read or write the plugin's stored data directly | [Data model](/reference/data-model) |
| Work out which capability guards a route | [Capabilities](/reference/capabilities) |
| React to player events in the browser | [JS API](/js-api/) |
| Find or preserve the `data-*` attributes the runtime depends on | [DOM attributes](/reference/dom-attributes) |
| Copy a working snippet | [Recipes](/recipes/) |

## Requirements

| | Free | Pro |
|---|---|---|
| Plugin folder / slug | `fluent-player` | `fluent-player-pro` |
| Version | 1.3.0 | 1.3.0 |
| **PHP** | **7.4** | **7.4** |
| WordPress | 6.4 or later | 5.0 or later |
| Text domain | `fluent-player` | `fluent-player-pro` |

::: danger PHP 7.4 is the floor — write to it
Your callbacks run on PHP 7.4 installs. `str_contains()`, `str_starts_with()`, `str_ends_with()`, `match`, enums, constructor promotion, and named arguments are all PHP 8.0+ and cause a **fatal error**, not a warning. In a filter attached to an AJAX handler, that fatal is the whole request. Every snippet on this site is 7.4-safe; keep yours the same.
:::

## Detecting Pro

```php
if (defined('FLUENT_PLAYER_PRO_VERSION')) {
    // Pro is active
}
```

`FluentPlayer\App\Helpers\Helper::hasPro()` is the canonical wrapper (`app/Helpers/Helper.php:1093`) and returns the same thing. The bare `defined()` call works even before FluentPlayer's classes are autoloaded.

::: warning `defined()` means Pro loaded — not that Pro booted
Pro refuses to boot if the free plugin is older than `FLUENT_PLAYER_PRO_MIN_CORE_VERSION` (`1.0.9`). In that state `FLUENT_PLAYER_PRO_VERSION` is still defined, but no Pro route, hook, block, or integration exists.

If you depend on a specific Pro hook, compare `FLUENT_PLAYER_PRO_VERSION` explicitly, or feature-detect what you actually need with `has_filter()` / `class_exists()`.
:::

The same flag reaches the browser as `window.fluent_player.has_pro` and the block editor as `window.fluentPlayerBlockVars.hasPro`.

## Conventions

- PHP hooks use the **`fluent_player/`** prefix. Pro adds most of its hooks under the same prefix; only three use `fluent_player_pro/` — `generate_storyboard`, `license_key`, and `storyboard_asset_allowed_hosts`.
- The **text domains differ between the two plugins**: `fluent-player` in free, `fluent-player-pro` in Pro. See [i18n and text domains](/getting-started/architecture#i18n-and-text-domains).
- Namespaces are **`FluentPlayer\App\...`** — the plugin is built on WPFluent.
- The REST namespace is **`fluent-player/v2`**; every endpoint lives under `/wp-json/fluent-player/v2/`.
- Anything marked **(Pro)** ships in the separate FluentPlayer Pro plugin, not the free build.

::: warning Version stability
Hook names, arguments, and endpoints can change between releases. Test customizations on staging and pin to the plugin version you built against. The [Developer Changelog](/changelog) tracks developer-facing changes.
:::

## Next

Read the [Architecture](/getting-started/architecture) overview to learn how the plugin is laid out, then jump into the [Hooks](/hooks/) or [REST API](/rest-api/) reference — or skip straight to a working snippet in [Recipes](/recipes/).
