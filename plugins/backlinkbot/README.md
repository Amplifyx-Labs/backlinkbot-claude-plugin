# BacklinkBot

[BacklinkBot](https://backlinkbot.ai) finds websites that could link to yours, finds the right person to email, writes the pitch, sends it from your own inbox once you approve it, and tracks the backlinks you win. This plugin lets you run it from Claude: it connects Claude to BacklinkBot's own server and adds commands for the most common work.

## Commands

| Command | What it does |
| --- | --- |
| `/backlinkbot:setup` | Check a workspace's setup and fill the gaps: description, keywords, competitors, targeting, daily agent |
| `/backlinkbot:status` | Replies, drafts waiting for approval, running jobs and links won |
| `/backlinkbot:prospect` | Find opportunities, pick the best, find their editors' email addresses, draft pitches |
| `/backlinkbot:review` | Go through drafts waiting for approval: edit, skip or approve, then queue them for sending |
| `/backlinkbot:report` | Backlinks live and lost, deals won, replies, pipeline and next steps |
| `/backlinkbot:directories` | Work through the directories that best fit your site and track each submission |

You can also just ask, for example "what's waiting for me on BacklinkBot?". The `backlinkbot` skill teaches Claude how the tools work.

## Signing in

The first time Claude uses BacklinkBot, you sign in on app.backlinkbot.ai. You choose read-only or read-and-write access, and all your workspaces or only some. You can revoke the connection at any time on the Integrations page of your BacklinkBot settings. Adding a website, connecting a sending inbox, billing and inviting teammates stay in the dashboard.

## Data and privacy

The plugin runs no code of its own. It holds only text skills and the address of BacklinkBot's server.

- **What is sent:** when Claude calls a BacklinkBot tool, that tool's arguments go to BacklinkBot. These are things like workspace ids, keywords, competitor domains, draft edits, and which opportunities or drafts to act on. Your conversation with Claude is not sent.
- **What comes back:** your workspace data, including the names and email addresses of contacts at the sites you pitch, and the outreach emails and replies in your connected inbox.
- **What it can change:** only what your sign-in allows. Sending email, spending credits and switching on automation always need a second call with a one-time confirmation. The skills tell Claude to show you the recipients, the sending inbox and the credit estimate, and ask you first.
- **Outside sites:** finding opportunities, looking up contacts and checking links make BacklinkBot search the web and read public pages of the sites involved, as they do from the dashboard.
- **What is kept:** what Claude saves through BacklinkBot stays in your account like any change made in the dashboard. It is kept while your account is active and deleted or anonymised when you ask us to delete the account, as the privacy policy describes.

Privacy policy: https://backlinkbot.ai/privacy · Terms: https://backlinkbot.ai/terms · Docs: https://backlinkbot.ai/docs/mcp · Support: https://backlinkbot.ai/contact
