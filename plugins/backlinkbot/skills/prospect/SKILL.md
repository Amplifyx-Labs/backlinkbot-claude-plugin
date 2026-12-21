---
name: prospect
description: Find new BacklinkBot link opportunities for a workspace, pick the best ones with the user, find their editors' email addresses and draft pitches.
argument-hint: "[workspace domain] [how many to work on]"
---

Run the main link-building loop for the workspace the user named: find sites, choose the good ones, find contacts, draft pitches. Follow the `backlinkbot` skill for ids, jobs and confirmation. This spends credits, so every spending step asks the user first.

1. `list_workspaces` and pick the workspace. `get_setup_status`: if the plan is not active, or there are no keywords, stop and say what is missing (the `setup` command fixes keywords).
2. `list_opportunities` with `status` `new`. If there are only a few, offer a discovery run:
   - Call `start_discovery` without a token, show its summary (keywords, competitors, estimated credits, current balance) and ask.
   - After a yes, call it again with the `confirm_token`. Tell the user it is queued and picked up within about 10 minutes, and check it with `get_job`, or offer to come back later.
3. Show the best new opportunities, about 10 at a time: domain, domain rating, score, the reasons it scored, and the page. Ask which to pursue and which to drop.
   - Drop poor fits with `block_opportunities` (it can be undone with `unblock_opportunities`), after the user agrees.
4. For the chosen ones without a contact, `find_contacts` takes up to 8 at a time. Show the summary (sites and up to how many credits) and confirm with the token after the user's yes. Then check the `job_id` with `get_job`, and `get_opportunity` shows the contacts found.
5. When the chosen opportunities have contacts, `draft_outreach` with their `opportunity_ids` writes the pitches (nothing is sent). Check its job with `get_job`.
6. End with how many drafts are now waiting, and offer to go through them together (the `review` command).
