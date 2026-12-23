---
name: operations
description: Run an Archive notebook for a rollout, change window, incident, fleet audit, runbook or daily work queue.
license: Apache-2.0
---

# What is safe to do next, and what blocks it?

Use [Archive authoring](../authoring/SKILL.md). Separate observed state
(with the time it was observed) from plans and decisions. Link the ticket,
change record, dashboard or runbook beside each claim. Archive presents the
work. Approvals and actions stay in their systems.

- Keep one table per entity (cluster, change, check, task). Use status fields
  for each independent dimension, such as `env`, `phase`, `state`, `approval`
  and `coverage`. Use dates or datetimes in UTC for windows, numbers with units
  for capacity, and a `url` to the original. Give each state a
  [condition](../authoring/reference/presentation.md#status-conditions),
  such as "Pending review" → `waiting` and "Blocked" → `failed`.
- For a rollout, start a `plan` with a `register` of gates and changes.
  Embed views of what is blocked, a board by phase and a calendar of windows.
  Add a Dashboard with exception counts, a progress panel and a `matrix` of
  state per item. For dependencies, use a `network`.
- For a daily queue, keep task lanes as views of one work table, not
  hand-written lists. Record the sync time on the page.
- Mark snapshots with their observation time and link the source. Historical
  pages are labelled, and the current page is linked from them.

For an update, patch the records and add dated commentary. Leave the
structure alone. Check that every exception count matches its drill-down,
that missing data is separate from "no", and that a filter changes no record.
Never describe a checkbox as approval or as having run the change.
