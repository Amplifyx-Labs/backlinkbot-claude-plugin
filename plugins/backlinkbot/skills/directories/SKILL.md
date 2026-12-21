---
name: directories
description: Work through the free list of directories that best fit a BacklinkBot workspace's site and track each submission, plus the site audit.
argument-hint: "[workspace domain]"
---

Help the user get listed in the directories that suit the workspace they named. The list itself is free; submitting is done by the user on each directory's own site. Follow the `backlinkbot` skill for ids.

1. `list_workspaces` and pick the workspace.
2. `list_directories` returns the 100 directories that best fit the site, with domain rating, link type, price, effort and the submission status tracked for each.
3. Suggest a first batch of about 10: free, low effort and the highest domain rating first, skipping any already submitted. For each, give the name, domain rating, whether the link is followed, and its submit page.
4. As the user submits, record it with `set_directory_status`: `submitted` when sent, `pending` when waiting for approval, `rejected` if turned down, `todo` to plan it, or `none` to clear it. Then show the updated tally.
5. `get_site_audit` shows the latest audit of the site (referring domains, ranking keywords, page checks). Each account has 3 audits; `run_site_audit` uses one, so show its summary and confirm with the token only after the user's yes.
