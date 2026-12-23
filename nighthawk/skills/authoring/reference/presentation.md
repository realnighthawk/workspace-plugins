# Finish what the reader sees

A page is finished when a reader can find it, see what matters at a glance
and narrow the data without editing it. Archive draws the layout. The author
supplies the metadata, field types and views that make it work.

## Checklist

1. **Identity.** Give every notebook an `icon` and every notebook and
   browsable page a one-sentence `description` with `setMeta`; pages take their
   icon from their kind. Add a notebook cover when a relevant ready image File
   exists. Keep icons, covers and descriptions a person chose unless asked.
2. **Typed data.** Categories are `status` (one value) or `tag` (several),
   not text. Use `number` with `presentation.units`, `date` or `datetime`,
   `checkbox` and `url` for links to originals. Without these types the reader
   gets no filters, colours, boards, calendars or charts.
3. **Views that answer questions.** Besides the full list, add the views the
   reader needs: what needs attention (filtered), where things stand (board or
   chart grouped by status) and, with a date field, when (calendar). Name each
   view after the question it answers.
4. **Lead with the answer.** On a page, embed the view or panel for that
   page's question before supporting prose. Show a count, progress or
   distribution as a panel, not a sentence that will go stale.
5. **Monitor with a Dashboard** when a reader checks three or more live numbers
   or lists from tables. See [dashboards](dashboards.md).
6. **Check it rendered.** Open the page at laptop and phone widths: filters
   appear, status cells are coloured, charts have labels and nothing scrolls sideways.

## Icons

On a notebook: `{"op":"setMeta","icon":{"name":"database"},"description":"…"}`. Names:
`activity`, `aperture`, `book`, `book-open`, `calendar-days`, `clothing`,
`cloud`, `coffee`, `compass`, `database`, `document`, `event`, `flight`,
`food`, `gear` (a camera), `gift`, `health`, `home`, `idea`, `layers`,
`lightbulb`, `marketing`, `money`, `other`, `paw-print`, `pen-tool`, `people`,
`plane`, `shield-check`, `shopping`, `software`, `star`, `stay`, `transit`,
`travel`, `tree-pine`, `visit`, `work`. The server rejects any other name and
returns the current list. When no name fits, use `{"emoji":"🛰️"}`. Pick by
the notebook's job (`calendar-days` for a schedule, `shield-check` for gates
and `database` for a data model). Archive colours icons and picks page icons.

Option icons appear before a status or tag value in cells, pickers and
boards. Set them with `presentation.icons` in the table schema:
`{"lane":{"Must do":"star","Waiting":"people"}}`. Use them for a few
categories with obvious pictures, not for every field.

## Filters

Every table view, including one embedded in a page, lets readers add filter
chips on any typed field and sort by a column header. **Status** and **tag**
fields offer a checklist of the configured `presentation.options` and values in
use, including **No value**; Dashboards offer only these. Nothing is saved
unless an editor saves the view. Make a dimension a status or tag so readers
can tick its values; split compound values: `env` and `cpc`, not `prod-yes`.

A `table` block in a Doc becomes a linked table. Its types are inferred: all
numbers become `number`. A column of at least four values with at most 12
distinct ones, each repeated, becomes `status`. Everything else is
`shorttext`. For small or categorical data, create the table with a schema
instead, or retype afterwards.

### Retype a column that already has values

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

## Status conditions

Name options freely. Say what each one means with `presentation.conditions`;
Archive picks the colour. Words in a label never colour it, and an option
without a condition is neutral. Conditions: `done`, `active`, `waiting`,
`planned`, `at-risk`, `failed`, `inactive`.

`{"conditions":{"approval":{"Yes":"done","Partial":"active","Missing":"failed","Not needed":"inactive"}}}`

Leave categories that are not states (a region, a verdict) without
conditions. Pills appear in tables, lists, boards (column headers), record
fields and dashboard `matrix` and `timeline` panels.

## Charts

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
