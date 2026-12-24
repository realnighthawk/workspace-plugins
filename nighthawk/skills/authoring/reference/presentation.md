# State meaning, not design

Archive chooses field types, column order, first views, icons, covers, colours
and sizes. A person's own choices stay. Your part is what the values can't say:

- `conditions`: what each status means (below).
- `units`: a number's currency or unit. `directions`: which way is good.
- `notes`: the text field that explains a status.
- Separate dimensions: `env` and `cpc`, not `prod-yes`. Dates as `YYYY-MM-DD`,
  numbers as JSON numbers, several labels as an array.
- The answer first: open a page with the view or panel for its question, not a
  sentence that will go stale.

Give an explicit `schema.fields` only when a type can't be read from the
records, such as a formula, a relation or an empty column. In a Doc, a `table`
block becomes a linked table that infers only numbers, statuses and text.

## Status conditions

Name options freely. Say what each one means with `presentation.conditions`;
Archive picks the colour. Words in a label never colour it, and an option
without a condition is neutral. Conditions: `done`, `active`, `waiting`,
`planned`, `at-risk`, `failed`, `inactive`.

`{"conditions":{"approval":{"Yes":"done","Partial":"active","Missing":"failed","Not needed":"inactive"}}}`

Leave categories that are not states (a region, a verdict) without
conditions. Pills appear in tables, lists, boards (column headers), record
fields and dashboard `matrix` and `timeline` panels.

## Retype a column that already has values

`workspace_update_table_schema` refuses (409) to retype a field with values,
and `workspace_change_table_field` with `retype` clears that field on every row.
To convert without loss:

1. Read every row with `fields:[<field>]`, following `nextOffset`. Keep the ID,
   value and record version of each row. Count rows per value.
2. Retype the field. Then replace the schema with the full field map and add
   `presentation.options` in workflow order (for a `number`: `units`), keeping
   existing presentation keys.
3. Restore values with `updateRecord` ops (≤200 per call) using the new record
   versions. Read again and compare per-value counts with step 1.

Saved views keep their filters. A `contains` rule on a status still works.
Prefer `is` or `is_any` after conversion.

## Charts

Archive adds the first views itself. Use this when a question needs another one.

Archive picks every colour; never describe one. Bar and line compare 1–10
measures over the same categories (`fields` on a panel, `measures` on a chart
view), the first one leading; donut, heatmap and sparkline take one. Charts
don't use status colours. Categories follow meaning: dates chronologically,
numbers ascending, options in option order, anything else in record order (the
view's sorts, else the order the records were written), so write a sequence
in order. Group by `name` for one bar per record. Multiple `line` panels on a
Dashboard share a time axis. There are no pie (use `donut`), area, scatter or
stacked charts or log scales.

State what numbers mean once, on the table, never per chart:

- `presentation.intervals`: `{"Score":["CI low","CI high"]}`, low then high
  number fields. A category made of one record draws a whisker.
- `presentation.directions`: `higher-better` or `lower-better` per number
  field. A measure that goes below zero is toned by side, and the chart writes
  the hint ("Higher is better"). Without one a negative value is not marked.
- `presentation.qualifiers`: `{"Δ":"Verdict"}` names the status field whose
  [conditions](#status-conditions) mark each record's value: significant or
  not, production or superseded. Bars take that condition's tone (`inactive`
  recedes) and it wins over a direction. Options without a condition keep the
  series colour, so leave the one you want to stand out without a condition.

A metric compares with other records through `baseline`:
`{"kind":"metric","field":"Req/h","aggregate":"sum","where":{"name":"Now"},"baseline":{"where":{"name":"Before"}},"calculation":"ratio"}`
shows the panel's value and "5.6× vs Before, 78". Values spanning 100× or more
switch to a log scale on their own.

Archive sizes every chart and list from its content, so nothing scrolls inside
a panel; slides and cards show the leading rows and "+N more".

Keep numbers in `number` fields with `presentation.units`, never text such as
"45.8 s" or "73.3–88.3": a chart cannot read text. Convert as in
[retype a column](#retype-a-column-that-already-has-values), restoring
values with `setProperty`.

| Question | Use |
|---|---|
| How many in each state? | Table view `layout:"chart"`, `chartKind:"bar"`, `group` |
| Compare measures per item (A vs B per benchmark) | `chartKind:"bar"`, `group:"name"`, `aggregate:"sum"`, `measures:["A","B"]` |
| Share of a whole (≤6 states) | `chartKind:"donut"` |
| Change over time | `chartKind:"line"` grouped by an ISO date field |
| Where is it concentrated? | `chartKind:"heatmap"` |
| Work by state, movable cards | `layout:"board"`, `group` (status or checkbox) |
| What happens when | `layout:"calendar"`, `dateField`; or a `timeline` panel |
| Single number, goal, list | `metric`, `progress`, `matrix`, `sparkline` panels |

Chart views take `aggregate` (`count` by default, or `sum`, `avg`, `min`,
`max` with numeric `measures`). Add views with `insertView` on the table page.
To place a chart in a Doc, embed that view
(`{"kind":"view","tableId":"…","viewId":"by-state"}`) or a panel
(`{"kind":"view","id":"held","panel":{"tableId":"…","kind":"metric","where":{"stage":"Held"}}}`).
Panels accept `where` or `filters` (`is`, `is_not`, `contains`,
`is_empty`, `is_not_empty`, `gt`, `lt`), not `is_any`.
