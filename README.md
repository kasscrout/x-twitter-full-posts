# X/Twitter - Full Posts and Real Links

X cuts posts mid-sentence, buries replies, wraps links in t.co, slips ads into the feed and reports your scrolling to its metrics endpoints. Five feature switches take each one back. Everything runs inside the page you already have open.

## Demo

![Before/after: a truncated t.co link replaced by its real destination](https://github.com/user-attachments/assets/2dc2648e-8dea-4bb9-bbcc-5fecf2dd0c8e)

*Before: the label is truncated and the link goes through t.co. After: the real URL is shown.*

## What it does

- **Auto Expand tweets**: X renders the full text as you scroll. A translated post stays translated.
- **Auto Show replies**: hidden replies open in the conversation. No page rewrite, no jump.
- **Display full Links**: t.co becomes the real URL in post text, link cards and profile bios. Truncated labels get completed too.
- **Block Metrics**: client_event, scribe, ad_event, impression and engagement calls stop. GraphQL is never touched.
- **Hide AD tweets**: promoted posts disappear from timelines, never from a post page.

Each feature has its own Violentmonkey menu entry. `Activate Debug logs` is there when you want the play-by-play. No request from the script, no private API, no data collection.

## Install

- Greasy Fork: [install from Greasy Fork](https://greasyfork.org/scripts/609453-x-twitter-full-posts-and-real-links).
- Manual: install [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/), then open `X-Twitter-Full-Posts-Real-Links.user.js`.

## Compatibility

Tested with [Violentmonkey](https://violentmonkey.github.io/) 2.50 on Chromium browsers (Brave, Chrome, Edge). X ships A/B variants and changes its DOM regularly: expect occasional updates.

## Repository layout

| File | Purpose |
|---|---|
| `X-Twitter-Full-Posts-Real-Links.user.js` | The script; source of truth |
| `X-Twitter-Full-Posts-Real-Links.description.md` | Listing text for the Greasy Fork page |
| `LICENSE` | MIT license |
| `THIRD-PARTY-NOTICES.md` | MIT notices for the adapted parts |
| `docs/script-demo.jpg` | Source of the demo image (the README embeds GitHub's hosted copy) |

## Release process

1. Bump `@version` and `@lastUpdate` in the script.
2. Commit, tag `vX.Y.Z`, publish a GitHub release.
3. Greasy Fork reads the raw file on each push and updates the published script.

Greasy Fork sync requires a public raw URL; a private repository cannot be read by GF.

## License

MIT. Parts adapted from ["X.com Heavy JS Optimizer+"](https://greasyfork.org/scripts/553367-x-com-heavy-js-optimizer) by Oppai1442 and ["X/Twitter Clean-up & Wide Layout Display"](https://greasyfork.org/scripts/545419-x-twitter-clean-up-wide-layout-display) by Hzbrrbmin, both MIT-licensed. See `THIRD-PARTY-NOTICES.md`.
