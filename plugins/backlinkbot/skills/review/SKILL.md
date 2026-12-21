---
name: review
description: Go through BacklinkBot outreach drafts waiting for approval with the user - read each one, edit, skip or approve, then queue the approved ones for sending.
argument-hint: "[workspace domain]"
---

Review the outreach drafts waiting in the workspace the user named. Follow the `backlinkbot` skill's confirmation rules: nothing is queued or sent without the user's yes on the summary, and the user sees every draft before it can go out.

1. `list_workspaces` and pick the workspace. `list_outreach_threads` with `state` `ready` lists the drafts.
2. For each draft, one at a time:
   - `get_outreach_thread` for the recipient and the draft text, and `get_opportunity` for the site and why it was chosen.
   - Show the recipient (name and address), the site and page, the subject and the body. Add your honest view: does it reference the page specifically, is the ask clear, is anything claimed that should be checked.
   - Then do what the user decides:
     - **Approve:** remember it for the batch in step 3.
     - **Edit:** write the new subject and body with the user, keep merge tags such as {{first_name}} and {{article_title}}, then `update_draft`.
     - **Use a template:** `list_templates`, then `apply_template` with the one they pick, and show the result.
     - **Skip:** `skip_outreach`, with a short reason if they give one. `restore_outreach` brings it back.
3. When the user is done, `queue_outreach` with all the approved thread ids, without a token. Show the summary: every recipient, the sending inbox, and anything held back. After the user's yes, call again with the `confirm_token`. Queued emails go out a few minutes apart within the daily limits; `unqueue_outreach` pulls back any that have not started sending.
4. For one urgent email the user wants out now, `send_outreach_now` does the same two-step confirmation for a single draft.
5. If replies came in (`list_outreach_threads` with `state` `replied`), offer to read them with `get_outreach_thread` and help the user decide. Record the result with `set_thread_outcome`: `won` when they agreed to link, `stopped` to end follow-ups.
