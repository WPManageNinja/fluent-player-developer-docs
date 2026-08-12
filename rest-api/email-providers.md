---
title: "Email Provider Endpoints"
description: "FluentPlayer REST endpoints for email-provider settings and exporting captured emails."
---

# Email Provider Endpoints

**Prefix:** `email-providers` · **Policy:** `SettingsPolicy` (requires `manage_options`) · **Controller:** `EmailProviderController` · **Source:** `app/Http/Routes/api.php:46`

Configure email providers, export the captured-email list, and validate provider fields. Admin-only — `SettingsPolicy` requires `manage_options` (`app/Http/Policies/SettingsPolicy.php:20`).

| Method | Path | Handler | Purpose |
|---|---|---|---|
| `GET` | `/` | `EmailProviderController@getProvidersSettings` | Fetch provider settings + metadata. |
| `POST` | `/` | `EmailProviderController@saveProviderSettings` | Save one provider's settings. |
| `GET` | `/export-emails` | `EmailProviderController@exportEmails` | Export captured emails (optionally as a file download). |
| `GET` | `/{provider}/{resource}` | `EmailProviderController@getProviderResource` | Fetch a provider-specific resource (lists, tags, …). |
| `POST` | `/{provider}/validate-field/{field}` | `EmailProviderController@validateProviderField` | Validate a single provider field. |

The controller calls `EmailProviderService::init()` in its constructor (`app/Http/Controllers/EmailProviderController.php:18-23`), so providers are always registered before any of these run.

## `GET /` — provider settings

Takes no parameters. Returns three keys:

```json
{
  "providers": { "mailchimp": { "api_key": "" } },
  "providers_meta": { "mailchimp": { "title": "Mailchimp", "logo": "…" } },
  "allowed_attachment_types": ["application/pdf", "image", "video", "…"]
}
```

`allowed_attachment_types` starts from a fixed list (PDF, image, video, Word, Excel) and is passed through the `fluent_player/email_attachment_allowed_types` filter.

## `POST /` — save provider settings

| Param | In | Required | Notes |
|---|---|---|---|
| `provider` | body | **yes** | Validated `required\|string`. Unknown slug → `422 {"message": "Invalid provider"}`. |
| `settings` | body | **yes** | Validated `required\|array`. |

Validation failure → `422 {"message": "Validation failed", "errors": {…}}`.
Service-level failure (`WP_Error`) → `400` with that error's message.

Success:

```json
{ "message": "Settings saved successfully", "settings": { "api_key": "…" } }
```

## `GET /export-emails` — export captured emails

This is a `GET` that can either return JSON metadata **or stream a file download and terminate the request**. Which one you get depends on `download`.

| Param | Required | Notes |
|---|---|---|
| `format` | no | Defaults to `csv`. Validated `nullable\|string\|in:csv,json,ods`; anything else → `422`. |
| `download` | no | Parsed with `filter_var(…, FILTER_VALIDATE_BOOLEAN)`. Falsy → JSON summary. Truthy → binary download. |

**Metadata mode** (`download` falsy) — normal JSON response:

```json
{ "filename": "fluent-player-emails.csv", "count": 128, "format": "csv" }
```

**Download mode** (`download` truthy) — the controller flushes all output buffers, lifts the time limit, sets `Content-Type`, `Content-Disposition: attachment`, no-cache headers and (for `ods`) `Content-Length`, streams the body, then calls `exit`. Consequences for clients:

- The response is **not JSON** and has no envelope. Do not parse it as one.
- `ods` is written to a temp file, streamed with `readfile()` and the temp file deleted; `json` and `csv` are streamed directly by `EmailProviderService::streamJsonExport()` / `streamCsvExport()`.
- Because the handler `exit`s, no later filter or shutdown output runs.

Errors before streaming begins still return JSON: `422` on validation failure, `400` when `prepareEmailExport()` or the ODS writer returns a `WP_Error`, and `500 {"message": "Failed to export emails"}` on an unhandled exception.

## `GET /{provider}/{resource}` — provider resource lookup

| Param | In | Required | Notes |
|---|---|---|---|
| `provider` | path | **yes** | Provider slug. |
| `resource` | path | **yes** | Resource name — `lists`, `tags`, and so on, defined by the provider. |
| *(any)* | query | no | The **entire query string** is forwarded to the provider as `$params`. Every string value is sanitized recursively with `sanitize_text_field()` first. |

Dispatches to `EmailProviderService::handleProviderAction($provider, $resource, $params)`. The response is whatever the provider returns, sent through `sendSuccess()` unwrapped — so the shape is provider-defined, typically an array of `{id, name}` options.

Any `WP_Error` from the provider → `422` with that message. Note this is `422`, not `400`, and an unknown provider or resource surfaces the same way rather than as a `404`.

## `POST /{provider}/validate-field/{field}` — validate one field

| Param | In | Required | Notes |
|---|---|---|---|
| `provider` | path | **yes** | Sanitized with `Sanitizer::sanitizeTextField`. Unknown → `422 {"message": "Invalid provider"}`. |
| `field` | path | **yes** | Sanitized the same way. |
| `<field>` | body | **yes** | **The value is read from a body key named after `{field}` itself**, not from a generic `value` key. Missing (`null`) → `422 {"message": "Field value is required"}`. |

For example, validating the `api_key` field of `mailchimp`:

```
POST /wp-json/fluent-player/v2/email-providers/mailchimp/validate-field/api_key
{ "api_key": "abc123-us1" }
```

Delegates to `$providerInstance->validateField($field, $value)`. A `WP_Error` → `400` with that message; otherwise the provider's result is returned unwrapped.

To register a new provider, see [Build a Custom Email Provider](/extending/custom-email-provider).
