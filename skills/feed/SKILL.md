---
name: feed
description: Use when the user wants to see who on Reddit, Quora, X or Facebook needs their product right now, go through their SignalsFlows feed, answer a post, or mark posts as not a fit or answered.
---

# Work through the SignalsFlows feed

SignalsFlows picks, by meaning, not by keywords, the posts whose authors have a need the user's product meets. It only reads those sites: the user posts every reply by hand, from their own account.

1. Call `list_projects` to see the user's projects and their theses (each thesis is one need of a post's author). If there are several projects and the user did not name one, ask which.
2. Call `get_feed` for the best or the newest posts. Filter by project, thesis, site, the author's intent (`recommendation`, `alternative`, `struggle`, `how_to` are usually the warmest), score or age. A score is not a percentage: 50 is the threshold of the feed.
3. Show each post with its title, source, score, intent and link, so the user can pick.
4. For a post the user picks, call `get_post`: the whole text, the rules of its subreddit, community or group, and the project's reply profile.
5. If the user wants a reply, write it in the chat: answer the author's need first, follow the community's rules (many forbid links or self-promotion), mention the product only where the rules allow and say plainly that the user makes it. Never claim to have posted it: SignalsFlows cannot post.
6. When the user says a post does not fit, call `mark_post` with `not_fit` and their reason; when they replied, mark it `answered`; to put it aside, `skipped`. A marked post leaves the feed.
