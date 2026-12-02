---
name: tune
description: Use when the user's SignalsFlows feed is off target, too quiet or too noisy, when they want a project to look for a new need, or want to add or remove subreddits, Quora topics, X communities or Facebook groups.
---

# Tune what a SignalsFlows project looks for

A project's feed depends on two levers: its theses (each one need of a post's author, in 2-4 English sentences) and the sources being collected. Find the cause before changing anything, and tell the user what you would change before you change it.

1. Call `thesis_stats` for the project: how many posts each thesis passed and how many of them the user marked `not_fit` or `answered`. A thesis with many `not_fit` is usually too broad, or about a topic rather than the author's own need.
2. Call `source_breakdown` to see where the feed comes from. Every project is compared with all collected sources, so most posts may come from sources other users added.
3. To fix a thesis, try the new text first with `preview_thesis` (it spends one of the project's daily previews and saves nothing), show the user what it would pass, then save it with `update_thesis`. A new text picks its last 30 days anew, and the posts the old text found leave the feed unless marked. For a new need, use `create_thesis`.
4. After a change, wait until the thesis stops selecting (`selecting` in `list_projects`), then compare with `thesis_stats`: judge by what was gained and lost on the posts both texts checked, not by the totals.
5. To widen where the project looks, `list_sources`, then `add_source` or `remove_source`. A new source has no history: its posts come from its first read on, or it waits in a queue. Quora search phrases are set with `set_search_phrases`, which replaces the old ones.
