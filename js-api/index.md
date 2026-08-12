---
title: "JS API"
description: "FluentPlayer's frontend JavaScript surface — window globals, custom events, localized config objects, and the runtime modules."
---

# JS API

FluentPlayer's frontend is built on **Vidstack**, with **hls.js** for HLS. The plugin's own JavaScript wraps the `<media-player>` element, initializes it from a PHP-localized config object, and adds its own overlays, trackers, and playlist runtime on top.

This page documents **FluentPlayer's own surface only**. For playback control (`play()`, `pause()`, `currentTime`, `duration`, and the native media events) go straight to the [Vidstack docs](https://vidstack.io) — FluentPlayer neither wraps nor replaces that API.

::: tip All frontend JS ships in the free plugin
Pro contains no JavaScript of its own. Every module, global, and event below lives in the free plugin, even where the feature it drives is Pro-gated.
:::

## `window` globals

These five are the extension points. The plugin writes other properties to `window` — bootstrap guards, per-page memos, and bundler stubs — but none of them is API; do not build on anything not listed here.

| Global | Type | Source | What it is |
|---|---|---|---|
| `window.initFluentPlaylists` | function | `resources/js/fluent-playlist.js:116` | Re-scans the document for `.fluent-playlist` containers and initializes any that aren't already running. **The one entry point built for third parties.** |
| `window.FluentPlayer` | class | `resources/js/fluent-player.js:214` | The player **constructor** — not an instance. See the limitation below. |
| `window.FluentPlaylist` | class | `resources/js/fluent-playlist.js:115` | The playlist constructor. |
| `window.FluentBrowserStorage` | object | `resources/js/BrowserStorage.js:170` | A live singleton for playback positions and persisted layer condition state. |
| `window.fluentPlayerMediaCache` | object | `resources/blocks/media/edit.jsx:822` | Block-editor only. A `{ [mediaId]: { settings, title } }` memo the media block writes for the FluentCommunity integration. Not present on the front end. |

### `initFluentPlaylists()` — re-init after AJAX content

Takes no arguments. It walks `.fluent-playlist` containers, skips any already initialized, purges instances whose containers left the DOM, and dispatches `fluentPlaylistInitialized` when it finishes.

```js
// After injecting markup that contains a FluentPlayer playlist:
if (typeof window.initFluentPlaylists === 'function') {
    window.initFluentPlaylists();
}
```

It is safe to call repeatedly — already-initialized containers are skipped. A `MutationObserver` on `document.body` already calls it automatically when a `.fluent-playlist` node is added, so you usually only need the manual call when your markup arrives some other way.

### Known limitation: you cannot reach a running player

`window.FluentPlayer` is the class, so `new window.FluentPlayer(container, config)` works — but there is **no supported way to get the instance FluentPlayer already created for a container on the page.**

Live instances are stored in a module-private `Map` that is never exported, never attached to `window`, and never attached to the container element. The playlist runtime does the same.

What you *can* reach:

- The `<media-player>` element itself — `container.querySelector('media-player')` — which gives you the full Vidstack API. That is the practical workaround.
- The per-instance localized config, via the container's `data-var_name` attribute: `window[container.dataset.var_name]`. See [DOM attributes](/reference/dom-attributes).

Do not re-create an instance for a container that already has one — you would get duplicate trackers and double-counted analytics.

### Inbound events FluentPlayer listens for

Two document-level events let you drive initialization without touching the private instance map:

| Event | Effect |
|---|---|
| `FComMediaReady` | Re-runs `initFluentPlayers(true)` — force-reinitializes every player on the page. |
| `InitSingleFluentPlayer` | Initializes one player. Expects `detail.container`, optionally `detail.playerData`. |

```js
document.dispatchEvent(new CustomEvent('InitSingleFluentPlayer', {
    detail: { container: myContainerEl }
}));
```

## Custom events

FluentPlayer dispatches its own `CustomEvent`s. These are **distinct from native Vidstack / `HTMLMediaElement` events** (`play`, `pause`, `ended`, `timeupdate`, …), which come from the `<media-player>` element and are documented by Vidstack. Everything in this table is FluentPlayer's.

### Frontend runtime events

| Event | Dispatched on | `detail` |
|---|---|---|
| `fluent-player-play` | `document` | `{ playerId }` |
| `playlist-media-completed` | the `<media-player>` element | `{ mediaId, percentage, watchedTime, segments }` |
| `fluentPlaylistInitialized` | `document` | none |

`fluent-player-play` is how FluentPlayer pauses every *other* player on the page: each instance broadcasts on play, and every instance whose `playerId` differs pauses itself. Note it is dispatched on `document`, not on the player element — listen on `document`.

`playlist-media-completed` is the opposite: it is dispatched on the player element (`this.player.dispatchEvent(event)`), so it bubbles from there.

### Editor / page-builder events

These fire only in the block editor and page-builder canvases. They exist so a settings panel outside the canvas can push changes into the preview.

| Event | Dispatched on | `detail` |
|---|---|---|
| `fluentPlayer/mediaUpdated` | `document` | `{ mediaId }` |
| `fluentPlayer/settingsPreview` | `document`, then re-dispatched into the canvas iframe document | `{ mediaId, settings, defaultSettings }` |
| `fluentPlayer/playlistUpdated` | `document` | `{ playlistId }` |
| `fluentPlayer/playlistLivePreview` | `document` | `{ playlistId, settings }` |
| `fluentPlayer/playlistMediasChanged` | `document` | `{ playlistId, medias }` |

`fluentPlayer/settingsPreview` is the one that also has a **front-end** listener: it applies the branding CSS variables inline on every element carrying the matching `data-media-id`, with no FluentPlayer instance required.

::: warning Two naming conventions, deliberately not unified
Frontend runtime events are **kebab-case** (`fluent-player-play`, `playlist-media-completed`) — the older convention. Editor events are **slash-namespaced camelCase** (`fluentPlayer/mediaUpdated`) — the newer one, mirroring the PHP `fluent_player/` hook prefix. `fluentPlaylistInitialized` is bare camelCase and matches neither. Match the existing name exactly; there is no aliasing.
:::

## Modules

These are **source** paths in the free plugin — a live site serves the compiled bundles in `assets/`. None of these modules is an importable API; the list is here so you can locate a behavior.

| Module | Source | Responsibility | Edition |
|---|---|---|---|
| **Player entry** | `resources/js/fluent-player.js` | **The lifecycle entry point.** Owns the instance registry, config resolution from `data-var_name` with an AJAX fallback, the bootstrap guard, the inbound `FComMediaReady` / `InitSingleFluentPlayer` listeners, and the `window.FluentPlayer` export. | free |
| Player | `resources/js/FluentPlayer.js` | Instance lifecycle: overlays, email capture, CTA, action bar, autoplay, save/resume, keyboard, language switcher. | free |
| **Playlist entry** | `resources/js/fluent-playlist.js` | Playlist counterpart of the above: instance map, `data-fp-config` parsing, `MutationObserver` auto-init, and the `window.FluentPlaylist` / `window.initFluentPlaylists` exports. | free |
| Playlist | `resources/js/FluentPlaylist.js` | Playlist navigation and state. | free (layouts are **(Pro)**) |
| **Playlist layout managers** | `resources/js/managers/` | Per-layout behavior — grid modal/search wiring, learning-mode lesson list. The layouts they drive are **(Pro)**. | free source, **(Pro)** feature |
| Browser storage | `resources/js/BrowserStorage.js` | `localStorage` for playback positions and layer condition state. | free |
| Watch tracking | `resources/js/MediaWatchTracker.js`, `resources/js/progression/{coverage,evaluate}.js` | Records watched segments and computes coverage. | free |
| Layers | `resources/js/LayersManager.js` | Interactive overlays shown over the player. | mostly **(Pro)** — see below |
| **Behavior reporters** | `resources/js/behavior/` | The FluentCRM behavior client. Evaluates watch milestones and layer interactions, then POSTs the `fluent_player_media_milestone` and `fluent_player_layer_event` AJAX actions — which dispatch the [matching PHP actions](/hooks/actions#fluent-player-media-milestone). Each event fires at most once. | free — inert without FluentCRM |
| Analytics | `resources/js/AnalyticsTracker.js` | Batches watch data and POSTs it to `admin-ajax.php`. | **(Pro)** — see below |
| **Error handling** | `resources/js/VideoErrorHandler.js` | Maps a `MediaError.code` onto a translated title/detail pair and builds the error overlay. Pairs with the Vidstack `data-error` attribute — see [DOM attributes](/reference/dom-attributes#vidstack-state-attributes). | free |
| **Timed content** | `resources/js/timed-content-frontend.js` | Separate entry point (own Vite build). Finds `.fp-timed-content-container`, reads each child's `data-start` / `data-end`, and shows/hides on `timeupdate`. | free runtime, **(Pro)** injection |
| **Translator** | `resources/js/translator.js` | `$t()` — looks a source string up in `window.fluent_player.trans` and does `printf`-style substitution. See [i18n](/getting-started/architecture#i18n-and-text-domains). | free |

### Analytics **(Pro)**

`AnalyticsTracker` **emits no custom events**. It listens to the native `play` / `pause` / `ended` events on the `<media-player>` element, reads coverage from `MediaWatchTracker`, and POSTs the `fluent_player_track_event` AJAX action with `{ nonce, media_id, duration, percentage }`. To observe playback yourself, listen to the native Vidstack events.

**Why it is (Pro):** `wp_ajax_fluent_player_track_event` is registered **only in the Pro plugin**. Free ships the tracker and mints the per-media nonce, but with Pro inactive the POST lands on an unhandled action and nothing is recorded.

### Layers — mostly **(Pro)**

`LayersManager` is dynamically imported, and only when `settings.layers` is non-empty. Layer definitions come from the media's saved settings, authored in the block editor.

Free authoring is limited to two layer types — `form`, and `cta` where `cta_type === 'email'`. Every other type opens the upgrade modal instead of saving, so the module is live in free for those two types and dormant otherwise.

Free's `/layer` REST group is only the read-only helpers those panels call — `GET /forms/{type}`, `GET /form-preview`, `GET /shortcode-preview`. There is no free endpoint that writes a layer.

## PHP-localized config objects

The runtime is configured entirely through `wp_localize_script`. These are the object names to read (or filter, server-side) — none of them is an API you should write to.

| Object | Localized at | Contents |
|---|---|---|
| `fluent_player` | `app/Services/MediaRenderer.php:341` | The **global** frontend config: `ajax_url`, `nonce`, `serverLang`, `has_pro`, `show_powered_by`, `trans`, `resume_playback`, `audio_extensions`, `youtube`, `locked_message`, `external_tracked_media` (+ `analytics` / `google_analytics` when Pro is active). |
| `fluent_player_{mediaId}_{n}` | `app/Services/MediaRenderer.php:198` | Per-player instance config. The name is on the container as `data-var_name`. |
| `fluentPlayerBlockVars` | `app/Blocks/MediaBlock.php:169` | Block-editor and page-builder panel vars: media list, default settings, REST config, `hasPro`. |
| `fluentPlayerToolbar` | `app/Hooks/Handlers/FluentPlayerMediaCPT.php:336` | Media-library toolbar back-button vars. Pro re-localizes it for playlists. |
| `fluentFrameworkAdmin` | `app/Hooks/Handlers/AdminMenuHandler.php:383` | Vue admin app vars. |
| `fluentPlayerLearnDash` **(Pro)** | Pro `app/Integrations/LearnDash/LearnDashIntegration.php:394` | LearnDash step-completion wiring. |

::: tip `fluent_player` is filterable from PHP
The global object passes through [`fluent_player/global_vars`](/hooks/media-rendering#fluent-player-global-vars) immediately before localization. That is the supported way to hand your own frontend script a value off the global config object — add a key there rather than localizing a second script.
:::

## Progression (mirrored evaluator)

Completion is decided by a **coverage-based** evaluator that is deliberately mirrored in PHP and JS:

- The **JS** side computes coverage optimistically, for instant UI feedback.
- The **server** is the source of truth: it recomputes coverage from the raw watched segments and never trusts a client-supplied ratio.

If you are gating LMS steps or unlocking content on completion, hook [`fluent_player/watch_recorded`](/hooks/progression#fluent-player-watch-recorded) on the server rather than trusting the browser — and read the completion flag from `$payload['verdict']['complete']`, not `$payload['complete']`.
