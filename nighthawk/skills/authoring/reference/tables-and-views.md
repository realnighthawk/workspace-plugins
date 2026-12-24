# Tables, views and records

Choose one record per entity or event. Use a stable external identifier for
repeat imports. Look up the existing row before creating a duplicate. For a
trend, store one observation per timestamp; today's state cannot reconstruct
yesterday's history.

## Create a table in one call

Send records with `workspace_create_page` (add `parentId` inside a notebook).
Archive reads the types and column order from them and adds the full list, a
board and a calendar where the fields allow.

```json
{"spaceId":"<space>","preset":"table","title":"Work items",
 "schema":{"presentation":{"conditions":{"stage":{"Ready":"planned","Blocked":"failed","Done":"done"}},"notes":{"stage":"why"}}},
 "records":[{"title":"Review","properties":{"stage":"Blocked","why":"Waiting on access","due":"2027-01-08","done":false}}]}
```

A field named in `conditions` or `notes` is a status. Other short text becomes
one when values repeat: at least four values, at most 12 distinct. State a type
in `schema.fields` when the records can't show it; then list every field.
`presentation.options` sets workflow order and `units` a number's currency or
unit (`{"cost":"JPY"}`). `definition.views` replaces the default views, so send
it only for a view the person asked for. Errors name the layer that failed:
**values** (fields), **components** (presentation), **frame** (views), then
each record. See [meaning and charts](presentation.md).

For an existing table, inspect `workspace_read_table` with `pageId` and
`select:"schema"` before inserting. A schema **replacement** needs a full read:
preserve the complete field map, presentation and relation targets. Retyping
or removing a field clears its values. To convert a text column with data to
`status`, follow [retype a column](presentation.md#retype-a-column-that-already-has-values).

## Add records to an existing table

Use one `workspace_create_page` call per table for up to 200 **supplied** rows:

```json
{"spaceId":"<space>","preset":"record","parentId":"<table>","records":[
  {"title":"Review","properties":{"stage":"Ready","done":false}},
  {"title":"Schedule","properties":{"stage":"Blocked","labels":["ops"]}}
]}
```

The default reply is `{"created":2}`. Add `returnIds:true` only when linking
or editing the new rows immediately. IDs follow input order; each record starts
at version 1. Split larger inputs by table, 200 rows and 1 MiB per request.
Validation failures reject the whole batch; fix the indicated row (1-based).
After a timeout, check for existing records before resending. For one row with
blocks, use the single `title`, `properties`, `blocks` form instead of `records`.
For edits, read the record version and use `setProperty` or `clearProperty`.

## Types and filters

- `shorttext`, `longtext`, `number` (JSON number), `checkbox` (boolean),
  `date` (YYYY-MM-DD), `datetime` (UTC, exactly `YYYY-MM-DDTHH:MM:SSZ`, no
  fractional seconds; keep the original zone in a separate field if needed), `status` (one option),
  `tag` (string array), `textlist`, `url`, `email`, `phone`, `emoji`, `file`,
  `object` (page ID), `objectlist` (IDs), `map`, `expression` (read-only).
- Separate independent dimensions into named properties. `env` and `cpc`
  are fields; `prod` and `no` are values. Page tags organize pages, not rows.
- Saved filters combine with AND. `is` matches a whole value or array member;
  `contains` matches substrings. Other ops: `is_not`, `gt`, `lt`, `is_empty`,
  `is_not_empty`, `is_any` (`values` list). Omit a rule for All. An empty value means missing.
- For personal inspection use viewer filters; never edit cells or overwrite a
  shared view to answer a temporary question. Use `insertView` or `updateView`
  for requested saved views. See [operations](operations.md).
- Web layouts: `table` (`group` bands rows under each value), `list`, `gallery`, `board` (`group`), `calendar`
  (`dateField`), `chart` (`group`, `chartKind`: bar, line, donut, heatmap;
  `aggregate`: count, sum, avg, min, max; `measure` for non-count). Add one
  with `{"op":"insertView","view":{…}}` on the table page. A Doc `view` block
  pins one saved view (`viewId`) with its filter chips and shows up to 50
  rows. Use `view` with `panel` to embed a metric or chart. Always calculate
  against the full filtered set, not the preview.
