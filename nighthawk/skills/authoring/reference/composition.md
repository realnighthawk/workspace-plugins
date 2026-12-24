# Composing a useful workspace

Choose by what the reader will do. Prefer one reusable page in an existing
notebook. For a new multi-page task, choose the entry experience first.
Use plain Docs for prose, Tables for editable records, ordinary Dashboards
for mixed live metrics and Files for exact artwork.
Put what people browse in Docs or spatial pages. Embed views of backing
tables there; standalone tables, records and files stay out of normal navigation.

## Keep the original within reach

Use the source system for detail and actions. Link the specific issue, filing,
booking, place or document beside the item it explains. Reuse an existing
URL field, or add a labelled link in the record body. Use `pagelink` for
Archive pages. Prefer a linked view of changing data to a second table.
Label directions, background references and primary evidence distinctly.
Don't guess URLs or copy signed links, credentials or private material into
a wider audience. Check saved targets and report access limits separately.

## Adopt existing content

Check `select:"authoring"` for `adopt`. For a matching existing page use
`ops:[{"op":"setShape","shape":"network"}]` alone at its current version.
This changes the reader, not the content. Verify the saved shape and item IDs.
For books, adopt children first, then use the book name on the root. Unshaped
supporting pages may stay. Restore the previous name (empty string if absent)
at the new revision to undo. Never infer a route from unpinned notes.

## Choose a notebook (L6)

| Reader task | `notebook` | Required first page |
|---|---|---|
| Browse a field guide | `collection` | `register` |
| Follow a lesson | `sequence` | `frames` |
| Trace dependencies | `atlas` | `network` |
| Review observations over time | `journal` | `tracks` |
| Navigate choices | `path` | `prompts` |
| Compare alternatives | `scenarios` | `register` |
| Coordinate assignments or travel | `plan` | `register` |

Read `workspace_list_pages` with `shapes:true`. When present,
`capabilities[shape]` describes the reader task, underlying surface,
interaction and item limit. `items[shape]` lists accepted fields, not every
feature of the underlying editor. Check `notebooks[name]` for compatibility.
Only the opener requires the first shape. Use only listed shapes. Supply 2–24
titled pages in reading order; one create saves the notebook, index and all
children atomically. Only `register` and `prompts` accept local `pageId:"@2"`
(second page, not second item). Example `definition`:

```json
{"notebook":"collection","pages":[{"title":"Index","shape":"register","items":[{"title":"Crossing","pageId":"@2"}]},{"title":"Crossing","shape":"spread","items":[{"text":"Notes from the crossing"}]}]}
```

Check returned `pageIds` count and order against the saved index. Check
`notebookShape` on the root and `shape` on children when exposed. Here read
`pageIds[0]` with `ids:["i1-link"]` and compare its `pageId` to `pageIds[1]`. Use the
child's own version for edits. If a create response is lost, locate the page
before retrying.

## Choose a page (L5)

Use the same shapes alone or as children. Check `items[shape]` for fields
(`?` optional). Supply content and order, not layout.

- Storyboard → `frames`; scrub through image changes → `stages` (image + text).
  When `items.frames` includes `diagram`, supply Mermaid in `diagram` with
  optional title and notes, without image or pins. When `items.frames` lists
  `secondary`, combine `text` with `secondary` for contrasting explanations,
  or use `text` as the caption for a diagram or image. For a traceable
  relationship map use a `network` page instead.
  Keep private cues in `notes`. Reuse pin IDs for matching parts across stages.
- Label an image → `plate`; follow ordered stops → `route`. Use a ready image
  File page ID in `imageFileId`. Pins need `label` and `x,y` in 0–1 from top
  left. Preserve IDs and RFC3339 `arrival`/`departure` offsets on reorder.
  For geographic routes, add `place` (venue or address with city, not a URL)
  and `transit` (travel note) to each pin. The map sends the selected place
  to Google Maps. Omit place for diagram-only routes.
- Arrange clippings → `spread`; assign seats → `placement`. Give destinations
  `capacity`, guests unique `subject` and content. At creation `target:"@1"`,
  `excluded:["@2"]` (hard), `preferred:["@3"]` (soft) refer to item positions.
  Patch with card IDs; swap in one batch. Check capacities and exclusions.
- Browse entries → `register` (`title` + `text` or link). Practice → `prompts`
  with independent `prompt`/`answer` pairs. For branching use `requires:"@1"`
  to nest under an earlier prompt; check integer `points` along each path.
- Trace relationships → `network` (`diagram` in Mermaid). Compare options →
  `comparison` (`title`, `baseline`, `result` as strings; use plain decimals
  for numeric scenarios). Supply results, not formulas.
- Compare time series → `tracks`: each needs `time`, `field` and exactly one
  `tableId` or `sourceId`. Check units and aggregation (default `avg`).

Single-page `definition` (check order and private notes on readback):

```json
{"shape":"frames","items":[{"title":"Arrival","text":"At the quay","notes":"Wide shot"},{"title":"Departure","text":"Last ferry"}]}
```

For repeated items replace `items` with `"fields":["title","text","notes"],`
`"rows":[["Arrival","At the quay","Wide shot"],["Departure","Last ferry",null]]`.
Each row matches field order; null omits a value. The initial top-level IDs
are `i1`, `i2`, … in input order. For an immediate correction use that ID
and the returned version. After reordering, IDs stay with their content.

For an explicitly numbered series, `{"shape":"frames","repeat":12,"items":[{"title":"Scene {{n}}"}]}`
expands one item, substituting 1 through 12 in its top-level strings only.
Use actual rows for distinct facts. Repetition is never persisted as a formula.

## Verify a correction

Use `select:"authoring"` for stable IDs and operation hints. For the storyboard
above, patch with the saved `pageId`, `spaceId`, `version` and these fields:

```json
{"ops":[{"op":"updateSlide","id":"i1","notes":"Pan left"}],"verify":["notes"]}
```

Expect `item` to equal `{"id":"i1","notes":"Pan left"}`; retain the new version.
Image slides store `text` as `caption`. For a prompt answer use `update` on
`i1-detail` with `text`, not the question `i1`. Tracks use `updatePanel`;
boards and annotated images use `updateCard`. Read complete pins before
replacing them. For batches and moves [verify by reading back](operations.md).

## Document composition

For peers use one row and two or three columns. For sequences use a vertical
list. Never use blank paragraphs to simulate spacing. Keep a subtree contiguous
in depth-first order. This example pairs an explanation with a linked view;
substitute real IDs, and confirm `viewId` belongs to that table.

```json
[
  {"kind":"row","id":"review"},
  {"kind":"column","id":"context","parentId":"review"},
  {"kind":"paragraph","id":"instructions","parentId":"context","text":"Review blocked items before the next window."},
  {"kind":"column","id":"queue","parentId":"review"},
  {"kind":"view","id":"exceptions","parentId":"queue","tableId":"<table-page-id>","viewId":"blocked"}
]
```

Keep each column meaningful when stacked. Put wide tables on their own row.
A `table` block is stored as a linked table with inferred types. Use it for
reference grids. For records a reader will filter, group or chart, create a
[table page](tables-and-views.md) and embed its view.
Use a pagelink for the source or next step. A table cell is plain text.

## Quality gate

- Read the saved version. Compare title, parent, child order, IDs and preserved
  fields against the pre-edit read. On conflict, reconcile against the new read.
- Open referenced tables, records, views and files with the audience's access
  in mind. Templates can retain bindings to the original table; check them.
- Validate totals against raw records. Exercise an empty result, missing value,
  combined filters and reset. Don't mutate a real record as a demonstration.
- If a browser is available, inspect a laptop and narrow phone: labels fit,
  charts have text equivalents, essential controls are keyboard reachable,
  and the whole page doesn't scroll sideways. Verify public rendering separately
  only when publishing was requested and approved.
