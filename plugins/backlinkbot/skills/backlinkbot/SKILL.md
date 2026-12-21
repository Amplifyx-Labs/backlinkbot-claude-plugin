---
name: backlinkbot
description: How to work with the BacklinkBot MCP tools (link opportunities, contacts, outreach email, backlinks, directories). Use whenever the user mentions BacklinkBot, backlinks or link building for their site, outreach drafts waiting for approval, replies from site owners, directory submissions, or asks you to call any backlinkbot tool.
---

# Working with BacklinkBot

BacklinkBot finds websites that could link to the user's site (opportunities), finds the editor or author's email address (contacts), drafts outreach emails, sends them from the user's own connected inbox once approved, and tracks the backlinks that go live. Each website the user markets is a **workspace**.

The `backlinkbot` MCP server has one tool for each operation in the dashboard. Every call runs as the signed-in user, so their role, their plan, the sending limits and the credit wallet apply exactly as in the dashboard.

## Connecting

If the backlinkbot tools are missing, or a call fails because the user is not signed in, ask the user to connect the backlinkbot server and sign in. Signing in opens BacklinkBot in the browser, where the user chooses read only or read and write, and all their workspaces or only some. A read-only connection only has the read tools. If a tool to change something is missing, say so and do not look for a workaround.

Some things are only in the dashboard at app.backlinkbot.ai, never through these tools: adding a new website, connecting or testing a sending inbox, billing and credit packs, and inviting teammates. Point the user there for those.

## Start of every task

1. Call `whoami` once: it says whether this connection can make changes and how many workspaces it can open.
2. Call `list_workspaces` to get workspace ids. Almost every tool needs `workspace_id`. If the user has several workspaces and has not said which, ask, or pick the one whose `domain` matches the site they named.
3. Ids always come from a tool, never from a guess:
   - opportunity ids: `list_opportunities`, `get_opportunity`
   - outreach thread ids: `list_outreach_threads`, and `get_opportunity` for one site's thread
   - keyword, competitor and blocked domain ids: `get_workspace`
   - template ids: `list_templates`
   - directory ids (numbers): `list_directories`
   - job ids: returned by the tool that started the job, and `list_jobs`

## What the states mean

- Opportunity `status`: `new` (found, not contacted), `queued`, `sent`, `posted`, `replied`, `won` (they agreed to link), `skipped`, `blocked`.
- Opportunity `track`: `backlink` (a site to email) or `mention` (a forum thread to reply in by hand).
- Outreach thread `state`: `ready` is a draft waiting for the user's approval. Then `queued` (approved, waiting its turn), `sending`, `sent`, `replied`, `won`, `bounced`, `stopped`, `skipped`.

## Confirmation: sending, spending and audits

These tools change nothing on the first call: `send_outreach_now`, `queue_outreach`, `start_discovery`, `find_contacts`, `run_site_audit`, and `set_auto_send` or `set_daily_agent` when they switch something on.

1. Call the tool **without** `confirm_token`. It returns `confirmation_required`, a `summary` (recipients, sending inbox, estimated credits, or what will switch on) and a `confirm_token`.
2. Show the user that summary in plain words, including every recipient address and the credit estimate, and ask them. Do not skip this, even if they asked for the action in general earlier.
3. Only after a clear yes, repeat the **exact same call** with the same arguments plus `confirm_token`. A token works once, for 10 minutes, for those exact arguments. If it expired or anything changed, start again from step 1.

Email goes to real people from the user's own inbox and cannot be taken back. Never queue or send a draft the user has not seen.

## Background jobs

`start_discovery`, `find_contacts`, `draft_outreach` and `check_links` return a `job_id`. Check it with `get_job` until `status` is `succeeded` or `failed` (`pending` and `running` mean wait). Discovery is picked up by a worker within about 10 minutes and can take several more; contact lookups and drafting usually take under a minute. Wait between checks, tell the user what is running, and offer to check back later instead of checking over and over. When a job fails, its `error` says why.

## Errors

Failed calls return an error with a `code` and a message that says what to do:

- `read_only`: this connection cannot make changes. The user can reconnect with read and write.
- `workspace_not_found`: this connection cannot open that workspace. Use `list_workspaces`.
- `not_found`: no such id in that workspace. Get ids again from the list tools.
- `plan_required`: the workspace has no active plan. Point the user to billing in the dashboard and do not retry.
- `invalid_confirm_token`: start the confirmation again without the token.
- `already_running`: a discovery run is already pending or running. Check it with `get_job`.
- `not_a_draft`, `no_contact`, `nothing_to_queue`: only drafts in the `ready` state with a contact address can be edited, queued or sent. `find_contacts` finds addresses.
- `limit_reached`: the account has used all its site audits.
- `failed`: the dashboard's own rule refused it (for example a daily sending limit, or no verified inbox). Tell the user the message.
- `internal_error`: wait a minute and try once more.

## Good habits

- Start from `get_setup_status`: it lists what is missing, the pipeline counts and the credit balance.
- Contacts are real people. Show their name and address when the user needs it for a decision, and do not list addresses the user did not ask about.
- When you show opportunities, give the domain, domain rating, score and why it scored (`score_reasons`), and link the page `url`.
- Edits to drafts keep merge tags such as {{first_name}} as they are; BacklinkBot fills them in when the email is sent.
- Removing, blocking and skipping can be undone with the matching restore, unblock or restore tool, but still check with the user before changing many rows at once.
