---
title: "Hooks & Filters"
description: "How FluentPlayer's WordPress actions and filters are organized."
---

# Hooks & Filters

FluentPlayer exposes WordPress **actions** and **filters** under the `fluent_player/` prefix so you can extend it without editing plugin files. The free build ships **15 actions** and **77 filters**; FluentPlayer Pro adds **8 more actions** and **12 more filters** — **112 distinct hook names** in total.

See the [Full Reference](/hooks/reference) for the complete table, including which edition dispatches each hook.

::: warning Version stability
Hook names and signatures can change between releases. Test on staging and pin to the plugin version you built against.

**26 of the free plugin's hooks are consumed by FluentPlayer Pro**, which makes them a de-facto public API — they are the least likely to change under you. See the [Free → Pro hook contract](/extending/free-pro-contract).
:::

## Reference pages

The [Full Reference](/hooks/reference) lists all 112 hooks. These curated pages add argument names and runnable examples for the high-traffic groups:

| Group | Covers |
|---|---|
| [Actions](/hooks/actions) | Lifecycle events — media save/delete, email collected, watch recorded, provider registration. |
| [Media Rendering](/hooks/media-rendering) | The vars, default settings, and final markup of the player block. |
| [Access & Gating](/hooks/access-gating) | The markup and messages shown when media is locked or access is denied. |
| [Dynamic Media Sources](/hooks/dynamic-sources) | Overriding how a source URL is resolved at render time. |
| [Email Providers](/hooks/email) | The provider list and the data delivered when an email is captured. |
| [Progression](/hooks/progression) | The watch-coverage completion evaluator — for LMS and gating. |
| [FluentCommunity](/hooks/community) | Embedding and rendering media inside FluentCommunity. |
| [Unlock & Tokens](/hooks/unlock) | Unlock-token TTL, rate limiting, and unlockable post types. |
| [Smartcodes](/hooks/smartcodes) | Registering smartcodes/groups and parsing them in player text. |

Groups in the [Full Reference](/hooks/reference) without a curated page: Playlist (mostly **(Pro)**), Hosted streaming **(Pro)**, Page builders, and Admin & i18n. Shortcode attributes — the input side of `fluent_player/media_shortcode_defaults` — are documented in the [Shortcode reference](/reference/shortcodes).

## How to read an entry

Each hook entry lists its **type** (action or filter), the **source** `file:line`, a **table of arguments**, and one **runnable example** with the correct priority and accepted-argument count. For filters, always `return` the (possibly modified) first argument.
