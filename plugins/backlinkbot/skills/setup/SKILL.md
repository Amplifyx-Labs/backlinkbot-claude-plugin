---
name: setup
description: Check a BacklinkBot workspace's setup and fill the gaps with the user - company description, keywords, competitors, targeting, sending inbox and the daily agent.
argument-hint: "[workspace domain]"
---

Get the workspace the user named ready for link building. Follow the `backlinkbot` skill for ids and confirmation.

1. `whoami`, then `list_workspaces`, and pick the workspace whose domain matches what the user named (ask if it is unclear). A brand-new website is added in the dashboard, not here.
2. `get_setup_status` for what is missing, the plan, the credit balance and the counts. `get_workspace` for the current settings, keywords, competitors, blocked domains and inboxes.
3. Go through the gaps with the user, one at a time, and change nothing they have not agreed to:
   - **Description:** pitches are written from it. If it is empty or thin, draft two or three plain sentences about what the company does and for whom, show them, and save with `update_workspace` once the user is happy.
   - **Keywords:** discovery searches for pages ranking for them, up to 8 per run. Suggest 5 to 8 phrases a buyer would search, show the list, then `add_keyword` for each one the user keeps. `remove_keyword` drops one.
   - **Competitors:** discovery looks for sites linking to them. Ask for or suggest 2 to 5 competitor domains, then `add_competitor`.
   - **Targeting:** show the domain rating range, country, language and results per keyword. Change them with `update_discovery_settings` only if the user wants to.
   - **Blocked domains:** sites that must never be pitched (partners, competitors' own blogs): `add_blocked_domain`.
   - **Sending inbox:** if no verified inbox is listed, tell the user to connect one in the dashboard under Settings. It cannot be done here.
   - **Daily agent:** explain that when it is on, discovery runs every day and approved, queued outreach is sent automatically within the daily limit. Only if the user wants it, call `set_daily_agent` with their time, time zone and daily limit, show the summary it returns, and confirm with the token after their yes.
4. Finish with `get_setup_status` again and a short list of what is done and what is left. Offer the next step, usually running discovery (the `prospect` command).
