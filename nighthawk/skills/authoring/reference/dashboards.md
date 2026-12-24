# Dashboard authoring

Use a Dashboard when the reader should see what changed, what needs attention,
and where to act. Start from one question and one real source. For a single
breakdown, a saved Table chart may be enough. Dashboards are workspace-only.

## Start compact

Use `preset:"spatial"`, `mode:"dashboard"` and this `definition` shape. Substitute
real IDs and fields. No dimensions, styles or repeated source IDs are necessary.

```json
{"tableId":"<table>","panels":[
  {"title":"Work items"},
  {"title":"Blocked","where":{"stage":"Blocked"}},
  {"group":"stage"},
  {"kind":"progress","field":"done"},
  {"viewId":"open","action":"done"}
]}
```

`{"tableId":"<table>"}` alone gives a count, status bars, a timeline and the records.
Use a definition-level `tableId` or `sourceId` as the default for new panels.
Archive resolves it on write. Individual explicit sources override the default.
`group` implies bars, `viewId` implies a table, and an otherwise untyped data
panel counts records. Specify `kind` to override. Archive sizes and places
panels from their kind and content; never send `span`, `rows` or `size`. Use short IDs for items you will revisit;
otherwise discover generated IDs via `select:"outline"`. Prefer `updatePanel`
over resending a definition. See [operations](operations.md).

## Bind before designing

Instead of `panels`, supply `recipe` alongside a source to expand a reusable
layout: `overview` (optional `group`, `dateField`), `progress` (`field`, optional
`value`), `trend` (`field`, `dateField`, optional `aggregate`, default `avg`).
Read the outline and edit expanded IDs as usual. For sampled history use a
listed `history.<id>` with `dateField:"timestamp"` and `field:"records"` or
`"sum_<numericField>"`. Never substitute a stale result for current data.

Intervals, directions and category order come from the table ([charts](presentation.md#charts)).

Metric: `{"calculation":"percent","field":"used","compareField":"capacity","threshold":{"op":"gt","value":70,"label":"Above target"}}`.
`percent`, `ratio` and `difference` compare sums over rows containing both
numbers. No pairs or a zero denominator gives no result. Metric and progress
thresholds use `gt`/`lt` on displayed units. Verify units before comparing.

1. Discover the table and read `workspace_read_table` with `spaceId`,
   `pageId` and `select:"schema"`. Check exact field names, formats, options, saved view IDs, units,
   missing values and a few representative records. A hidden field can still
   filter. `tableId` without `viewId` means all active records.
2. For external data use `workspace_read_provider_sources` to list sources, then
   call it with `sourceId` and `select:"schema"`; sample only needed fields.
   Store that `sourceId` **instead of** `tableId`; never put credentials, API
   URLs or scripts in a page. No configured provider? Report the missing binding.
   Do not silently substitute a static snapshot. External rows cannot be edited.
3. Decide the denominator. Combine saved view and panel filters first; the
   viewer's temporary status/tag filters and date range narrow matching fields
   across panels. A field missing on another table does not constrain that table.
   Make differing scopes obvious in the panel titles.

### Practical provider bindings

Use only fields returned by the source. Names and ID paths are configured by
the deployment; examples below are suggestions, never assumed schema.

- Jira: group open issues by status, use a due-date timeline and drill into
  the exception count. A Jira status is not authorization to change it.
- Grafana: separate active from suppressed alerts before reporting incident
  counts. Alert fingerprints identify alerts, not unique services.
- Prometheus: use an instant vector for current state. For a range, group a
  line chart by the sample timestamp and aggregate the numeric measurement,
  not the number of samples. Filter labels to one series unless combining
  them is meaningful. The fetch timestamp is not the sample timestamp.
- GitHub: the repository issues connector excludes pull requests. Confirm
  the selected state and use whole label matches rather than substrings.
- Sheets: confirm the range includes all relevant records. Check unique IDs,
  units, numeric types and missing cells before totaling values.

When a provider isn't listed, use the owner-only [connection tools](tools.md#workspace_list_provider_connections)
to check disabled sources and test mappings before saving. For credentials or
if those tools are unavailable, use **Settings → Data sources**. Use
`workspace_read_provider_sources` again to verify the source ID and schema.
Private-network connections require deployment configuration.
Don't request a token in chat, turn an embed into a data source, or put a
query or endpoint into the dashboard definition.

## Example: work queue

Send this shape to `workspace_create_page` after replacing IDs and confirming
the schema in [Tables and views](tables-and-views.md). Only include `action`
if the user wants direct record updates. Keep the completion denominator on all
items, not the `open` view.

```json
{
  "spaceId":"<space>","parentId":"<notebook>","preset":"spatial","mode":"dashboard","title":"Work queue",
  "definition":{"refreshSeconds":30,"panels":[
    {"id":"total","kind":"metric","title":"Work items","tableId":"<table>"},
    {"id":"blocked","kind":"metric","title":"Blocked","tableId":"<table>","filters":[{"field":"stage","op":"is","value":"Blocked"}]},
    {"id":"done","kind":"progress","title":"Completion","tableId":"<table>","field":"done","value":"true"},
    {"id":"stage","kind":"bar","title":"By stage","tableId":"<table>","group":"stage"},
    {"id":"deadline","kind":"timeline","title":"Open by due date","tableId":"<table>","viewId":"open","field":"due"},
    {"id":"queue","kind":"table","title":"Open items","tableId":"<table>","viewId":"open","action":"done"}
  ]}
}
```

## Choose the encoding

| Question | `kind` | Required semantics |
|---|---|---|
| How many / how much? | `metric` | `aggregate` defaults to `count`. `sum`, `avg`, `min`, `max` require numeric `field`. Missing numbers are excluded, zero counts. |
| How far along? | `progress` | `field` checkbox or status, `value` matching the completed state. Show numerator and denominator. |
| Compare groups | `bar` | `group`; to aggregate numbers, `fields` lists 1–10 numeric fields (not `field`), one bar per field, first leading. Tags may count a row in several groups. |
| Parts of a whole | `donut` | One mutually exclusive `group`, few categories, positive total, no negative amounts; `fields` with one entry to sum a number. |
| Trend | `line`, `sparkline` | Chronologically sortable `group` such as ISO day; `fields` (line 1–10, sparkline 1) with aggregation and units. Use recorded observations only. |
| Concentration | `heatmap` | `group` and aggregate over `fields` with one entry. Include numbers; never rely on hue alone. |
| Which items need attention? | `matrix`, `timeline` | `field` status/checkbox for matrix, date/datetime for timeline. Status values render as pills coloured by [condition](presentation.md#status-conditions); charts don't colour by status. |
| Inspect or act | `table` | `viewId` controls columns. `action` names **one** checkbox or option-backed status for editors. Omit for monitoring. |
| Where? | `map` | Workspace `imageFileId`, `field` and `pins:[{"recordId":"…","x":25,"y":60}]` in percent from top left. Use stable record IDs. |
| How are parts connected? | `diagram` | Mermaid in `text`. With a source interpolate `{{count}}` or `{{value}}` into a quoted label. |
| Reference / next step | `image`, `link`, `countdown` | Respectively `imageFileId`, `pageId`, `date` (ISO timestamp with zone). |
| Show a video or a real map | `embed` | `url`: an ordinary YouTube, Vimeo, Google Maps, OpenStreetMap, Figma or other supported link; stored as the player URL. Content, not data. |

## Composition and safety

- Use stable, unique panel IDs. Aim for 3–7 panels, 48 maximum. Put
  exceptions first in reading order; Archive sizes panels and stacks them on
  mobile. Avoid filler.
- Name the source of each metric. A selection, drill-down or refresh is not
  an edit. `action` directly changes a record; it is never a workflow approval,
  remote API call or access grant. Prefer a link to the full procedure for
  consequential work. Viewers can filter and inspect, not mutate.
- `refreshSeconds` is 5–3600 (default 30). Local changes also trigger refresh.
  Provider caching may extend the data age. Distinguish retrieval time from
  the upstream observation time. Never interpret an unavailable source as zero.
- Read back the changed panels by ID and verify a total with a filtered aggregate.
