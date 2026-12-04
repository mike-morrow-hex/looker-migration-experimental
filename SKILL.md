---
name: looker-migration-experimental
description: >-
  EXPERIMENTAL (Hex 4.0 public beta). Designed for one dashboard at a time, not
  bulk migration. Migrate Looker dashboards/Looks into a
  Hex code project (Hex 4.0) through the
  Hex MCP code-project tools. Use when someone wants to convert, port, rebuild, or
  migrate Looker content (LookML models/explores, user-defined or LookML
  dashboards, Looks) into Hex. This coding agent discovers content over the Looker
  REST API 4.0, resolves the LookML connection to a Hex data connection, reuses an
  existing published Hex semantic project where one covers the data (semantic
  query cells), falls back to warehouse SQL cells where none does, builds the app
  from hexkit React cells, and verifies with a SQL-fidelity gate (numeric parity
  against Looker's own values) and a screenshot-based visual-QA loop. Never
  authors a new semantic model. Triggers: "migrate Looker to Hex", "port my Looker
  dashboards", "convert a LookML dashboard", "rebuild my Looks in Hex",
  "Looker → Hex", "Looker to a Hex code project".
---

# Looker → Hex code project migration (experimental)

This coding agent migrates a Looker dashboard into a **Hex code project** (Hex 4.0)
and builds it **directly** with the Hex MCP code-project tools. You discover the
Looker content over the REST API, treat LookML + the dashboard JSON as the source of
truth, write the data layer as cells in the project's `dataflow/`, build the app
from named React cells, and verify it with a **SQL-fidelity gate** (numeric parity
against Looker's own values) and a **visual-QA loop** (MCP screenshots vs. Looker's
own render).

> **The deliverable is a code project.** Its data layer is a set of DAG artifacts
> under `dataflow/`: **semantic query cells** (`*.query.yml`) against an existing
> Hex semantic project where one covers the tile, and **warehouse SQL cells**
> (`*.sql`) everywhere else. Its presentation layer is the default React app under
> `presentation/apps/app/`, assembled from charts, KPI cards, tables, and inputs.
> The app only reads artifacts; every number lives in an inspectable, evaluable cell.

> **Hex 4.0 only, and 4.0 is in public beta.** This is an experimental version of
> the skill. Everything here assumes the Hex 4.0 code-project MCP tools. If this doc
> and the live `get_code_project_guide` disagree, follow the guide.

> **One dashboard at a time.** This version is designed for single-dashboard
> migration: one Looker dashboard (or Look) becomes one Hex code project, built and
> verified end to end in a single run. It is **not** a bulk-migration tool. Don't
> loop over a list of dashboards, build several in parallel, or put several
> dashboards in one project. If the user asks for a bulk migration, explain this,
> help them pick the dashboard to start with, and migrate that one. Each further
> dashboard is its own run.

## Hard rules

1. **Build through the Hex 4.0 code-project MCP tools only** (`create_code_project`,
   `get_code_project_guide`, `write_code_project_file`, `edit_code_project_file`,
   `link_code_project_data_connection`, `evaluate_code_project_artifacts`,
   `get_code_project_screenshot`, and the other `*_code_project_*` tools). The same
   Hex MCP server also has classic Hex 3.0 notebook tools (`create_project`,
   `create_cell`, `update_cell`, `run_cell`, `run_notebook`, `get_cell_output`).
   **Don't use them:** they build notebook projects, not code projects. The
   `hex project`, `hex cell`, and `hex thread` CLI commands are notebook-only too.
   If the code-project tools aren't available in the session, stop and tell the
   user (the workspace needs Hex 4.0). Don't fall back to a notebook build.
2. **Never create a semantic model.** Do not author, convert, stage, or publish
   semantic-model YAML, and do not create a semantic project. The Hex MCP can find,
   inspect, and query **existing published** semantic projects, and it can create
   cells. That's the whole semantic toolkit for this skill. When no existing
   semantic project covers a tile, write a warehouse SQL cell instead
   ([`reference/semantic-projects.md`](reference/semantic-projects.md)).
3. **Build it yourself; don't delegate.** Don't hand the build to Hex's in-product
   agent (`create_thread`) unless the customer explicitly asks for that. You can see
   the schema (`search_context` / `inspect_context`), run SQL (`run_code_project_sql`),
   evaluate artifacts, and screenshot the result, so there's no blind spot to
   delegate around.
4. **Publish only when the customer asks.** Building, previewing, and screenshotting
   do not authorize publication.
5. **Accuracy first, look and feel second.** Say this to the customer up front.
6. **One dashboard per run.** Migrate exactly one dashboard or Look, finish it
   (gate, visual QA, customer confirm), and stop. Don't start the next one
   unprompted.

## Looker hands you the SQL and the numbers

- **Generated SQL.** `looker_fetch.py sql <query-spec>` (`POST /queries/run/sql`)
  returns Looker's own warehouse SQL for a tile's query: your structural reference.
- **Reference values.** `looker_fetch.py query <query-spec>` (`POST /queries/run/json`)
  returns the tile's actual rows: the parity oracle. Diff them against Hex's values
  from `evaluate_code_project_artifacts`.

Port the *logic* from the LookML (grain, joins, filters, measures). Don't paste
Looker's generated SQL; it's full of `LOOKER_SCRATCH` names and expanded joins.

## Two layers, two treatments

| Looker layer | Source | Becomes in the code project |
|---|---|---|
| **Semantic model** (LookML views, explores, model) | Looker API, or `.lkml` files offline | **Not migrated as a model.** Understood, then either matched to an **existing** Hex semantic project (`*.query.yml` cells) or translated into warehouse SQL cells. Optionally summarized in a Hex **guide** (step 8). |
| **Dashboards** (UDD + LookML, same JSON) | `GET /dashboards/{id}` | one code project: `dataflow/` cells + the default app |
| **Looks** | `GET /looks/{id}` | a one-tile case of the dashboard path |

⚠️ **UDD is the primary path.** Most real dashboards are user-defined and exist only
in Looker's API, not in any `.lkml` file. `.dashboard.lookml` parsing is the
secondary, offline path.

## Reference docs (read on demand)

- [`reference/connection-mapping.md`](reference/connection-mapping.md): LookML `connection:` → warehouse → Hex data connection → `link_code_project_data_connection`.
- [`reference/lookml-semantics.md`](reference/lookml-semantics.md): **understand the source.** LookML construct → warehouse SQL, the per-dialect docs step, and consolidating tiles into shared cells.
- [`reference/nested-data.md`](reference/nested-data.md): only if the dashboard uses nested data (`UNNEST`/`FLATTEN` joins, STRUCT/ARRAY/JSON columns).
- [`reference/liquid.md`](reference/liquid.md): only if the LookML uses advanced Liquid.
- [`reference/semantic-projects.md`](reference/semantic-projects.md): **find and reuse an existing Hex semantic project.** Discovery, coverage check, linking in `hexdag.yaml`, writing `*.query.yml` cells, and the SQL fallback.
- [`reference/build-code-project.md`](reference/build-code-project.md): **the build.** MCP session setup, project creation, the migration plan, data-layer cells, parameters, React cells, app layout, and styling.
- [`reference/sql-review.md`](reference/sql-review.md): **SQL-fidelity gate (the accuracy guarantee).** Ledger, independent re-derivation, mistake-class checklist, numeric parity against Looker, and assertion probes.
- [`reference/visual-qa-loop.md`](reference/visual-qa-loop.md): **render gate.** Looker render-task PNG vs. `get_code_project_screenshot`, per-panel diff, fix, repeat.
- [`reference/datasource-guide.md`](reference/datasource-guide.md): optional Hex **guide** mirroring the LookML model, published with the Hex CLI.
- [`reference/gotchas.md`](reference/gotchas.md): LookML/Looker-API parsing rules and code-project quirks.

## What you need before starting

- **Looker access.** An API3 key (client_id/client_secret) in `credentials/looker.env`
  (from `credentials/looker.env.example`) or `~/.looker/looker.ini`, *or* a checkout
  of the LookML Git repo (offline path). UDD dashboards need the API.
- **The Hex MCP server, with the code-project tools.** Check that `create_agent_run`,
  `create_code_project`, `write_code_project_file`, `evaluate_code_project_artifacts`,
  `search_context`, and `get_code_project_screenshot` are in your tool list. If they
  aren't, stop: the workspace doesn't have Hex 4.0 code-project tools enabled for
  this user, and nothing in this skill can substitute for them.
- **A Hex user who can create code projects** and query the target data connection.
- **(Optional) the Hex CLI**, only for publishing a guide (step 8) and for a
  read-only connection lookup if `list_data_connections` isn't available to you.

## Workflow at a glance

0. **Pick one dashboard.** If the customer hasn't named one, help them choose.
1. **Port it:** resolve connection → fetch contract + generated SQL + source PNG →
   understand + plan → find an existing semantic project → create the code
   project → data-layer cells → **SQL-fidelity gate** → React cells + app →
   **visual-QA loop** → customer confirm → (optional) guide.
2. **Stop and hand off.** Record the result in the migration log. The next
   dashboard is a new run.

---

# Step 0: Pick the dashboard (do this first)

This skill migrates **one** dashboard per run. If the customer already named one,
confirm it and skip to complexity triage. If they have many and want help choosing:

1. **Take a light inventory.** `looker_fetch.py list-dashboards` (UDD + LookML),
   `list-looks`. For usage, run an inline query against `model: system__activity`
   (the `history` explore grouped by `dashboard.id` / `look.id`, run counts over the
   last 90 days; needs `see_system_activity`). This is read-only and only helps them choose.
2. **Recommend a starting dashboard**, one that is well used and representative but
   not the most complex. Most Looker instances are 60–80% dead weight, so steer
   away from dashboards nobody runs.
3. **Get the customer to confirm the one dashboard** for this run. Don't plan or
   queue the rest. Each later dashboard is migrated in its own run.
4. **Complexity triage: set expectations.** Flag up front:
   - **custom/marketplace viz** → approximate with the nearest hexkit chart, or a
     custom React cell; flag if nothing is faithful;
   - **maps** (`looker_map`) → a custom React cell or a Python cell; no native map chart;
   - **merged results** → a join or companion cell;
   - **pivots / table calcs** → resolved in the data layer, not the chart;
   - **user-attribute row-level security** (`access_filter`) → ⚠️ no confirmed
     code-project equivalent; warehouse queries run with the viewer's identity, so
     warehouse-side policies may cover it, but treat it as **needs setup + testing**;
   - **cross-filtering** → not a confirmed code-project feature; rebuild with
     parameters + inputs or flag it;
   - **scheduled delivery** → not part of this migration; flag it;
   - **derived tables / PDTs** → CTEs, same cost as in Looker.

# Start simple

For a customer's first migration, prefer a simple, representative dashboard over the
most complex one. Go all the way to the customer's visual confirm, and fold anything
you learn back into this playbook before the next run.

# Guiding the customer

- **State the priority order** (accuracy, then look and feel) and that the
  deliverable is a Hex **code project**.
- **Name the human gates:** (1) **data connection** when ambiguous; (2) **which
  existing semantic project** to reuse when more than one plausibly covers the data;
  (3) **connection authentication** if `link_code_project_data_connection` returns a
  Hex link; (4) **final visual and interaction confirm** (screenshots show only the
  initial render, so a person checks the controls); (5) **publish**, only on request.
- **Share the editor link** as soon as the project exists, so they can watch.
- **Say plainly that this skill doesn't create semantic models.** If the customer
  wants a governed model for tiles that fell back to SQL, record those as candidates
  in the handoff notes for whoever owns their semantic projects.

---

# Porting a dashboard (the per-dashboard loop)

1. **Resolve the data connection, then load its SQL dialect docs.** The LookML model's
   `connection:` → `looker_fetch.py connection <name>` → dialect + database + schema →
   match to a Hex data connection (`list_data_connections`) on type + database, never
   on host. Ask when ambiguous. ⚠️ **Never assume Snowflake.** Open the warehouse's
   function reference and confirm the syntax this dashboard needs.
   → [`reference/connection-mapping.md`](reference/connection-mapping.md),
   [`reference/lookml-semantics.md`](reference/lookml-semantics.md).

2. **Fetch the contract, Looker's generated SQL, and the source PNG.**
   ```bash
   python3 scripts/looker_fetch.py dashboard <id>                      # -> looker_exports/<id>.contract.json
   python3 scripts/looker_fetch.py sql <tile-query-spec>.json          # Looker's SQL per cluster (structural reference)
   python3 scripts/looker_fetch.py query <tile-query-spec>.json        # Looker's values per cluster (parity oracle)
   python3 scripts/looker_fetch.py shots <id> -o working/shots/looker-<id>.png   # source render for visual QA
   ```

3. **Understand the source and plan.** The contract + LookML are the source of truth;
   the PNG is QA only.
   - **Cluster tiles** that share base view + join graph + explore-scoped filters +
     a compatible grain into one shared derivation, plus companions for table calcs,
     ratios, and KPIs → [`reference/lookml-semantics.md`](reference/lookml-semantics.md) §9.
   - ⚠️ **Sweep all filter scopes.** Explore `sql_always_where` / `always_filter` and
     dashboard filters whose defaults the tiles `listen` to → the shared `WHERE`; a
     tile's own `query.filters` stay with that tile.
   - ⚠️ **Resolve fields through LookML, not labels.** Each `view.field` id →
     its `dimension`/`measure`/`dimension_group` `sql:` + aggregation.
   - **Translate** measures, `dimension_group` grains, derived tables, table calcs,
     and parameters. Cross-check against `looker_fetch.py sql`.
   - **Extract the styling spec** (titles, per-series hex colors from `vis_config`,
     `value_format_name` formats, layout rows) → [`reference/build-code-project.md`](reference/build-code-project.md).
   - Write the plan and the translation ledger; they go into the project's
     `working/plan.md` in step 5.

4. **Look for an existing semantic project that covers the data.** Use
   `search_context` with a `semantic_project` source filtered to the matched data
   connection, then `inspect_context` on candidates and their models/views. Check
   coverage per cluster: the base tables, the joins, and every measure the tiles use,
   with the same aggregation and filters as the LookML. A cluster is **semantic-backed**
   only if the coverage holds and the project has a published version; otherwise it's
   **SQL-backed**. Mixed dashboards are normal. Confirm the chosen project with the
   customer when more than one candidate fits. **Never** create or edit a semantic
   model to close a gap. → [`reference/semantic-projects.md`](reference/semantic-projects.md).

5. **Create the code project and write the data layer.** Call `create_agent_run` once,
   read `get_code_project_guide` (topics `dag` and `apps`), `create_code_project`,
   share the editor link, write `working/plan.md`, link the connection, declare the
   semantic project (if any) in `hexdag.yaml`, declare parameters, then write one cell
   per cluster: `dataflow/<cluster>.query.yml` (semantic-backed) or
   `dataflow/<cluster>.sql` with `{{ config(source="<sourceAlias>") }}` (SQL-backed),
   plus companion cells for ratios, table calcs, and KPIs. Fix every `reloadError`
   before moving on. → [`reference/build-code-project.md`](reference/build-code-project.md).

6. **SQL-fidelity gate (mandatory).** Evaluate each cluster's artifacts with
   `evaluate_code_project_artifacts`, write the translation ledger, independently
   re-derive the intended query from the LookML and diff it, run the mistake-class
   checklist, and **tie the values to Looker's own numbers** (`looker_fetch.py query`)
   at the same grain. Semantic-backed clusters go through the same gate. A parity
   failure there means the existing model doesn't match the LookML for this tile:
   switch that cluster to a SQL cell and record why. Don't change the model.
   → [`reference/sql-review.md`](reference/sql-review.md).

7. **Build the app, then the visual-QA loop.** Create one named React cell per tile
   (`create_code_project_chart`, `create_code_project_kpi_card`,
   `create_code_project_display_table`) and one per dashboard filter
   (`create_code_project_input`), each reading a gated artifact. Assemble them with
   `scaffold_code_project_app` in the source dashboard's row order, then
   `check_code_project_app`. Then loop: `get_code_project_screenshot` vs. the Looker
   PNG, diff panel by panel, fix the source, rebuild, re-screenshot, until clean.
   → [`reference/build-code-project.md`](reference/build-code-project.md),
   [`reference/visual-qa-loop.md`](reference/visual-qa-loop.md).

8. **Hand off.** Give the customer the editor link (or the checked `previewUrl`), the
   source PNG, and the gate results. They confirm the visuals and test the controls.
   Publish with `publish_code_project_app` only if they ask. Optionally ship a Hex
   **guide** for the explore → [`reference/datasource-guide.md`](reference/datasource-guide.md).
   In the handoff, list separately: build passed, calculations verified, preview
   inspected, interactions tested (by whom), published (or not).

---

# One dashboard per run (no bulk mode)

This version has no batch or bulk mode. One run is: one dashboard → one code project →
gate → visual QA → customer confirm → handoff. Then stop.

- **Don't loop over a dashboard list**, and don't build several code projects in
  parallel, even if the customer gives you a list. Migrate the first one they choose,
  and let them start a new run for the next.
- **Reuse earlier work across runs.** At the start of a run, read the migration log
  (below) if it exists. Connection mappings and semantic-project choices already
  confirmed for the same Looker connection or explore can be reused, so you don't
  have to ask the customer again.
- **Write the log entry when the run ends**, whether it passed or failed.

### Migration log (`migrations.json`)

A local running log with one entry per run, kept where the user runs the skill.
Append to it at the end of each run; never use it as a to-do queue.

```json
[
  {
    "dashboard_id": "42",
    "title": "Marketing Funnel",
    "kind": "UDD",
    "code_project_id": null,
    "project_ref_id": null,
    "editor_url": null,
    "data_connection_id": "019a59ac-8c0f-...",
    "source_alias": null,
    "semantic_project_id": null,
    "agent_run": { "agent_chat_thread_id": null, "run_id": null },
    "status": "verified",
    "tiles": 6,
    "clusters": [
      { "name": "funnel_base", "backing": "semantic", "tiles": ["t1", "t2", "t3"] },
      { "name": "spend_by_channel", "backing": "sql", "tiles": ["t4", "t5"] }
    ],
    "gate": "",
    "notes": ""
  }
]
```
`status`: how far this run got: `fetched → planned → created → data-layer → gated → app-built → verified`, or `failed`.
`backing`: `semantic` (a `*.query.yml` against an existing semantic project) or `sql`
(a warehouse SQL cell). If a run fails, record `failed` + the error in `notes` and
stop. Resuming that dashboard later is a new run that picks up from the recorded
`code_project_id`.

---

# Files in this skill

- `SKILL.md`: this playbook.
- `reference/`: on-demand detail (see the list above).
- `scripts/looker_fetch.py`: Looker REST API 4.0 client (`whoami`, `list-*`,
  `connection`, `explore`, `dashboard`, `look`, `sql`, `query`, `shots`, `raw`).
- `credentials/looker.env.example`: Looker base URL + API3 key template.
- `looker-zoo/`: offline regression fixtures for the translation half.
- `looker_exports/`, `working/`: local downloads + scratch (gitignored). Not to be
  confused with the code project's own `working/plan.md`.

## Hex MCP cheat-sheet (code projects)

- **Session:** `create_agent_run` once per migration session (fill its fields from
  the tool's schema: describe the work as building a migrated dashboard app). Pass
  the returned `agentChatThreadId` + `runId` only to tools that declare them.
- **Authoring contract:** `get_code_project_guide` with topic `dag` before writing
  `dataflow/` or `hexdag.yaml`, topic `apps` before writing React cells or layout.
  These are the live rules; follow them where they differ from this skill.
- **Project:** `create_code_project {title}` → `projectRefId`, `editorUrl`. Read with
  `list_code_project_files` / `read_code_project_file`; write with
  `write_code_project_file {projectRefId, path, content}` or
  `edit_code_project_file {projectRefId, path, diff}`. Writes reload the DAG; fix any
  `reloadError` before continuing.
- **Data:** `list_data_connections` → `link_code_project_data_connection
  {projectRefId, dataConnectionId}` → `sourceAlias`. `run_code_project_sql
  {projectRefId, source, sql}` for probes (no project parameters, no `config` header).
  `list_code_project_artifacts` / `evaluate_code_project_artifacts {projectRefId,
  artifactNames, parameters?}` for values.
- **Context:** `search_context` (sources such as `semantic_project`,
  `semantic_resource`, `table`) and `inspect_context` (refs from search).
- **App:** `create_code_project_chart` / `_kpi_card` / `_display_table` / `_input`
  → `scaffold_code_project_app {title, cells}` → `check_code_project_app` →
  `get_code_project_console` + `get_code_project_screenshot {projectRefId, cellName?}`.
- **Publish (only on request):** `publish_code_project_app` → `publishedAppUrl`;
  view it with `get_code_app_screenshot`.
