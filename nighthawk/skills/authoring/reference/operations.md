# Efficient reads and edits

Use a fresh `spaceId`, `pageId` and version. Omit read options only for a
complete object. Check `nextOffset` before assuming a selection is complete;
send it as `offset` for the next page. `limit` is at most 200. Full reads
are unchanged on servers without compact reads; check the tool schema first.

| Need | Tool and options (in addition to IDs) |
|---|---|
| Version and saved `shape` or `notebookShape` where available | `workspace_read_page` with `{"select":"meta"}` |
| Find IDs and heading labels | `workspace_read_page` with `{"select":"outline"}` |
| Locate untitled items or discover scoped patch operations | `workspace_read_page` with `{"select":"authoring"}` (20 items by default; supports `ids`, `section`, `offset`, `limit`) |
| Verify one card, slide, panel, view or block | `workspace_read_page` with `{"ids":["i2"],"fields":["title"]}` (omit fields for the full item) |
| A heading and its section or a nested subtree | `workspace_read_page` with `{"section":"summary"}` |
| Schema without rows | `workspace_read_table` or `workspace_read_provider_sources` with `{"select":"schema"}` |
| A few rows | Either data tool with `{"fields":["stage","cost"],"limit":3}` |
| Totals on all matching rows | Either data tool with `{"aggregate":"sum","field":"cost","where":{"stage":"Paid"},"group":"currency"}` |

Authoring results are a partial index. Read the target by ID before editing
partial text. Never save excerpts as full content or replace the page from
this projection. Operation hints describe syntax, not permission to edit.

Use `pageId` for a table and `sourceId` for a provider. `where` uses exact
case-insensitive string matches (including array members), AND across keys.
`viewId` intersects a saved table view. `count` counts rows. `sum`, `avg`,
`min`, `max` require a numeric field and skip missing numbers; null is not 0.
Rows carry ID and title, and local rows also carry the **record** version.
Use this version and record ID for a `setProperty` edit, never the table version.

## Atomic patches

For exactly one `update`, `updateCard`, `updateSlide`, `updatePanel` or
`updateView`, put `verify` beside `ops` on either patch tool. Request 1–20
stored field names. Compare `item.id` and values; absent fields are omitted.
Keep the returned `version`. See [example](composition.md#verify-a-correction).
For other edits omit `verify`: read changed `ids` with `fields`, or check
ordered siblings for moves and deletions. A version alone doesn't verify content.

For 1–200 **existing local rows** in one table, read `workspace_read_table`
with `ids` or a bounded filter. Use its table `version` and each record version:

```json
{"spaceId":"<space>","pageId":"<table>","version":2,"ops":[
  {"op":"updateRecord","id":"<a>","version":1,"properties":{"done":true}},
  {"op":"updateRecord","id":"<b>","version":3,"title":"Review","properties":{"owner":null}}
]}
```

Only `updateRecord` ops, one per row. Null clears a field. The response gives
`updated` and the unchanged table version. Verify by ID; re-read all affected
versions on conflict. Never target provider rows.

`workspace_patch_page` uses the current `version` and ordered `ops`. One failure
rejects the entire batch. Keep IDs stable. Example ops:

```json
[
  {"op":"insertPanel","panel":{"id":"held","title":"Held","where":{"stage":"Held"}},"after":"total"},
  {"op":"movePanel","id":"held","before":"total"},
  {"op":"updatePanel","id":"total","title":"All deliveries"}
]
```

Use insert/update/move/delete + Panel, Card, Slide or View. Inserts use the
corresponding lowercase singular key, e.g. `insertSlide` takes `slide`. Inserts
and moves accept one sibling `before` or `after`; omission appends. A move
changes order, not a positioned card's coordinates. Updates name only changed
top-level fields; null removes a layout property. Nested arrays and objects
are replaced as a unit. Read the item before changing its filters or panel.

Blocks use plain `insert` (`block`), `update`, `move`, `delete`. Insert/move
also accept `parentId`. Moves carry the subtree. Delete cascades unless
`children:"promote"`. `setMeta` is partial. On a notebook, set `icon` to an
object such as `{"name":"book"}` (name, emoji or file), or `null` to clear it.
Never send a bare icon string. A `name` is one of the
[shared icon names](presentation.md#icons); Archive rejects any other name and
lists the allowed ones. Other pages take their icon from their kind.

Archive draws each notebook's cover, title, description and child list. Never
repeat them in the body. Set a missing notebook icon and a description on
every notebook and browsable page ([checklist](presentation.md)). Replace an icon, cover or
description a person chose only when asked.
For notebook and page covers, call `workspace_list_pages` without `shapes`.
Choose a `preset:"file"` page in the same workspace with a ready image.
Use its **top-level `id`** in `{"op":"setMeta","coverFileId":"<File page id>"}`.
The nested `file.id` is for attachment previews, not covers. Clear with
`coverFileId:""` to restore the built-in art (the File stays). Pick an image that
crops well as a portrait thumbnail and a wide header. Reread to verify.

`setProperty` takes `field` and
`value`; `clearProperty` takes `field`.

`setDefinition`, `replaceBlocks`, `setProperties`, `workspace_set_page_tags`
and `workspace_update_table_schema` replace complete values. Read the full
current state first and preserve other keys. Don't mix `setDefinition` and
layout-item edits. Use `workspace_move_page` to preserve history. Archive via
`workspace_set_page_archived`. Use `workspace_read_changes` to track revisions.

## Sharing and limits

Confirm before publishing: anyone with the live link can read it without sign-in.
Revocation cannot recall copies. Republishing after unpublishing changes the URL.
Check spatial images for sensitive content. Private attachments, embedded live
panels and speaker notes are omitted. Dashboards are workspace-only. Respect
permissions; only owners manage members and provider connections.

- Up to 200 ops and 1 MiB of request JSON per create/patch. Split long documents.
- 8 MiB per decoded file. Upload replaces the current bytes.
- Diagram or equation: 10,000 bytes. Excalidraw: 64 KiB and 1,000 elements.
