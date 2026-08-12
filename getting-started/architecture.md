---
title: "Architecture"
description: "How the FluentPlayer plugin is structured, and where the developer surface lives."
---

# Architecture

FluentPlayer is a WordPress plugin built on **WPFluent** — a Laravel-style application layer (router, models, request lifecycle) inside WordPress. The frontend player wraps **Vidstack** (with **hls.js** for HLS streaming); the admin UI is **Vue 3** with **Element Plus**; blocks are **React** (Gutenberg `apiVersion: 3`, so they render inside the editor canvas iframe).

## Directory map

```
fluent-player/
├── fluent-player.php        # Plugin header + FLUENT_PLAYER_* constants
├── boot/                    # app.php — WPFluent bootstrap; fires fluent_player/loaded
├── config/                  # app.php — slug, text domain, hook prefix, REST namespace + version
├── database/                # Custom-table schema + migrations (flp_email_collections)
├── app/
│   ├── Http/
│   │   ├── Controllers/     # REST controllers (Media, Preset, Settings, Layer, Smartcode, …)
│   │   ├── Policies/        # Auth gate per route group (MediaPolicy, SettingsPolicy, …)
│   │   └── Routes/          # api.php + routes.php — the REST route definitions
│   ├── Blocks/              # Gutenberg block registration
│   ├── PageBuilders/        # Elementor + Divi 5 integrations (AbstractPageBuilder)
│   ├── EmailProviders/      # AbstractEmailProvider
│   ├── Integrations/        # AbstractIntegration + FluentCrm/
│   ├── Services/            # MediaRenderer, DynamicMediaSourceResolver, Progression/, Smartcode, …
│   ├── Models/              # Media, EmailCollection
│   ├── Helpers/             # Helper (hasPro, capabilities, poster + YouTube utilities)
│   ├── Hooks/               # Handlers/ — where most actions/filters fire; actions.php, filters.php
│   ├── Utils/               # Enqueuer/Vite.php — the manifest-driven asset loader
│   └── Views/               # player.php + player/ partials (the rendered markup)
├── assets/                  # SHIPPED build output — the compiled JS/CSS the plugin enqueues
├── language/                # fluent-player.pot
├── vendor/                  # Composer autoloader + the prefixed WPFluent framework
└── resources/               # SOURCE ONLY — not shipped
    ├── js/                  # FluentPlayer.js, FluentPlaylist.js, LayersManager.js, …
    ├── admin/               # Vue 3 admin app
    ├── blocks/              # React block sources (media/, playlist/, timed-content/)
    └── scss/                # Player, block, and admin styles
```

::: tip `resources/` is source-only — the shipped runtime is `assets/`
`resources/` is excluded from the distributed ZIP. If you are debugging a live site, look in `assets/`. If you are patching behavior, patch `resources/` and rebuild with `npm run build`.
:::

::: tip Not in the free tree
`app/Layouts/` (playlist layouts) and the hosted-streaming integrations live in **fluent-player-pro** only. Pro has no `resources/` of its own — all frontend JavaScript ships in the free plugin. See the [JS API](/js-api/).
:::

## The developer surface at a glance

| Surface | Where | Reference |
|---|---|---|
| **Actions** (15 free, 8 Pro-only) | `app/` + `boot/` | [Actions](/hooks/actions) · [Full Reference](/hooks/reference) |
| **Filters** (77 free, 12 Pro-only) | `app/` + `boot/` | [Hooks overview](/hooks/) · [Full Reference](/hooks/reference) |
| **REST API** (45 free + 102 Pro) | `app/Http/Routes/`, guarded by `app/Http/Policies/` | [REST API](/rest-api/) · [Pro routes](/rest-api/pro) |
| **AJAX actions** | `admin-ajax.php` handlers in `app/Hooks/Handlers/` | [AJAX](/rest-api/ajax) |
| **Email providers** | `app/EmailProviders/AbstractEmailProvider.php` | [Custom Email Provider](/extending/custom-email-provider) |
| **Integrations** | `app/Integrations/AbstractIntegration.php` | [Custom Integration](/extending/custom-integration) |
| **Dynamic sources** | `app/Services/DynamicMediaSourceResolver.php` | [Dynamic Media Sources](/hooks/dynamic-sources) |
| **Progression** | `app/Services/Progression/` | [Progression](/hooks/progression) · [JS API](/js-api/) |
| **Shortcodes & smartcodes** | `app/Hooks/Handlers/MediaShortcodeHandler.php`, `app/Services/Smartcode/` | [Shortcodes](/reference/shortcodes) · [Smartcode hooks](/hooks/smartcodes) |
| **DOM contract** | `data-*` on `.fluent-player` / `.fluent-player-container` | [DOM attributes](/reference/dom-attributes) |
| **Data model** | CPT `fluent_player_media` + table `flp_email_collections` | [Data model](/reference/data-model) |
| **Capabilities** | `app/Http/Policies/`, `fluent_player/authoring_capability` | [Capabilities](/reference/capabilities) |

## Free vs Pro

The **free** plugin is the baseline. FluentPlayer Pro is a separate plugin that adds analytics, timed content, playlists and playlist layouts, media tags, custom presets, LearnDash integration, most interactive layer types, and hosted streaming — **Mux, Bunny Stream, Bunny Storage, Cloudflare Stream, Cloudflare R2, and Gumlet**. Each contributes its own hooks and routes.

Pro-only items are marked **(Pro)** throughout.

```php
if (\FluentPlayer\App\Helpers\Helper::hasPro()) {
    // Pro is active
}

// Equivalent, and safe before FluentPlayer loads:
if (defined('FLUENT_PLAYER_PRO_VERSION')) {
    // Pro is active
}
```

::: warning An out-of-date free plugin makes Pro's whole surface vanish
Pro checks `FLUENT_PLAYER_PRO_MIN_CORE_VERSION` (`1.0.9`) inside its `fluent_player/loaded` listener and bails **before** booting its application if the free plugin is older — so no Pro route, hook, block, or integration is registered. `FLUENT_PLAYER_PRO_VERSION` is still defined in that state.

The reverse check is advisory only: an out-of-date Pro plugin triggers an admin notice but still registers everything.
:::

## i18n and text domains

**Free and Pro use different text domains.** Getting this wrong means your string is never translated — `__()` silently returns the original when the domain has no catalogue.

| | Free | Pro |
|---|---|---|
| Text domain | `fluent-player` | `fluent-player-pro` |
| Catalogue | `language/fluent-player.pot` | `fluent-player-pro/language/fluent-player-pro.pot` |

When you write a filter callback, use **your own** plugin's domain — not either of these.

### JS strings

Frontend and admin JavaScript do **not** use `wp_set_script_translations`. Strings are localized as a plain `source => translation` map and looked up by a small translator:

| Piece | Where |
|---|---|
| Frontend catalogue | `window.fluent_player.trans` |
| Admin catalogue | `window.fluentFrameworkAdmin.trans` |
| The translator | `resources/js/translator.js` — a `$t(string, ...args)` that looks the string up, falls back to the original, then runs `printf`-style `%s` / `%d` / `%1$s` substitution |

Two filters let you add or override entries. Both receive the catalogue array and pass 2 args:

- **`fluent_player/frontend_translations`** — filter · `app/Services/Translations/TransStrings.php:18`
- **`fluent_player/admin_translations`** — filter · `app/Services/Translations/TransStrings.php:12`

```php
add_filter('fluent_player/frontend_translations', function ($translations) {
    $translations['Copy Link'] = __('Share this video', 'your-textdomain');
    return $translations;
});
```

::: warning `$t()` keys on the English source string
The key you override is the literal English string the JS passes to `$t()`. There is no message-ID layer, and an unknown key is a silent no-op rather than an error — inspect `window.fluent_player.trans` in the console to see the exact keys in play.
:::
