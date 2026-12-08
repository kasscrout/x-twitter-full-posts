# X/Twitter - Full Posts and Real Links

- Script name: `X/Twitter - Full Posts and Real Links`
- Local file: `X-Twitter-Full-Posts-Real-Links.user.js`
- Greasy Fork serves its own filename derived from `@name` (the slash is dropped): `XTwitter - Full Posts and Real Links.user.js`

## Short summary (listing field)

X cuts posts, hides replies and wraps links. Five menu switches, no requests, no data collection.

## Full description (Greasy Fork page)

**X cuts the post. X buries the reply. X hides the link behind t.co.**

Five switches give you the page back, as it renders in front of you. No fetch from the script. No private API, no query ID, no account, no external code.

- **Auto Expand tweets**: X renders the full text itself while you scroll. A translated post stays translated.
- **Auto Show replies**: Lower-ranked replies open in the conversation. No rewriting, no jump.
- **Display full Links**: Real destinations replace t.co in posts, cards and profile bios. Truncated labels get completed too. Click, copy or hover: the address you see is the address you get.
- **Block Metrics**: client_event, scribe, ad_event, impression and engagement calls never fire. GraphQL is never touched.
- **Hide AD tweets**: Promoted posts leave the feed. A post page stays intact.

Every switch lives in the Violentmonkey menu. `Activate Debug logs` shows what happened.

![Before: a cut post and an opaque t.co. After: the full post and its real destination.](https://raw.githubusercontent.com/kasscrout/x-twitter-full-posts/main/docs/script-demo.jpg)

Tested on Violentmonkey 2.50 (Brave, Chrome, Edge).  
X changes its DOM often: expect an update now and then.  
MIT. Parts adapted from Oppai1442 and Hzbrrbmin, both MIT.

**Source code and issues:** [github.com/kasscrout/x-twitter-full-posts](https://github.com/kasscrout/x-twitter-full-posts)
