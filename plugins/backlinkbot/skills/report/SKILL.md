---
name: report
description: Report a BacklinkBot workspace's results - backlinks live and lost, deals won, replies, outreach sent, pipeline and directory progress - with suggested next steps.
argument-hint: "[workspace domain] [days, default 30]"
---

Write a results report for the workspace the user named, over the number of days they gave (30 if none). Read only, unless the user asks to re-check links.

1. `list_workspaces` and pick the workspace.
2. Gather:
   - `list_backlinks`: links found live on other sites (with their status and when last checked) and won deals still waiting for the link. Count the ones first seen in the period (`first_seen_at`).
   - `get_setup_status`: pipeline counts (found, queued, sent, replied, won) and the credit balance.
   - `list_outreach_threads` with `state` `replied`, then `won`: who answered and who agreed, in the period (`last_message_at`).
   - `list_directories`: how many directories are planned (`todo`), submitted, pending or rejected.
3. If the user wants fresher link data, `check_links` visits the linking pages again and returns a job; check it with `get_job` before reporting.
4. Report: a headline (links won and live), what changed in the period, replies and win rate from emails sent, lost links that need attention, and directory progress. Show sites as domain plus domain rating. End with two or three concrete next steps, such as following up on replies, replacing lost links, or running discovery, and offer to start one.
