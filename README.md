# BacklinkBot for Claude Code

A Claude Code plugin for [BacklinkBot](https://backlinkbot.ai). It connects Claude Code to BacklinkBot's MCP server and adds slash commands for the link-building loop: find sites, find their editors, draft and approve outreach, and track the backlinks you win.

## Install

```
/plugin marketplace add Amplifyx-Labs/backlinkbot-claude-plugin
/plugin install backlinkbot@backlinkbot
```

Then run `/mcp`, choose **backlinkbot** and sign in. BacklinkBot opens in your browser. Pick read-only or read-and-write access, and all your workspaces or only some. The connection shows under **Settings → Integrations** in the BacklinkBot dashboard and can be revoked there.

## Commands

| Command | What it does |
| --- | --- |
| `/backlinkbot:setup [site]` | Check a workspace's setup and fill the gaps: description, keywords, competitors, targeting, daily agent |
| `/backlinkbot:status [site]` | Replies, drafts waiting for approval, running jobs and links won |
| `/backlinkbot:prospect [site] [count]` | Find opportunities, pick the best, find their editors' emails, draft pitches |
| `/backlinkbot:review [site]` | Go through drafts: edit, skip or approve, then queue the approved ones |
| `/backlinkbot:report [site] [days]` | Backlinks live and lost, deals won, replies, pipeline and next steps |
| `/backlinkbot:directories [site]` | Work through the best-fit directories and track each submission |

You can also just ask, for example "what's waiting for me on BacklinkBot?". The `backlinkbot` skill teaches Claude the tools, the confirmation step and background jobs.

Sending or queueing email, running discovery, finding contacts, running a site audit and switching on auto-send or the daily agent always ask you first. The server returns a summary (recipients, sending inbox, estimated credits) and a one-time confirm token, and Claude shows you the summary before it goes ahead.

## Using an access token instead of OAuth

For CI or headless use, skip the plugin's server and add the server with a token. Create one under **Settings → Integrations** in the dashboard (it is shown once) and put it in place of `YOUR_API_KEY`:

```
claude mcp add --transport http backlinkbot https://app.backlinkbot.ai/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

## Data and privacy

The plugin itself runs no code and no commands. It holds only Markdown skills and the address of BacklinkBot's MCP server, `https://app.backlinkbot.ai/api/mcp`.

- **Sign-in:** OAuth on app.backlinkbot.ai. You choose read-only or read-and-write access, and which workspaces. Claude Code stores the token. Revoke it any time under **Settings → Integrations**.
- **What is sent:** when Claude calls a BacklinkBot tool, the tool's arguments go to BacklinkBot: workspace ids, keywords, competitor domains, draft edits, and which opportunities or drafts to act on. Your Claude conversation is not sent.
- **What comes back:** the tools return your workspace data, including the names and email addresses of contacts at the sites you pitch, and the outreach emails and replies in your connected inbox.
- **What it can change:** only what your sign-in allows. Sending email, spending credits and switching on automation always need a second call with a one-time confirm token. The skills tell Claude to show you what will happen and ask you first.
- **Outside sites:** discovery, contact lookups and link checks make BacklinkBot search the web and read public pages of the sites involved, as they do from the dashboard.

Privacy policy: https://backlinkbot.ai/privacy · Terms: https://backlinkbot.ai/terms · Docs: https://backlinkbot.ai/docs/mcp · Support: backlinkbot@amplifyxlabs.com

## Development

Load the plugin from a local checkout:

```
claude --plugin-dir ./plugins/backlinkbot
```

To test against a local BacklinkBot server, change the `url` in `plugins/backlinkbot/.mcp.json` locally (don't commit it).
