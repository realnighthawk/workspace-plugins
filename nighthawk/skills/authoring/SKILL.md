---
name: authoring
description: Use Archive workspace_* tools for storyboards, quizzes, routes, seating plans, Docs, Notebooks, covers, icons, Tables, filters, records, Dashboards, charts, data sources, Decks, Canvases, SVG, files, publishing or write conflicts.
license: Apache-2.0
---

# Archive authoring

Reuse sources and IDs. Link verified originals. Prefer live views.
Pass `spaceId`. Use `workspace_list` and `workspace_search`.

**Media:** File page `id` → `coverFileId`, `imageFileId`; `file.id` →
downloads. Notebook `icon`: object or `null`.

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
3. **Type the data.** Categories are `status`/`tag`, amounts are `number` with
   units and dates are `date`. Only status and tag fields get reader filters and
   coloured pills. Start table reads with `select:"schema"`. Use `aggregate`
   for totals, never a sample. Create a table whole: [one call](reference/tables-and-views.md).
4. **Finish** with the [presentation checklist](reference/presentation.md):
   icons, descriptions, typed fields, views, charts and Dashboards.
5. **Verify.** For one block or layout item pass `verify:["text"]` and
   compare `item`, or reread. Preview Canvas with `workspace_preview`. Say
   what was saved and what was seen rendered. Link the page. Confirm
   publishing and destructive schema changes first.

Load as needed: [reads and edits](reference/operations.md),
[blocks](reference/blocks.md), [tables](reference/tables-and-views.md),
[presentation](reference/presentation.md), [dashboards](reference/dashboards.md),
[Canvas, SVG and slides](reference/visuals.md), [recipes](recipes/workflows.md),
[tools](reference/tools.md).
