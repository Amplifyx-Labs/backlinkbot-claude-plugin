---
name: status
description: Summarize how a BacklinkBot workspace is doing and what needs the user now - replies, drafts waiting for approval, running jobs and links won.
argument-hint: "[workspace domain, or blank for all workspaces]"
---

Give the user a short status of the workspace they named, or of every workspace if they named none. Read only; change nothing.

1. `whoami`, `list_workspaces`. Pick the workspace or workspaces to cover.
2. For each one:
   - `get_setup_status`: plan, credit balance, counts (found, queued, sent, replied, won, unread replies, prospects with no contact) and anything missing from the setup.
   - `list_outreach_threads` with `state` `replied`: replies waiting to be read. Name the sites.
   - `list_outreach_threads` with `state` `ready`: how many drafts are waiting for approval.
   - `list_jobs`: anything running, and anything that failed recently with its error.
   - `list_backlinks`: links live, links lost, and deals won that are still waiting for the link.
3. Report a compact summary per workspace: one headline line, what is waiting for the user (replies first, then drafts), what is running, and the results. End with the single next step you would take and offer to do it.
