---
name: authoring
description: Use Archive workspace_* tools for storyboards, quizzes, routes, seating plans, Docs, Notebooks, notebook covers and icons, Tables, records, Dashboards, data sources, Decks, Canvases, charts, SVG, files, publishing or write conflicts.
license: Apache-2.0
---

# Archive authoring

Reuse sources and IDs. Link verified originals. Prefer live views.
Pass `spaceId`. Use `workspace_list` and `workspace_search` when available.

**Media:** File page top-level `id` → `coverFileId` and slide/Canvas `imageFileId`;
`file.id` → previews/downloads. `icon`: object or `null`, never a string, with a shared icon name.

1. **Create shape-first.** See [task map](reference/composition.md). Storyboard →
   `frames`, practice → `prompts`, seating → `placement`. Prefer one page
   (`definition` with `shape` + `items`). For linked tasks create one `notebook`
   + `pages` atomically; first page must use the catalog's first shape.
2. `workspace_compose`: `action:"shapes"` once if needed,
   then `action:"create"` with `title`, optional `parentId` and `definition`.
   Or `workspace_list_pages` with `shapes:true`, then `workspace_create_page`
   with `preset:"shape"`. Otherwise use doc, notebook, table, record, file
   or spatial. Confirm public sharing and destructive schema changes.
3. **Edit in place.** Use compose actions `read` / `patch` or `workspace_read_page`
   / `workspace_patch_page`. Read `pageId` with `select:"meta"` to check
   `shape` or `notebookShape`, `select:"authoring"` for IDs and hints, or
   `ids` for exact content. Patch with `pageId`, current `version`
   and `ops`. On 409 reread and reconcile. Never replace from a partial read.
4. For single block/layout edits request top-level `verify:["text"]` (adapt fields);
   compare `item` ID and values or reread. Inspect Canvas via `workspace_preview`
   when available. Distinguish saved from visually checked. Link the page.
5. For `workspace_read_table` or `workspace_read_provider_sources` start with
   `select:"schema"`. Use `aggregate` for totals, never a sample. Batch new
   rows with `preset:"record"`, table `parentId` and `records:[{title,properties},…]`.

Notebooks: short titles; Archive supplies covers and child navigation. Keep
existing covers and icons unless asked. Set them through `setMeta`, never by
repeating a header or page list in the body.

Load as needed: [reads and edits](reference/operations.md),
[blocks](reference/blocks.md),
[tables](reference/tables-and-views.md), [dashboards](reference/dashboards.md),
[Canvas, SVG and slides](reference/visuals.md), [recipes](recipes/workflows.md),
[tools and provider connections](reference/tools.md).
