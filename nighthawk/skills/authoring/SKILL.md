---
name: authoring
description: Use Archive workspace_* tools for storyboards, quizzes, routes, seating plans, Docs, Notebooks, notebook covers and icons, Tables, records, Dashboards, data sources, Decks, Canvases, charts, SVG, files, publishing or write conflicts.
license: Apache-2.0
---

# Archive authoring

Reuse sources and IDs. Deep-link each item to its verified original when
available. Prefer live views over copies. Pass `spaceId` throughout.
Use `workspace_list` and `workspace_search` when available.

1. **Create shape-first.** See [task map](reference/composition.md). Storyboard →
   `frames`, practice → `prompts`, seating → `placement`. Prefer one page
   (`definition` with `shape` + `items`). For linked tasks create one `notebook`
   + `pages` atomically; first page must use the catalog's first shape.
2. Fetch the catalog once if needed. With `workspace_compose` use `action:"shapes"`
   then `action:"create"` with `title`, optional `parentId` and `definition`.
   Otherwise, where supported, use `workspace_list_pages` with `shapes:true`, then
   `workspace_create_page` with `preset:"shape"`. Let Archive lay it out.
   For unmatched tasks use supported presets (doc, notebook, table, record,
   file, spatial). Confirm public sharing and destructive schema changes.
3. **Edit in place.** Use compose actions `read` / `patch` or `workspace_read_page`
   / `workspace_patch_page`. Read `pageId` with `select:"meta"` to check
   `shape` or `notebookShape`, `select:"authoring"` for IDs and hints, or
   `ids` for exact content. Patch with `pageId`, current `version`
   and `ops`. On 409 reread and reconcile. Never replace from a partial read.
4. For one block or layout update request top-level `verify:["text"]` if
   supported (adapt fields); compare `item` ID and values. Otherwise reread affected
   items. For Canvas inspect `workspace_preview` PNG when available. Distinguish
   saved from visually checked. Return the page link.
5. For `workspace_read_table` or `workspace_read_provider_sources` start with
   `select:"schema"`. Use `aggregate` for totals, never a sample. Batch new
   rows with `preset:"record"`, table `parentId` and `records:[{title,properties},…]`.

Give notebooks short titles. Archive supplies artwork and child navigation.
Preserve existing art and icons unless asked to change them. Set [custom covers
and icons](reference/operations.md#notebook-covers-and-icons) through metadata;
avoid duplicating the header or page list in the body.

Load only what the task needs: [reads and edits](reference/operations.md),
[blocks](reference/blocks.md),
[tables](reference/tables-and-views.md), [dashboards](reference/dashboards.md),
[Canvas, SVG and slides](reference/visuals.md), [recipes](recipes/workflows.md),
[tools and provider connections](reference/tools.md).
