# Notes for agents

Read `README.md` first. It lists every page, where it's used and the template rules.

## Style comes from the blog

These pages should look like part of the blog at schacherbauer.me, even though they live in a separate repo.

- Blog repo: [schachem/schacherbauer.me](https://github.com/schachem/schacherbauer.me). It's usually checked out next to this one, at `../schacherbauer.me`.
- Take colors, type and spacing from `src/layouts/Layout.astro` in that repo (the `:root` variables: `--bg`, `--text`, `--link` and so on). If the blog's look changes, update these pages to match.
- Don't go by the "Visual character" section of the blog's `AGENTS.md`. It describes the EmDash template's defaults (Inter, white cards), not the look the blog actually uses.
- Elements every page shares: the dotted cream background, IBM Plex Mono, the black name tag top left with a status chip top right, a dashed card with two tilted badges, a 5-7-5 haiku whose first line is always "One Two Sev-en **Dot**", and the same footer line. New pages should use them too.

## Working rules

- **Don't upload, assign or change anything in Cloudflare without the user's go-ahead.** Show the page first. The user wants to review every page before it goes live.
- After an upload, check that the stored page matches the local file by comparing the SHA-256 of the file with the SHA-256 of `custom_html` from `GET …/access/custom_pages/{uid}`. If someone edited a page in the dashboard, pull their change into the file. Don't overwrite it.
- Run the validator (`…/custom_pages/validate`) before every upload. It catches the sanitizer rules listed in the README.
- When adding a page, also add a row to the table in `README.md`.

## Previewing

Liquid isn't rendered locally. To preview, make a throwaway copy with sample values filled in and a plain stand-in where `<cf-access-authbox>` goes. Name it `*.preview.html` (git ignores those) and open it in the Browser pane. Delete it afterwards.

Don't take headless Chrome screenshots: the endless CSS animations make it hang.
