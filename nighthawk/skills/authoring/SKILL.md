---
name: authoring
description: Use Archive workspace_* tools for storyboards, quizzes, routes, seating plans, Docs, Notebooks, covers, icons, Tables, filters, records, Dashboards, charts, data sources, Decks, Canvases, SVG, files, publishing or write conflicts.
license: Apache-2.0
---

# Archive authoring

Reuse sources and IDs. Link verified originals. Prefer live views.
Pass `spaceId`. Use `workspace_list` and `workspace_search`.

**Media:** File page `id` → `coverFileId`, `imageFileId`; `file.id` →
downloads. Upload SVG and HTML as `text`.

Send content and what it means. Archive owns the design: types, views,
icons, colours, sizes and covers. Set one only when the person asks.

1. **Create shape-first.** See the [task map](reference/composition.md).
   Storyboard → `frames`, practice → `prompts`, seating → `placement`. Prefer one
   page (`definition` with `shape` + `items`), or one `notebook` + `pages` for
   linked tasks; the first page uses the catalog's first shape. Catalog:
   `workspace_list_pages` with `shapes:true`; create with `preset:"shape"`.
   Otherwise use doc, notebook, table, record, file or spatial. With only
   `workspace_compose`, use its `shapes`, `create`, `read` and `patch` actions.
2. **Edit in place** with `workspace_read_page` and `workspace_patch_page`.
   Read `select:"meta"` (version, shape), `select:"authoring"` (IDs, hints)
   or `ids`. Patch with the current `version` and `ops`.
   On 409, reread and reconcile. Never replace from a partial read.
3. **Send tables as records**, [one call](reference/tables-and-views.md).
   State only what values can't show: `conditions`, `units` and `notes`.
   Start table reads with `select:"schema"`. Use `aggregate` for totals,
   never a sample.
4. **Verify.** For one block or layout item pass `verify:["text"]` and
   compare `item`, or reread. Preview Canvas with `workspace_preview`. Say
   what was saved and what was seen rendered. Link the page. Confirm
   publishing and destructive schema changes first.

Load as needed: [reads and edits](reference/operations.md),
[blocks](reference/blocks.md), [tables](reference/tables-and-views.md),
[meaning and charts](reference/presentation.md), [dashboards](reference/dashboards.md),
[Canvas, SVG and slides](reference/visuals.md), [recipes](recipes/workflows.md),
[tools](reference/tools.md).
