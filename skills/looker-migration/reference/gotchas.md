# Gotchas & quirks (parsing rules, Looker API, code projects, layout)

Consult these when you hit the relevant step. The parsing rules are correctness
landmines — getting them wrong produces silently-wrong numbers, not errors.

---

## LookML / contract parsing correctness rules

- **Resolve fields by definition, not by label.** A tile's `fields` are
  `view.field` ids; the humanized label a user sees can be renamed or reused.
  Resolve each id through its view's `dimension`/`measure`/`dimension_group`
  `sql:` so you port what it actually computes. This includes **the same caption on
  two joined views** (a `region` on both `customers` and `stores`) — only the
  qualified `view.field` id resolves which view the tile reads. A label-only match
  silently picks the wrong view and the wrong numbers.
- **`tileType` is `query.vis_config.type`, not `element.type`.** `element.type` is
  always `"vis"` for chart tiles (`"text"` for text tiles) — reading it gives every
  chart the same wrong kind. The fetch script already reads `vis_config.type`; if a
  tile shows the wrong chart kind, re-fetch the contract.
- **`.dashboard.lookml` files (offline path) use a different shape** than the API
  contract. Map them like this:

  | API contract | `.dashboard.lookml` |
  |---|---|
  | `query.vis_config.type` | the element's `type:` (`looker_column`, `looker_grid`, `text`, …) |
  | `result_maker.filterables[].listen` | the element's `listen:` map (`Filter Name: view.field`) |
  | `dashboard_filters[]` + default | top-level `filters:` with `default_value:` |
  | layout `row/column/width/height` | `row` / `col` / `width` / `height` on each element |
  | `query.fields/sorts/limit/pivots` | the element's `fields:` / `sorts:` / `limit:` / `pivots:` |

  Vis settings (`show_dropoff`, `stacking`, `trellis`) sit directly on the element.
- **`dynamic_fields` is a JSON string.** Table calcs / client-side custom measures
  arrive as a JSON-encoded string on the query, not a nested object — the fetch
  script `json.loads` it. These run **after** the SQL, so `looker_fetch.py sql`
  does NOT include them; translate them to `OVER()` yourself (see
  [`lookml-semantics.md`](lookml-semantics.md) §7.5) and parity-check the final
  numbers via `looker_fetch.py query` (which does include them).
- **Sweep ALL filter scopes.** Looker filters live at several scopes:
  - **tile** (`query.filters`) — stays **per-tile** (in that tile's cell or a
    companion); it doesn't belong in the shared `WHERE`.
  - **dashboard filter** (`dashboard_filters[]`) with a **default** that tiles
    `listen` to (via `result_maker.filterables[].listen`) — applies to every
    listening tile → the shared `WHERE` (as the rendered default).
  - **explore `always_filter` / `sql_always_where` / `conditionally_filter`** —
    apply to **every** query on the explore → the shared `WHERE`.
  - **`access_filter`** (user-attribute row security) — see RLS below.

  A missed shared-scope filter silently changes every total. ⚠️ A dashboard filter
  a tile does **not** listen to is not a predicate on that tile — check the
  `listen` map, don't assume every filter hits every tile. The reverse also holds:
  a tile can listen to a parameter that none of its fields use, so it has no effect
  there. Wire the Hex parameter only into the cells it actually changes.
  - A filter is not just a `WHERE`: a filter on a joined or nested view **adds that
    join** to the tile's query and can switch its measures to symmetric aggregation
    (lookml-semantics §5).
  - A relative-date default (`7 days`) can return **nothing** on stale, sample, or
    export-lagged data. Check the window has data before parity, and note that a
    rolling default becomes a fixed default in Hex unless you compute it.
- **Joins fan out — check `relationship:`.** A `one_to_many` / `many_to_many` join
  multiplies base rows, inflating every `SUM`/`COUNT`. `type: count` on a joined
  view must become `COUNT(DISTINCT <that view's PK>)`. Prove no fan-out with a
  differential probe (see [`sql-review.md`](sql-review.md) §4b).
- **Preserve field data types — dates especially.** Keep `dimension_group`
  timeframe fields as real DATE/TIMESTAMP end-to-end; don't cast a date to a string
  (breaks the chart's date axis) and don't bind a numeric proxy (`MONTH_NUM`, a
  `..._period` integer) to a date axis just because the name fits — Hex's
  date axes and time grains break. ⚠️ **LookML metadata / a dimension `type:` can
  mislabel; the warehouse is authoritative.** Check the real type against the
  connection (`run_code_project_sql` and read the returned column type), don't
  trust the LookML. And **use `looker_fetch.py sql`** to see which physical column
  a `dimension_group` actually truncs.
- **Row-level security (`access_filter` / user-attribute Liquid) — never silently
  drop.** Static `sql_always_where` (no user attribute) is just scope → port into
  the shared `WHERE`. User-attribute-driven scoping → ⚠️ no confirmed code-project
  equivalent of Looker user attributes. Warehouse queries run with the viewer's
  connection identity, so warehouse-side policies may cover it; otherwise treat it
  as **needs setup**. Whatever mechanism you use, **test it as a restricted user**
  with the customer, and record the outcome per finding (ported+tested /
  needs-setup / dropped). Full posture →
  [`lookml-semantics.md`](lookml-semantics.md) §6.
- **Derived tables / PDTs are a cost and possibly a snapshot.** A `derived_table`
  in Looker is a subquery/CTE in Hex and stays as slow as it was; a **persisted**
  PDT reflects its last rebuild, so a live Hex query can differ (snapshot drift).
  Default to rebuilding the SQL inline for freshness — see
  [`connection-mapping.md`](connection-mapping.md) §6.
- **Maps & custom viz: no chart generator.** `looker_map`/geo → a custom React
  cell (using what the starter app already has), not a cartesian scatter of
  lat/lon. A custom/marketplace `vis.type` outside the known set → approximate with
  the nearest `create_code_project_chart` type + warn; flag if no faithful
  equivalent.
- **Don't prune a field that only drives styling.** A dimension used *solely* as a
  **color / pivot / size split** can look like an unused dependency and get
  dropped, silently killing the visual. A field referenced *anywhere* in a tile —
  including as a pivot (`query.pivots`) or a color series — is in use. Keep it in
  the SQL and carry it onto the chart (see [`build-code-project.md`](build-code-project.md) §5).
- **`merged_results` tiles.** A tile with a `merge_result_id` combines multiple
  queries client-side. Follow the merge to its source queries and rebuild as a
  `JOIN` (or a companion query) on the merge keys; >2 sources or a non-equi merge →
  manual + warn.

---

## Looker API quirks (confirmed against API 4.0 docs)

- **Auth is `token`, not `Bearer`.** `POST /api/4.0/login` with
  `client_id`/`client_secret` returns `access_token`; every call carries
  `Authorization: token <access_token>`. Tokens are short-lived — `looker_fetch.py`
  caches one per process and re-logins once on a 401.
  (https://docs.cloud.google.com/looker/docs/api-auth)
- **The API port.** Modern Google-hosted Looker serves the API on **443**
  (`https://<instance>.cloud.looker.com/api/4.0`, no port). Older self-hosted used
  `:19999`. If your `base_url` still carries `:19999` and it's unreachable, drop it.
- **A `Query`'s explore is called `view`.** On a query object, `view` holds the
  **explore** name (not a LookML view); the fields are `<view>.<field>` ids.
  `looker_fetch.py` maps the contract's `explore` back to `view` for `sql`/`query`.
- **`GET /queries/run/sql` returns raw SQL text**, not JSON — `looker_fetch.py sql`
  prints it verbatim (don't `json.loads` it). `GET /queries/run/json` returns rows.
- **UDD dashboards are API-only.** They exist in no `.lkml` file. If the customer
  can't give API access, you can migrate LookML dashboards from files but **not**
  their UDDs — say so.
- **Pulling raw LookML over the API needs `develop`.** `GET /projects/{id}/files`
  only serves LookML in the dev workspace to a user with develop permission. If the
  credential lacks it, clone the Git repo and point the skill at the files
  (offline path) — you still need the API for UDD dashboards + generated SQL.
- **System Activity for usage** (Step 0) needs a role with `see_system_activity`;
  without it, usage falls back to a tile-count proxy.

---

## Code-project quirks (Hex MCP)

- **No `source`, no warehouse.** A `dataflow/*.sql` cell without
  `{{ config(source="<sourceAlias>") }}` on its first line runs in an empty local
  DuckDB and fails on warehouse tables. The alias is what
  `link_code_project_data_connection` returned.
- **`| table` is local-DuckDB only.** A warehouse cell can't read another artifact;
  `{{ upstream | table }}` there fails to parse, and reloading unchanged won't clear
  it. Pull warehouse rows in a `source` cell, then combine downstream in a local
  DuckDB or Python cell (DuckDB dialect: `case when`, `date_diff('day', a, b)`).
- **Never quote a bound value.** `{{ region }}` binds a prepared value; `'{{ region }}'`
  matches nothing, so the cell evaluates cleanly with **zero rows**. Use `| array`
  for lists (guard empty lists with `{% if %}`), `| column` / `| alias` for
  identifiers. There's no `sqlsafe` filter.
- **Snowflake upper-cases unquoted aliases.** Downstream cells and charts then see
  `MONTH`, not `month`. Quote aliases the app reads, or read the artifact's actual
  column names from `evaluate_code_project_artifacts`.
- **Every write reloads the DAG.** Read `reloadError` and `lintAdvisories` in each
  write result and fix them before the next write. Don't stack writes on a broken
  reload.
- **Writable paths only.** `hexdag.yaml`, `dataflow/`, `presentation/`, `working/`.
  Never edit generated stubs or `_hexdag/`. Read a file before editing it, and use
  `edit_code_project_file` (SEARCH/REPLACE) for small changes to existing files.
- **`run_code_project_sql` is a probe, not a cell.** One read-only `SELECT`, no
  project parameters, no `config` header, explicit `source`. It saves nothing.
- **Evaluation previews are bounded** (about 1 MiB combined, plus `limit`). Compare
  aggregates or evaluate one artifact per call on wide results; check `totalRows`.
- **Table artifacts in React aren't arrays.** `useArtifact` returns a decoded table
  object for SQL/Python table artifacts; use `artifactToRows(value)` or
  `value.toArray()` after handling `pending` and `error`. Never turn an error into an
  empty chart.
- **`App.tsx` mounts only named React cells**, and any control that sets a parameter
  must be a named React cell that declares the parameter in `writableParameters`.
  Prefer `create_code_project_input` over a hand-written control.
- **`scaffold_code_project_app` runs once.** It refuses when `App.tsx` already
  exists; after that, mount new cells by editing `App.tsx`.
- **Screenshots show the initial render only.** No parameter overrides, no clicks.
  Use evaluation with `parameters` for other filter states and have the customer
  test the controls.
- **No shell, no package install over MCP.** Custom viz must use what the starter
  app already has. If a faithful rendering needs a library that isn't installed,
  approximate with a supported chart and flag it.
- **Linking a semantic project can fail quietly.** A bad `semantic_projects` entry
  shows up as a reload *warning*, not an error. Read it; fall back to SQL for the
  affected clusters ([`semantic-projects.md`](semantic-projects.md)).
- **Rate limits.** Most write tools allow 30–60 calls a minute. Batch your edits per
  file, and build dashboards one at a time.
- **Publishing is separate.** `check_code_project_app` and screenshots work on the
  unpublished preview; `publish_code_project_app` only when the customer asks.

---

## Mirror the source dashboard's layout

Reproduce the Looker dashboard's arrangement rather than inventing one. The contract
carries each tile's geometry from the **active** `dashboard_layout` — `row`,
`column`, `width`, `height` on Looker's **newspaper grid** (24 columns; UDD layouts
are `newspaper` mode):

- **Rows:** group tiles by shared `row`; order left→right by `column`. Pass cells to
  `scaffold_code_project_app` in that order (filters first).
- **Widths:** if the scaffolded layout doesn't place tiles side by side the way
  Looker did, edit `App.tsx` to group each Looker row and size columns in proportion
  to `width` (24 = full width, 12 = half).
- **Bands:** keep KPI tiles and filters where Looker placed them (usually a top band);
  make the hero chart largest.
- **Height:** mirror the horizontal structure; let charts size to their container
  rather than matching Looker's pixel heights.
- ⚠️ Looker also has `tile`/`grid`/`static` layout modes and mobile variants — use the
  **active** desktop layout (the fetch script already picks it) and, for
  non-newspaper modes, warn + stack rather than guessing pixel coordinates.
