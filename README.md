# edge-pages

The pages Cloudflare shows in front of my services on `schacherbauer.me`: Access sign-in pages, the Access "not allowed" page and Cloudflare error pages. They share the blog's look but aren't part of it.

| File | Cloudflare page type |
| --- | --- |
| `access/login.html` | Access · Login |
| `access/login-home-assistant.html` | Access · Login (Home Assistant) |
| `access/identity-denied.html` | Access · Identity denied |
| `errors/tunnel-down.html` | Custom error page (1000-class errors) |

## Uploading

There's no build step. Each file goes to Cloudflare exactly as it is, either in the dashboard (Zero Trust → Reusable components → Custom pages) or through the API. For Access pages, validate first with `POST /accounts/{account_id}/access/custom_pages/validate`, then update the page with `contract_version` set to the `version` the validator returns. Without it, Cloudflare serves the HTML as is and doesn't render Liquid.

## Template rules

- Access pages are Liquid templates. The editor's **Variables** panel lists what each page type can use.
- A login page needs exactly one `<cf-access-authbox></cf-access-authbox>`, outside any Liquid condition. You style it with the `--color-kumo-*` variables.
- No `<script>`, no inline `<svg>`, no CSS `url()`, and only https images. CSS animations, `clip-path` and gradients are fine.
- Error pages use Cloudflare's `::PLACEHOLDER::` syntax, not Liquid.

## Look

The colors and type come from `src/layouts/Layout.astro` in [schachem/schacherbauer.me](https://github.com/schachem/schacherbauer.me). Each page has its own copy of the CSS.
