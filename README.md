# schacherbauer-cloudflare-pages

These are the pages Cloudflare shows in front of my services on `schacherbauer.me`: Access sign-in pages, the Access "not allowed" page and Cloudflare error pages. They aren't part of the blog. They only share its look.

## Pages

| File | Cloudflare page type | Name in Cloudflare | Used by | Live? |
| --- | --- | --- | --- | --- |
| `access/login.html` | Access · Login | schacherbauer.me login (`5980f7a4-8492-4835-8c43-2de61b31cceb`) | EmDash admin, Z2MQTT | yes |
| `access/login-home-assistant.html` | Access · Login | Home Assistant login (`e8327ad0-4514-4943-861e-0180ed742299`) | Home Assistant | yes |
| `access/identity-denied.html` | Access · Identity denied | schacherbauer.me identity denied (`a87cb367-9998-4371-86bc-ea8c2104db0b`) | EmDash admin, Z2MQTT, Home Assistant | yes |
| `errors/tunnel-down.html` | Zone custom error page (1000-class errors) | — | homelab tunnel | no: custom error pages need the zone on Enterprise |

The files here are the source of truth. Each one should match what Cloudflare stores byte for byte.

## Getting a page into Cloudflare

There's no build step. Each file is uploaded exactly as it is.

**Access pages.** In the dashboard, go to Zero Trust → Reusable components → Custom pages → Access custom pages. Or use the API:

1. Validate: `POST /accounts/{account_id}/access/custom_pages/validate` with `{ "type": "login", "template": "<html…>" }`. Fix every error before going on.
2. Update an existing page: `PUT /accounts/{account_id}/access/custom_pages/{uid}` with `name`, `type`, `custom_html` and `contract_version: 2`.
3. A new page also has to be added to the Access app's `custom_pages` list. An app can hold one page of each type.

**Error page.** Once the zone is on Enterprise, host the HTML at a public URL, then call `PUT /zones/{zone_id}/custom_pages/1000_errors` with that URL and `state: customized`.

## Rules for Access templates (contract version 2)

- Templates use Liquid. On login pages the variables are `app_name`, `app_domain` and `message.text`. On the identity-denied page they are `app.name`, `user.email` and `ray_id`. The dashboard editor's **Variables** panel has the full list.
- A login page needs exactly one `<cf-access-authbox></cf-access-authbox>`, and it can't sit inside a Liquid condition. Cloudflare draws the sign-in form inside it. You style it with the `--color-kumo-*` and `--radius-*` variables.
- The validator rejects `<script>`, inline `<svg>`, CSS `url()` (so no data URIs, background images or `@import`) and any `<img>` that isn't https. It accepts CSS animations, `clip-path`, gradients and filters. That's why the Home Assistant logo is drawn in CSS.
- The error page uses Cloudflare's placeholders (`::CLOUDFLARE_ERROR_1000S_BOX::`, `::RAY_ID::`), not Liquid.

## Look

The pages copy the blog's design tokens: cream dotted background, IBM Plex Mono, orange accent, dashed cards with tilted badges, and a "One Two Sev-en Dot" haiku. The tokens come from `src/layouts/Layout.astro` in [schachem/schacherbauer.me](https://github.com/schachem/schacherbauer.me). Each page has its own copy of the CSS, because templates can't load a shared stylesheet.
