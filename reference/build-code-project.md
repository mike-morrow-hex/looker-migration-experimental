# Build the code project (Hex MCP)

How this coding agent builds the migrated dashboard **directly** in a Hex code
project with the Hex MCP code-project tools. Use it once you've resolved the
connection, fetched the contract, translated the LookML, and decided per cluster
whether it's semantic-backed or SQL-backed ([`semantic-projects.md`](semantic-projects.md)).

> **The live rules win.** `get_code_project_guide` returns the current authoring
> contract (topics `dag`, `apps`, `workflow`). Read `dag` before writing `dataflow/`
> or `hexdag.yaml`, and `apps` before writing React cells or the layout. Where it
> differs from this doc, follow the guide.

## The core principle: split the layers

1. **Data layer: `dataflow/` cells, gated.** Every number the dashboard shows is a
   named DAG artifact: a semantic query (`*.query.yml`) or a warehouse SQL cell
   (`*.sql`), plus local companion cells for ratios, table calcs, and KPI scalars.
   These run through the full SQL-fidelity gate ([`sql-review.md`](sql-review.md)).
2. **Presentation layer: React cells.** Each tile and filter is a named React cell
   under `presentation/apps/app/src/cells/` that **reads an artifact** (or a
   parameter) and never queries the warehouse itself. `App.tsx` mounts only named
   cells. Metric math belongs in `dataflow/`, not in React.

⚠️ **Never let the app compute the numbers.** If a chart needs a share, a running
total, or a filtered subset, add a companion cell in `dataflow/` and point the chart
at it. That keeps every displayed value evaluable, so the gate stays valid.

---

## 1. Session and project

1. `create_agent_run` once. Keep `agentChatThreadId` + `runId`; pass them only to
   tools that declare them (for example `get_code_project_guide`).
2. `get_code_project_guide` with topic `dag`, then `apps`.
3. `create_code_project {title: "<Looker dashboard title>"}` → `projectRefId`,
   `editorUrl`. **Give the customer the `editorUrl` right away.** Record both in the migration log.
4. `list_code_project_files` and read `hexdag.yaml` and `presentation/apps/app/`
   before editing them. Writable paths are `hexdag.yaml`, `dataflow/`,
   `presentation/`, and `working/`. Never edit generated stubs or `_hexdag/`.

## 2. The migration plan (`working/plan.md`)

Write the plan into the project with `write_code_project_file` at
`working/plan.md`. It's your working memory across the build and the customer's
record of what was migrated. Keep it to a page or two; intent, not prose.

1. **What the dashboard is + who it's for.** One or two sentences.
2. **Data source.** The Hex data connection + its `sourceAlias`, database/schema,
   tables, and the explore's **joins** (keys + `relationship:` cardinality). Resolve
   every `view.field` id through its LookML `sql:`, not its label.
3. **Semantic project (if any).** Its name and id, the models/views it supplies, and
   which clusters use it. Clusters that fell back to SQL, and why.
4. **Shared filters (the population).** Every explore-scope `sql_always_where` /
   `always_filter` / `conditionally_filter` and every dashboard filter whose default
   the tiles `listen` to. Flag week-anchor and relative-date subtleties.
5. **Parameters + scope.** For each Looker `parameter` / dashboard filter: control
   type, default, allowed values, and which cells it affects
   ([`lookml-semantics.md`](lookml-semantics.md) §7). For Liquid-driven params, what
   each value does and the branch resolved per tile ([`liquid.md`](liquid.md)).
6. **Cells.** One line per `dataflow/` cell: name, backing (semantic or SQL), grain,
   what it computes, and the LookML construct it came from. Include every companion
   (running totals, other table calcs, ratios, KPI scalars).
7. **Tiles.** One line per tile: exact title, chart type (from `vis_config.type`),
   x / y + aggregation, color/pivot split, sort, number format, and the artifact it
   reads. Vis-level math (`show_dropoff`, `stacking: percent`) is a display setting.
8. **Layout.** The row-by-row order from the contract's active `dashboard_layout`
   ([`gotchas.md`](gotchas.md)).
9. **Styling spec.** Per tile: hex colors from `vis_config.series_colors` /
   `color_application`, `value_format_name` formats, tooltip fields, time windows.
   Extract the values; don't eyeball the PNG. The visual-QA loop diffs against this.
10. **Gaps.** Maps, merged results, exotic table calcs, user-attribute RLS,
    cross-filtering, and **source defects reproduced for parity** (see
    [`sql-review.md`](sql-review.md), "When Looker's own number is wrong").

The plan's `{{ }}` tokens are inert here; `working/` isn't rendered.

## 3. Connection, semantic project, parameters (`hexdag.yaml`)

1. `link_code_project_data_connection {projectRefId, dataConnectionId}` → returns
   the `sourceAlias` (the `databases:` key in `hexdag.yaml`). If it returns a link
   instead, the connection needs the user's authentication: give them the link, wait,
   and retry. → [`connection-mapping.md`](connection-mapping.md).
2. **Semantic project (only an existing, published one).** Add it under
   `semantic_projects:` in `hexdag.yaml` with `edit_code_project_file`; full shape
   and checks → [`semantic-projects.md`](semantic-projects.md). Re-read the reload
   result; a failed link shows up as a reload warning.
3. **Parameters.** Every Looker dashboard filter or `parameter` that the app must
   expose becomes a project parameter. The easiest route is
   `create_code_project_input` (step 6), which creates a missing parameter for you.
   Declare by hand in `hexdag.yaml` only when no input fits:
   ```yaml
   parameters:
     region:
       type: string
       nullable: false
       default: "West"
     date_range_start:
       type: date
       nullable: false
       default: 2025-01-01
   ```
   Types include `string`, `bool`, `int`, `float`, `date`, `timestamp`,
   `timestamptz`, and Arrow list types such as `List(Utf8)` for multi-selects.

## 4. Data-layer cells (`dataflow/`)

One cell per cluster ([`lookml-semantics.md`](lookml-semantics.md) §9), plus
companions. Name files after the cluster (`dataflow/funnel_base.sql`); the artifact
name is what charts read.

### Warehouse SQL cell (SQL-backed cluster)

The first line selects the connection; without `source`, the cell runs in an empty
local DuckDB and fails on warehouse tables.

```sql
{{ config(source="warehouse", result="table") }}
SELECT
  DATE_TRUNC('month', o.created_at) AS created_month,
  o.channel,
  COUNT(DISTINCT o.order_id)        AS orders,
  SUM(oi.sale_price)                AS revenue
FROM analytics.orders o
JOIN analytics.order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'                      -- explore sql_always_where
  AND o.created_at >= {{ date_range_start }}       -- dashboard filter (bound value, unquoted)
  {% if regions %}AND o.region IN {{ regions | array }}{% endif %}
GROUP BY 1, 2
```

- `{{ value }}` binds a prepared value. **Never quote it** (`'{{ x }}'` is wrong).
- Filters: `| literal` (inline a trusted value), `| array` (non-empty list; guard
  with `{% if %}`), `| column` / `| alias` (identifiers), `| table` (local DuckDB
  only). There's no `sqlsafe` filter. Unsupported tags include `capture`, `with`,
  `autoescape`, `filter` blocks, and `do`.
- Write the warehouse's dialect, not Snowflake by default
  ([`lookml-semantics.md`](lookml-semantics.md)). Snowflake upper-cases unquoted
  aliases; quote aliases the app reads by name, or read them upper-case.
- Port the LookML *logic*. Use `looker_fetch.py sql` to cross-check structure; don't
  paste it (`LOOKER_SCRATCH` names, expanded PDTs).

### Semantic query cell (semantic-backed cluster)

`dataflow/<cluster>.query.yml` against the linked semantic project. Exact keys,
field naming, and Hex Calc `expr` rules → [`semantic-projects.md`](semantic-projects.md).

### Companion cells (ratios, table calcs, KPIs)

A warehouse cell can't read another artifact. Do companions as a **local DuckDB SQL
cell** (no `source`; DuckDB dialect) that reads upstream artifacts with `| table`, or
as a Python `@cell`:

```sql
{{ config(result="table") }}
SELECT
  created_month,
  channel,
  revenue,
  SUM(revenue) OVER (PARTITION BY channel ORDER BY created_month) AS running_revenue
FROM {{ funnel_base | table }}
```

KPI scalars are the same: a one-row companion. Ratios are `SUM(num) / NULLIF(SUM(den), 0)`
at the target grain, never an average of pre-aggregated ratios.

### After every write

Each write reloads the DAG. Read `reloadError` and `lintAdvisories` in the result and
fix them before writing the next cell. Then check values with
`evaluate_code_project_artifacts {projectRefId, artifactNames: [...], parameters?}`.
The preview is capped (about 1 MiB combined); pass `limit`, or evaluate one artifact
at a time on wide tables. This is where the SQL-fidelity gate runs
([`sql-review.md`](sql-review.md)).

## 5. Tiles → React cells

Map each tile to the closest generator, then customize the generated source if
needed. Each call creates a named cell, builds it, and returns its source path and
`cellName`.

| Looker `vis_config.type` | MCP tool + config |
|---|---|
| `looker_column`, `looker_bar`, `looker_line`, `looker_area` | `create_code_project_chart` with `chart.type: "cartesian"` |
| `looker_pie`, `looker_donut_multiples` | `create_code_project_chart`, `"donut"` |
| `looker_scatter` | `create_code_project_chart`, `"scatter"` |
| combo / dual-axis (`series_types` mixing bar + line) | `create_code_project_chart`, `"barline"` |
| `looker_grid` heat coloring, punch-card | `create_code_project_chart`, `"heatmap"` |
| `looker_waterfall` | `create_code_project_chart`, `"waterfall"` |
| `single_value`, `looker_single_record` | `create_code_project_kpi_card` |
| `table`, `looker_grid` | `create_code_project_display_table` |
| `looker_funnel` | `"cartesian"` bar over a funnel-step artifact; compute drop-off in a companion |
| `looker_map`, `looker_geo_*`, custom/marketplace viz | no generator: a custom React cell (read the starter app first), or flag as a gap |
| `text` tiles, `body_text` | a small custom React cell, or a heading in `App.tsx` |

Call shape (data always points at a gated artifact):

```json
{
  "projectRefId": "<projectRefId>",
  "name": "Revenue by month",
  "data": { "type": "artifact", "name": "funnel_running" },
  "chart": { "type": "cartesian", "baseAxisField": "created_month", "valueAxisField": "revenue" }
}
```

Add display labels, numeric formats, series colors, and category ordering from the
styling spec where the tool accepts them; otherwise edit the generated cell's props.

## 6. Dashboard filters → inputs

`create_code_project_input {projectRefId, name, label, input}` creates a named input
cell and any missing parameter. Supported kinds: `select`, `multiselect`, `switch`,
`date`, `dateRange`.

| Looker filter / parameter | Input |
|---|---|
| `field_filter` on a string dimension, single value | `select` |
| `field_filter` allowing multiple values, `allowed_value` list | `multiselect` (`List(Utf8)` parameter + `\| array` in SQL) |
| `yesno` | `switch` |
| a single date | `date` |
| relative date / date range (`7 days`, `this quarter`) | `dateRange`, defaulted to the resolved window ([`lookml-semantics.md`](lookml-semantics.md) §7) |
| `parameter` with Liquid branches (field picker, granularity) | `select` over the `allowed_value`s; the SQL or a companion branches on it ([`liquid.md`](liquid.md)) |

Filters whose options come from data (a `suggest_dimension`) need an artifact of
distinct values for the input to list. Any custom control must be a named React cell
that uses `useParameterState` and declares the parameter in `writableParameters`.

## 7. Assemble the app

1. `scaffold_code_project_app {projectRefId, title, cells: [{name, role?, group?}]}`
   with every input and tile cell, in the contract's `dashboard_layout` row order
   (inputs first, as Looker shows its filter bar). It writes `App.tsx`, reloads, and
   builds. It refuses once `App.tsx` exists; after that, mount new cells by editing
   `App.tsx`.
2. **One dashboard per project.** Don't combine several Looker dashboards into one
   code project. This skill migrates a single dashboard per run.
3. `check_code_project_app` → build status + `previewUrl`. Fix build errors in the
   source; don't retry unchanged.
4. Hand off to the visual-QA loop ([`visual-qa-loop.md`](visual-qa-loop.md)).

### Styling

- Colors and formats come from the styling spec, applied through the chart's
  props (or the generated cell's props). Use the app's theme rather than hard-coding
  page-level styles.
- Leave cosmetic-only knobs to defaults; spend effort on series colors, number/date
  formats, titles, ordering, and layout order: what a viewer notices first.

## 8. Handoff

- Share the `editorUrl` (and the checked `previewUrl`). Publish with
  `publish_code_project_app` only on request.
- Report separately: **build passed** (`check_code_project_app`), **calculations
  verified** (the gate), **preview inspected** (screenshots), **interactions
  tested** (by the customer; screenshots and evaluation don't prove controls work),
  **published** (or not).

## Cheat-sheet

- `create_agent_run` → `get_code_project_guide` (`dag`, `apps`) → `create_code_project` → share `editorUrl`.
- `write_code_project_file` `working/plan.md`.
- `link_code_project_data_connection` → `sourceAlias`; `semantic_projects:` in `hexdag.yaml` if reusing one.
- `dataflow/*.sql` (`config(source=…)`) / `*.query.yml` + local companions → `evaluate_code_project_artifacts`.
- `create_code_project_chart` / `_kpi_card` / `_display_table` / `_input` → `scaffold_code_project_app` → `check_code_project_app`.
- `get_code_project_screenshot` + `get_code_project_console` → fix → repeat.
