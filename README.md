# SignalsFlows plugin for Claude

SignalsFlows monitors subreddits, Quora topics, X communities and public Facebook groups and picks the posts whose authors have a need your product meets. It picks them by meaning, not by keywords: an AI classifier reads each candidate post and keeps it only if its author asks for help with that need, looks for a tool or struggles with the problem.

This plugin connects Claude to your SignalsFlows account. With it, Claude can:

- read the feed of your projects, filtered by project, need, site, the author's intent, score and age;
- open a post whole, with the rules of its subreddit, community or group and your project's reply profile, and write a reply with you;
- mark posts as not a fit (with a reason), answered or skipped;
- tune what each project looks for: add and change its theses, try a new text on past posts before saving it, and see what each thesis brings;
- show where a feed comes from, and add or remove the subreddits, Quora topics, X communities and Facebook groups on your list.

SignalsFlows only reads those sites. It never posts, comments or votes there: you post your replies yourself, from your own account.

## What is inside

| Part | What it does |
| --- | --- |
| `.mcp.json` | The SignalsFlows MCP server, `https://signalsflows.com/mcp` (remote, HTTP). Sign-in is OAuth: on the consent page you choose whether Claude may only read your feeds or also change marks, theses and sources. |
| `skills/feed` | How to go through the feed, write a reply that follows the community's rules, and mark posts. |
| `skills/tune` | How to find why a feed is off target and change a project's theses and sources. |

There is no local code: the plugin runs nothing on your computer.

## Getting started

1. Sign up at [signalsflows.com](https://signalsflows.com) and create a project from your product's site or description.
2. Install the plugin from the Claude directory, or in Claude Code straight from this repository:

   ```
   /plugin install signalsflows --marketplace gurinovichroman/signalsflows-claude-plugin
   ```

   Then connect SignalsFlows: on claude.ai, open the plugin's Connectors tab and press Connect; in Claude Code, run `/mcp` and sign in.
3. Ask, for example:
   - "Show me the best new posts in my SignalsFlows feed this week."
   - "Open the top post of my feed and help me write a reply that follows the subreddit's rules."
   - "Which thesis of my project brings the most posts I marked not a fit?"
   - "Where does my feed come from? Add r/smallbusiness to my sources."

Setup, the list of tools and troubleshooting: [signalsflows.com/connect](https://signalsflows.com/connect).

## Data

- The plugin talks only to `https://signalsflows.com/mcp`, and only when Claude calls one of its tools. It sends the tool's arguments (a project, a post, a mark, a thesis text, a source) and gets back your SignalsFlows data: projects, feeds, posts, scores, marks, theses and sources.
- SignalsFlows does not receive your conversation with Claude, only the tool calls.
- Changes are made only to your own data on SignalsFlows. Nothing is posted to Reddit, Quora, X, Facebook or any other site.
- What SignalsFlows stores and for how long: [privacy policy](https://signalsflows.com/privacy). Terms: [signalsflows.com/terms](https://signalsflows.com/terms).

## Support

support@signalsflows.com, or [signalsflows.com/connect#support](https://signalsflows.com/connect#support).
