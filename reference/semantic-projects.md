# Reuse an existing Hex semantic project (never author one)

A Looker dashboard sits on a LookML model. If the customer already has a **published
Hex semantic project** over the same warehouse data, the migrated tiles can query it
through **semantic query cells** (`dataflow/*.query.yml`), so the code project reuses
their governed definitions instead of restating them in SQL.

> ⚠️ **Hard limit: this skill never creates a semantic model.** The Hex MCP can find,
> inspect, and query existing semantic projects, and it can create cells. It cannot
> create semantic models, and this skill doesn't work around that. Don't write
> semantic-model YAML, don't convert LookML into one, don't stage or publish one
> through any tool or CLI, and don't edit an existing model to close a gap. When no
> existing project covers a tile, that tile becomes a **warehouse SQL cell** (§5).

## 1. Discover candidates

Do this after the project exists and the data connection is linked, so the search
can be scoped to it.

1. `search_context` with `projectRefId` set and a `semantic_project` source. With
   `projectRefId`, semantic sources only return projects on that project's linked
   connections. Omit `query` to browse every project on the connection, or pass the
   explore's subject ("orders", "marketing funnel") to rank. Without a code project
   yet, filter the source by `dataConnectionIds: ["<id>"]` instead.
2. For each hit, note `semanticProjectId`, its name, and its data connection.
   Follow `nextCursor` when the group has one; a bounded result window doesn't prove
   nothing else exists.
3. Find the models and views inside a candidate: `search_context` with a
   `semantic_resource` source filtered by `semanticProjectIds: ["<id>"]` (query by
   the LookML view/explore names), and `semantic_column` for specific fields.
4. Read each relevant model/view with `inspect_context` (pass the ref the search
   returned). Search hits are excerpts; don't build on them without inspecting.

## 2. Check coverage per cluster

A cluster (the shared derivation behind a group of tiles, see
[`lookml-semantics.md`](lookml-semantics.md) §9) is **semantic-backed** only when all
of these hold. Otherwise it's **SQL-backed**.

| Check | Pass when |
|---|---|
| Tables | The model's base table and joined tables are the ones the explore uses (same database/schema/table, after resolving `sql_table_name` and derived tables). |
| Joins | The model's joins match the explore's join graph, keys, and cardinality. A missing join is a miss, not a workaround. |
| Measures | Every measure the tiles use exists with the **same aggregation and filters** as the LookML measure (`count_distinct` vs `count`, `sum_distinct`, filtered measures, `type: number` ratios). Names don't have to match; definitions do. |
| Dimensions + grains | Every dimension and time grain exists (a `dimension_group` timeframe maps to a `time_unit`). |
| Population | Explore-scope `sql_always_where` / `always_filter` can be expressed as a semantic `where` or a model segment, or are already built into the model. |
| Published | The project has a published version (unpublished drafts can't be linked). |

Mixed dashboards are normal: some clusters semantic-backed, others SQL-backed. Record
the decision and the reason per cluster in `working/plan.md` and the migration log
(`clusters[].backing`).

**Ask the customer** when more than one project plausibly covers the data, or when a
project matches by name but its definitions differ from the LookML. Never pick
silently between two governed definitions.

## 3. Link it in `hexdag.yaml`

There's no MCP tool that links a semantic project; you declare it in `hexdag.yaml`
with `edit_code_project_file`. The `database` value is the `sourceAlias` that
`link_code_project_data_connection` returned (the key under `databases:`), and it
must be the same connection the semantic project is built on.

```yaml
databases:
  warehouse:
    # written by link_code_project_data_connection; don't hand-edit
semantic_projects:
  commerce:                      # alias used by *.query.yml files
    id: 7f0c2a9e-....            # semanticProjectId from search_context
    database: warehouse          # the sourceAlias of the same data connection
```

Linking needs the user to be able to query that connection, the semantic project to
be in the same workspace with a published version, and at most 64 semantic projects
per branch. A failed link shows up as a **reload warning** in the write result; read
it and fix it, or fall back to SQL for that cluster. Republishing the semantic
project later doesn't update a running project until it reloads.

## 4. Write semantic query cells

`dataflow/<cluster>.query.yml`. The only top-level keys are `semantic_project`,
`base`, `transforms`, and optional `timezone`; saving rejects anything else.

```yaml
semantic_project: commerce
base: orders                         # a model name (or {view: "Sales", reference_by: name})
transforms:
  - aggregate:
      - measure: total_revenue
      - measure: order_count
    group_by:
      - dimension: created_at
        time_unit: month
      - dimension: channel
    where:
      - expr: "created_at >= {{ date_range_start }}"
```

- **Prefer model queries** (`base: <model>`): `measure:`, `dimension:`, and
  `segment:` name fields exactly as the model defines them; `model:` on an item
  reaches a joined model. View queries use display paths (`Sales.Revenue`) and break
  when titles change.
- `expr` values are **Hex Calc, not SQL**. `{{ name }}` binds a parameter or an
  upstream scalar, as in SQL cells.
- Express explore-scope population filters as a `where` (or the model's segment);
  don't drop them because the model "probably" has them. Check.
- A semantic query **can't read a table artifact**. Ratios, table calcs, and KPI
  scalars over its result go in a downstream local DuckDB cell
  (`FROM {{ <cluster> | table }}`) or a Python cell, exactly as for SQL-backed
  clusters ([`build-code-project.md`](build-code-project.md) §4).
- Follow the `dag` topic of `get_code_project_guide` for the current schema; it wins
  over this example.

## 5. The fallback: warehouse SQL cells

When no existing project covers a cluster (no project on the connection, a missing
measure or join, a definition that differs from the LookML, an unpublished project,
or a link that fails), write `dataflow/<cluster>.sql` with
`{{ config(source="<sourceAlias>", result="table") }}`, translated from the LookML
([`lookml-semantics.md`](lookml-semantics.md), [`build-code-project.md`](build-code-project.md) §4).
This is a full, supported path, not a degraded one; the gate treats both the same.

If the customer wants those definitions governed later, list the uncovered measures
and joins under "Candidates for the semantic project owner" in `working/plan.md` and
the handoff. Stop there: adding them is the customer's work, outside this migration.

## 6. Gate semantic-backed clusters too

A semantic-backed cluster goes through the same SQL-fidelity gate
([`sql-review.md`](sql-review.md)): evaluate the artifact, then tie its values to
Looker's own (`looker_fetch.py query`) at the same grain and filter state. A parity
miss means the governed definition and the LookML disagree for this tile. Report the
difference to the customer, and either switch that cluster to a SQL cell that matches
Looker or keep the semantic definition if the customer says it's the correct one.
Don't modify the semantic model.
