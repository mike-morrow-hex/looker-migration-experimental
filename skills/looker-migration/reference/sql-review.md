# SQL-fidelity review gate

A mandatory review pass (SKILL.md step 6) — **the accuracy guarantee.** It runs on
every `dataflow/` cluster cell before any React cell reads it: read the cell's source
(`read_code_project_file`), read its values (`evaluate_code_project_artifacts`), and
diff against your independent re-derivation from the LookML + contract. It applies
equally to SQL-backed cells (`*.sql`) and semantic-backed cells (`*.query.yml`). It
catches the **dangerous error class**: a cell that is *syntactically fine* — it
reloads and evaluates without an error — but is **semantically wrong**. Missed an explore-level filter, wrong week anchor,
`count` where the measure was `count_distinct`, wrong grain, a `one_to_many` join
that fanned out the rows, resolved a field by label and picked the wrong view.
A clean evaluation can't see any of these, and **the agent that wrote the SQL is
the worst judge of it** — it made the mistake precisely because it
didn't notice.

The fix is four things together — **structured + independent + targeted + measured**:

1. **Structured** — a translation ledger makes the LookML→SQL mapping explicit.
2. **Independent** — a *fresh-context* pass re-derives the intended SQL straight
   from the LookML + contract and **diffs** it against what was written.
3. **Targeted** — a checklist of the known mistake classes, and **differential
   probes** that *prove* a filter/join behaves.
4. **Measured** — you can read **both** sides' actual numbers: Looker's via
   `looker_fetch.py query`, Hex's via `evaluate_code_project_artifacts`. Diff them
   per cluster — a direct *value* check, the strongest signal you have.

Run this per cluster (per shared `dataflow/` cell), not per tile — the cluster is the
unit that carries the filters, joins, and grain.

---

## 1. Write the translation ledger (structured)

Before building any charts, record — per tile, grouped by the SQL cluster it maps
to — an explicit **source → target** mapping. This is the artifact the review
diffs against; making the mapping explicit is itself the first place mistakes
surface.

For each tile capture:

| Ledger field | From LookML + the contract (source) | In the SQL (target) |
|---|---|---|
| **Fields** | each `view.field` id → its view's `dimension`/`measure` `sql:` | the `SELECT` expression |
| **Measures** | measure `type:` (sum / average / **count_distinct** / median…) | the aggregate emitted |
| **Filters — every scope** | explore `sql_always_where`/`always_filter`/`access_filter`; dashboard filter defaults; tile `query.filters` | which land in the shared `WHERE` vs. the per-tile cell |
| **Grain** | the explore + join graph the tile renders at | the query's grain (+ keys) |
| **Date granularity** | `dimension_group` timeframe suffix (`_month`/`_week`/…) + `week_start_day` | `DATE_TRUNC` unit + real `DATE` type |
| **Table calcs / windows** | `dynamic_fields` Looker expression | the translated SQL (`OVER(...)`) |
| **Joins / model** | explore `join`s: keys + `relationship:` | the `FROM … JOIN …` |
| **RLS** | `access_filter` / user-attribute Liquid | ported / flagged (§checklist) |
| **Nested access** | each `UNNEST`/`FLATTEN` join, struct/JSON path dimension ([`nested-data.md`](nested-data.md)) | the flatten form + which grain each measure aggregates at + the casts |
| **Liquid** | every `{% %}`/`{{ }}` in the fields' `sql:`, `sql_table_name`, derived tables | the Jinja it became, or the **branch resolved for this tile** ([`liquid.md`](liquid.md)) |

Keep it in the project's `working/plan.md` alongside the `cell → [tiles]` mapping.
For a semantic-backed cluster, the target column is the semantic definition you
inspected (`inspect_context`) plus the `*.query.yml` transforms.
Reuse the status legend (✅/🔸/🐍/⚠️) from
[`lookml-semantics.md`](lookml-semantics.md) — the reviewer checks the ✅/🔸 rows
hard and treats 🐍/⚠️ as deliberately deferred.

## 2. Independent re-derivation & diff (independent)

> **The point is independence.** Re-derive from the source, don't re-read the
> answer. An agent grading its own SQL reproduces its own blind spot.

**On Claude Code (and hosts with subagents): spawn a subagent.** Give it *only*
the LookML (the explore JSON + view files) and the cluster's ledger row — **not**
the SQL you wrote — and ask it to **independently derive the SQL each tile in the
cluster should produce**, then diff its derivation against the actual SQL and
report every divergence. You may also hand it **Looker's generated SQL**
(`looker_fetch.py sql`) as an independent reference — but note it's full of
resolved scratch-table names and expanded joins, so diff *structure/semantics*,
not text.

**On hosts without subagents: fresh-context self-review.** Re-open the LookML and
**re-compute** each tile's intended query from scratch — deliberately *without*
looking at the SQL you wrote — then compare. Not "does this look right"; **"here's
what it should be — does it match?"**

Either way the output is a **divergence list**: for each mismatch, the tile, what
the LookML implies, what the SQL does, and which checklist class (§3) it falls
under. No divergences → continue to §3–§4. Any divergence → fix the cell
(`edit_code_project_file`), confirm the reload is clean, and re-evaluate before
proceeding.

## 3. Targeted checklist — the known mistake classes

Run every cluster against this. Each line is a real class of oracle-invisible error.

- ☐ **Filter-scope sweep.** Every explore `sql_always_where` / `always_filter`
  and every dashboard filter with a default that tiles `listen` to is in the
  shared `WHERE`; tile `query.filters` stay per-cell. A missed explore-scope
  filter silently changes every total. → [`gotchas.md`](gotchas.md).
- ☐ **`count` vs `count_distinct`.** Measure `type:` matched exactly. A silent
  count-vs-distinct swap is the classic wrong-number. And **`type: count` on a
  joined view** → `COUNT(DISTINCT pk)`, not `COUNT(*)`.
- ☐ **Join grain / fan-out.** `relationship:` preserved; a `one_to_many` /
  `many_to_many` join that fans out inflates every downstream `SUM`/`COUNT`.
  Prove it with a probe (§4).
- ☐ **Per-tile join graph and aggregation.** Each tile's joins include those forced by
  filters and by `${}` refs inside its fields (all `CASE` branches). Every `many_to_one`
  with an `OR`/regex/non-equi ON, and every declared `primary_key` a measure relies on,
  is probed (`COUNT(*) = COUNT(DISTINCT key)`). Each tile's measures are ported as plain
  or symmetric (deduplicated) aggregation to match what Looker does *for that tile's
  query*. → §5 of [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **Query timezone.** Timestamp dimensions and date filters match Looker's
  `convert_tz` / query-timezone conversion. → §3 of [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **Sort + limit.** Each tile's `sorts`/`limit` carried; a `limit` without `sorts`
  uses Looker's default order. → §9.
- ☐ **Ratio / non-additive measures.** `type: number` measures dividing two sums,
  margin %, conversion rate computed as `SUM(a)/SUM(b)` at the target grain — **not**
  a chart or React cell averaging a pre-divided column. → [`lookml-semantics.md`](lookml-semantics.md) §2, §9.
- ☐ **Week anchoring.** Looker's `week` timeframe honors `week_start_day`
  (default Monday); the warehouse's `DATE_TRUNC('week')` may differ. → §3 of
  [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **Relative-date boundary.** Looker relative-date filters (`N days`, `4 years`,
  `before 0 months ago`) have non-obvious edges — "N years" includes the current
  partial year; `before 0 <unit> ago` excludes the current partial period. Verify the
  boundary, don't eyeball it. → §7.4 of [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **Named-part sort key.** A `_month_name` / `_day_of_week` axis sorts by the
  *label* unless you carry the ordinal (`_month_num`) and `ORDER BY` that. → §3 of
  [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **Outer-join population.** A `full_outer`/`right_outer` join adds unmatched rows
  to the base even at `one_to_one` — confirm the base row set is what the tile
  intended. → §5 of [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **Field by definition, not label.** Each `view.field` resolved via its LookML
  `sql:`, not the humanized name; same-caption-on-two-joined-views picks the
  *right* view via the qualified id. → [`gotchas.md`](gotchas.md).
- ☐ **Real data types (dates especially).** Type confirmed against the
  **warehouse**, not LookML metadata; `dimension_group` fields stay real DATEs
  (don't bind a numeric `..._month` proxy to a date axis). → [`gotchas.md`](gotchas.md).
- ☐ **Table calcs computed in `dataflow/`.** Every `dynamic_fields` calc became an
  `OVER()` in the cluster SQL or a local DuckDB companion, with the right
  addressing — never in React. → §7.5 of
  [`lookml-semantics.md`](lookml-semantics.md).
- ☐ **`${...}` refs fully resolved.** No `${TABLE}` / `${view.field}` left
  literal; transitive refs expanded.
- ☐ **Nested / repeated grain.** Parent measures aggregate at the parent grain
  (`COUNT(*)` = `COUNT(DISTINCT parent_pk)`), empty-array parents are kept or dropped as
  Looker does, extracted values are cast, and a parent with no `primary_key` is flagged.
  → [`nested-data.md`](nested-data.md).
- ☐ **Liquid branches resolved and exercised.** Inner quotes dropped from string-param
  comparisons, `_in_query`-style branches resolved per tile, `unquoted` → hardcoded
  branches, templated filters kept inside their CTE, empty-string truthiness matched,
  default + one non-default value parity-checked. → [`liquid.md`](liquid.md).
- ☐ **RLS handled explicitly.** `access_filter` / user-attribute Liquid is either
  ported (with a mechanism the customer tested) or **flagged** in the notes — never
  silently dropped.
- ☐ **Semantic definition matches the LookML** (semantic-backed clusters). The
  model's measure aggregation, joins, and filters were inspected, not assumed from
  the name. → [`semantic-projects.md`](semantic-projects.md) §2. → [`lookml-semantics.md`](lookml-semantics.md) §6.
- ☐ **Deferred items are intentional.** Every 🐍/⚠️ ledger row is a *deliberate*
  gap noted for the customer, not an accidental drop.

## 4. Prove it: numeric parity + differential probes

### 4a. Numeric parity against Looker (the strong signal)

Both sides are directly readable, so this is a real value diff — not a proxy. For
each cluster, pull Looker's **actual values** and Hex's **actual output**:

```bash
python3 scripts/looker_fetch.py query <cluster-representative-query>.json   # Looker's numbers
```
```json
// Hex's numbers (MCP)
{ "projectRefId": "<projectRefId>", "artifactNames": ["funnel_base", "funnel_kpis"] }
```

`evaluate_code_project_artifacts` returns each artifact's `error`, `columns`, `rows`,
and `totalRows`, so you read Hex's real aggregates and compare them to Looker's at
the same grain (e.g. metric-by-dimension). Cast before a numeric compare if values
come back as strings. Because both sides give you real rows you check **magnitude**,
not just "it ran": totals tie, per-dimension breakdowns tie, the ranked order
matches. A mismatch localizes the bug to a checklist class above (wrong filter →
wrong total; fan-out → inflated total; wrong week anchor → shifted buckets).

- **Match the filter state.** Omitted parameters use the `hexdag.yaml` defaults. To
  compare a non-default filter state, pass `parameters` (request-only; it doesn't
  change saved defaults) and run Looker's query with the same filter values.
- ⚠️ **The preview is bounded** (about 1 MiB combined across the artifacts in one
  call, plus `limit`). Check `totalRows` against the rows you got. A wide
  per-dimension breakdown can come back partial, so a naive row-by-row diff falsely
  "mismatches." Compare an aggregate (a one-row KPI companion is ideal), evaluate one
  artifact per call, or fold the check into a §4b probe.
- Pass `rerun: true` only when the warehouse data changed since the last evaluation.

> **This dual oracle is the biggest fidelity win in the migration.** You have
> Looker's own rendered numbers *and* a direct read of Hex's output — a real
> value-vs-value diff. Lean on it hard.

- ⚠️ **Grain must match on both sides** — compare Looker's aggregated result to
  the *same* aggregation over the Hex dataframe. If the cluster cell emits
  row-level detail, read its companion KPI/grouped cell (or a `run_code_project_sql`
  aggregate) so you diff like-for-like, not raw rows against a Looker rollup.
- ⚠️ **PDT snapshot drift.** If the explore is on a persisted derived table, a
  small gap between a live Hex query and Looker's materialized snapshot is
  expected, not a bug (connection-mapping §6) — reconcile against the base tables
  or accept documented drift.
### 4b. Differential probes (`run_code_project_sql`)

Reading values (§4a) covers *magnitude*. Probes check **behavior** over the
warehouse base, before or alongside the cluster cell. Run them with
`run_code_project_sql {projectRefId, source: "<sourceAlias>", sql}`: one read-only
`SELECT`, no project parameters (inline literal values), and no `config` header.
Because the tool returns rows, each probe returns the counts you compare; no
divide-by-zero trick is needed.

- **A filter actually moved the number** (catches a wrong-scope / no-op filter):
  ```sql
  SELECT
    (SELECT COUNT(*) FROM base)                 AS all_rows,
    (SELECT COUNT(*) FROM base WHERE <filter>)  AS filtered_rows
  ```
  `filtered_rows = all_rows` ⇒ the filter removed **zero** rows — wrong column/scope.
- **A join didn't fan out** (`many_to_one` preserved):
  ```sql
  SELECT
    (SELECT COUNT(*) FROM base)                     AS base_rows,
    (SELECT COUNT(*) FROM base JOIN dim ON <key>)   AS joined_rows,
    (SELECT COUNT(*) - COUNT(DISTINCT key) FROM dim) AS duplicate_keys
  ```
  `joined_rows > base_rows` or `duplicate_keys > 0` ⇒ fan-out — every downstream
  `SUM`/`COUNT` is overstated.
- **Result isn't empty** (catches an over-filtered window or a quoted bound value):
  evaluate the artifact and check `totalRows > 0`. → [`gotchas.md`](gotchas.md).
- **Real type:** `SELECT <col> FROM <table> LIMIT 5` and read the returned column
  type; the warehouse beats LookML metadata.

Probes don't write files, so there's nothing to clean up. If you added scratch
`dataflow/` cells for parity, delete or fold them into real companions before
handoff; the delivered project holds only real cells.

> Numeric parity (§4a) proves *magnitude* against Looker's own answer — the single
> biggest fidelity signal this migration has. Probes (§4b) prove *behavior* (a
> filter fired, a join held, rows exist). Neither proves the rendered chart looks
> right — that remains the **visual-QA** gate (step 7). The review gate shrinks how
> often visual QA finds a defect; it doesn't replace it.

---

## Gate outcome

- **Pass** — ledger complete, independent re-derivation shows no divergence,
  checklist clean, **numbers tie to Looker** (§4a), probes clean. The cluster is
  gated — build its React cells (step 7).
- **Fail** — any divergence, a parity mismatch, or a failed probe. Fix the cell,
  confirm a clean reload, re-evaluate, then re-run this gate for the affected
  cluster. A semantic-backed cluster that can't tie switches to a SQL cell (or keeps
  the governed number if the customer says so) — never edit the semantic model
  ([`semantic-projects.md`](semantic-projects.md) §6). Don't build charts on
  ungated cells.
- **Deferred (🐍/⚠️)** — recorded in the ledger + migration notes as a known gap
  for the customer; not a blocker.
- **Unverified (offline path)** — no generated SQL and no Looker values (only
  `.lkml` files). The gate can't pass: run §1–§3 and every probe, mark every ✅/🔸 row
  "translated, not parity-verified", and list the parity checks still owed. Never
  report an offline migration as verified.

### When Looker's own number is wrong

Sometimes the review shows the source itself is wrong: a fan-out through a join
declared `many_to_one`, a non-unique `primary_key`, a copy-paste bug in a `sql_on`, a
field whose SQL contradicts its description. Don't fix it silently, and don't silently
copy it either:
1. **Reproduce Looker's behavior** in the gated SQL so parity ties. That's the number
   the customer's team has been looking at.
2. **Flag it ⚠️** in the ledger and migration notes: what's wrong, which tiles, roughly
   how big the effect is (a probe count is enough).
3. **Offer the corrected version** (a companion query or a documented alternative) and
   let the customer choose. Record their choice.
4. **Note it in `working/plan.md`** (Gaps), so a later edit doesn't "helpfully"
   deduplicate or fix it.

**In batch mode** this runs per dashboard in Phase 2 (sequential), after the data
layer and before any React cells. Record the gate
result (including the parity outcome, e.g. "3/3 clusters tie to Looker") in the
manifest `gate`/`notes`. The independent-review subagent is safe to spawn per
dashboard; keep the visual-QA loop's final human confirm in the main thread
(Phase 3).
