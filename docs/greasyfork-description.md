**X hides the link. X cuts the post. X drags the page.**

This script takes all three back. No network requests, no private API, no query IDs.

**Full posts and replies, on arrival.** It clicks X's own "Show more" and "Show replies" controls and lets X render the content. Nothing is rewritten, so a translated post stays translated.

**Real links everywhere.** The destination comes from the page itself and is written back into the link: post text, link cards, bios, tab title. Click, copy, or hover, and you get the real URL. t.co is never contacted.

**Less weight.** Reduced CSS, promoted posts hidden, X's metric calls blocked (GraphQL untouched), one video at a time, images on demand.

**Every feature toggles from the script menu.**

![Before: the post is cut off and the link is an opaque t.co. After: the full post and the real destination.](https://raw.githubusercontent.com/kasscrout/x-twitter-full-posts/main/docs/script-demo.jpg)

**Nothing leaves your browser.** No account, no analytics, no external code.

Tested on Violentmonkey 2.50 (Brave, Chrome, Edge). X changes its DOM often: expect an update now and then. MIT; parts adapted from Oppai1442 and Hzbrrbmin, both MIT.

**Source code and issues:** [github.com/kasscrout/x-twitter-full-posts](https://github.com/kasscrout/x-twitter-full-posts)
