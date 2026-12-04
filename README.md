# Looker → Hex Migration Skill (Experimental)

> [!WARNING]
> **This is an experimental version of the Looker migration skill.** It targets Hex 4.0 code projects and is still being tested, so expect rough edges and breaking changes. It is not the official release. The more official version lives in [`hex-inc/hex-skills`](https://github.com/hex-inc/hex-skills). This one installs as a separate skill named **`looker-migration-experimental`** (the official one is `looker-migration`), so both can be installed side by side without clashing.
>
> **Hex 4.0 is in public beta.** Code projects, and the MCP tools that build them, may change. Where this repo differs from Hex's current behavior, follow the live guide the MCP returns (`get_code_project_guide`) and [Hex's 4.0 docs](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0).

> [!IMPORTANT]
> **Designed for one dashboard at a time, not bulk migration.** Each run migrates a single Looker dashboard (or Look) into a single Hex code project, verifies it end to end, and stops. To migrate more dashboards, start a new run for each one. Don't use this version to batch-migrate a whole Looker instance.

> [!IMPORTANT]
> **For agents: this skill uses only the Hex 4.0 code-project MCP tools.** Build with `create_code_project`, `get_code_project_guide`, `write_code_project_file`, `edit_code_project_file`, `link_code_project_data_connection`, `evaluate_code_project_artifacts`, `get_code_project_screenshot`, and the other `*_code_project_*` tools. Do **not** use the classic Hex 3.0 notebook tools on the same MCP server (`create_project`, `create_cell`, `update_cell`, `run_cell`, `run_notebook`, …) or the `hex project` / `hex cell` CLI commands, because they build notebook projects, not code projects. If the code-project tools aren't available, stop and tell the user. Don't fall back to the notebook tools. The official `hex-inc/hex-skills` version of this skill works differently: it builds a classic notebook project and hands the build to Hex's in-product notebook agent. Don't mix its instructions with these.

A durable, portable **agent skill** that migrates Looker dashboards and Looks into a **Hex code project** (Hex 4.0). This coding agent discovers content over the Looker REST API 4.0, resolves the LookML model's connection to a Hex data connection, translates the LookML, and **builds the project itself through the Hex MCP code-project tools**: data-layer cells in `dataflow/` and a React app assembled from hexkit cells. It verifies with a SQL-fidelity gate (numeric parity against Looker) and a screenshot-based visual-QA loop. It's a standard [Agent Skill](https://vercel.com/docs/agent-resources/skills), so it works with any terminal coding agent (Codex, Cursor, Claude Code, …).

**The deliverable is a code project.** Every number lives in an evaluable `dataflow/` cell: a **semantic query** against the customer's **existing, published** Hex semantic project where one covers the tile, or a **warehouse SQL cell** where none does. The React app only reads those artifacts. Through the MCP the agent can see the schema and workspace context (`search_context` / `inspect_context`), read real values (`evaluate_code_project_artifacts`), and screenshot the result, so it builds directly instead of delegating.

**The skill never creates semantic models.** The Hex MCP can find, inspect, and query existing semantic projects and create cells, but it can't author semantic models, and the skill doesn't try. Tiles with no covering semantic project fall back to SQL cells.

**The full playbook lives in [`SKILL.md`](SKILL.md).** That's the canonical doc the agent reads.

> **Accuracy-first.** Every rebuilt query is checked for numeric parity against Looker's own values before the dashboard ships, and the visual-QA loop drives the rebuilt app to match the original — so what your team sees in Hex ties back to what they saw in Looker.

## Two layers, two conversions
Looker has two independent layers; the skill converts them separately:

| Layer | Source (production = API-first) | Becomes in Hex |
|---|---|---|
| **Semantic model** | LookML views + model + explores (Looker API, or `.lkml` files offline) | not migrated as a model: matched to an **existing** Hex semantic project (semantic query cells) or translated into shared SQL cells; optionally summarized in a Hex **guide** |
| **Dashboards / Looks** | `GET /dashboards/{id}` / `GET /looks/{id}` — **user-defined (UDD) AND LookML**, same JSON | a Hex code project: gated `dataflow/` cells + a React app on top |

**UDD is the primary path** — most real dashboards are user-defined (in no `.lkml` file) and reachable only via the API.

## Looker hands you the SQL and the numbers
Looker will hand you both the **generated SQL** (`looker_fetch.py sql` → `POST /queries/run/sql`) and the **actual result values** (`looker_fetch.py query` → `POST /queries/run/json`) over the API. So you translate the LookML with Looker's own SQL as a structural reference, and the SQL-fidelity gate gets a real **numeric parity oracle** — a direct value check against Looker's own answers. Because `evaluate_code_project_artifacts` reads Hex's values too, the gate is a value-vs-value diff on both sides.

## Out of scope: creating semantic projects from LookML

**This skill does not create Hex semantic projects or semantic models from LookML.** That's deliberate. The Hex MCP tools the skill uses can find, inspect, and query semantic projects that already exist, but they can't create or publish new ones. The skill doesn't try to work around this. Instead, it reads the LookML to understand what each tile computes. Then it either reuses an **existing, published** Hex semantic project that covers the tile, or falls back to a **warehouse SQL cell** where none does. Any coverage gaps go into the handoff notes.

So if the customer has no Hex semantic layer yet, running the skill as-is produces a code project where every tile is SQL. The numbers are still checked against Looker, but the business logic lives in SQL cells rather than in a governed model.

### Want the migrated app on a semantic model? Build the model first

If you want the dashboards to run against a governed semantic model, create the semantic project **before** you run this skill. The skill only reuses semantic projects that are already published when it runs. Follow these steps in order:

1. **Get the LookML.** Clone the Looker project's Git repo, or pull it with `scripts/looker_fetch.py` (see [First-time setup](#first-time-setup)). You need the views, explores, and model files.

2. **Create the semantic model.** There are two options.

   **Option A: have a coding agent convert the LookML into a spec file.** Point a coding agent (Claude Code, Codex, Cursor, …) at the `.lkml` files and ask it to translate them into one of these formats:
   - **Hex's YAML modeling spec** ([docs](https://learn.hex.tech/docs/connect-to-data/semantic-models/semantic-authoring/modeling-specification)). Write one `type: model` document per LookML view, with `dimensions`, `measures`, and `relations`. LookML explore joins become `relations`. Every model needs at least one `unique: true` dimension, usually the primary key.
   - **Apache Ossie** ([docs](https://learn.hex.tech/docs/connect-to-data/semantic-models/semantic-model-sync/ossie)), an open, vendor-neutral YAML spec that the Hex CLI converts into Hex models. Ossie support in Hex is currently **Alpha**. It needs a Team or Enterprise plan, the Hex CLI, and a workspace token. Every field and metric needs a `datatype`.

   [`reference/lookml-semantics.md`](reference/lookml-semantics.md) explains how LookML constructs map to SQL, which is useful context for the agent. Review the output by hand, especially measures with filters, derived tables, and Liquid.

   **Option B: build the semantic project in the Hex UI.** Create a semantic project on the same data connection as the Looker model, and author the models in Hex's semantic authoring editor, using the LookML as your reference.

3. **Sync and publish the semantic project in Hex.** For Option A, create a semantic project of type Hex in the UI. Then sync your files into it with the Hex CLI (Context Sync: `hex_context.config.yaml`, then `hex context preview`, then publish). For Ossie, add `convert: from: ossie` to that config. You can also convert locally first with `hex context semantic-project convert --from ossie --to hex`. Either way, **publish** it, because the skill only finds published projects.

4. **Check the model against Looker.** Run a few semantic queries in Hex and compare the key measures with the same Looker explore before you build anything on top. A wrong measure here would spread to every tile that uses it.

5. **Run this skill.** It finds the published semantic project with `search_context` and checks whether it covers each tile. For tiles it covers, the skill writes semantic query cells (`dataflow/*.query.yml`) against the model, and the 4.0 app reads from those cells. Tiles the model doesn't cover still fall back to SQL cells. Every tile, semantic or SQL, goes through the same check against Looker's numbers. If more than one semantic project could fit, tell the agent which one to use.

6. **Fill any gaps and re-run.** If the handoff notes list measures the model is missing, add them to the semantic project, publish again, and re-run the skill for those tiles to replace the SQL cells with semantic query cells.

## Install

This installs the **experimental** skill, `looker-migration-experimental`. For the official version, see [`hex-inc/hex-skills`](https://github.com/hex-inc/hex-skills) (`looker-migration`). If this repo is private, you need read access to it, and your git or `gh` login must be able to clone it.

### Claude Code

Clone the repo into your skills folder. Name the folder `looker-migration-experimental` so it matches the skill name:

```
git clone https://github.com/mike-morrow-hex/looker-migration-experimental ~/.claude/skills/looker-migration-experimental
```

### Any agent CLI (cross-tool, Agent Skills standard)

```
npx skills add mike-morrow-hex/looker-migration-experimental
```

### OpenAI Codex

Clone the repo and ask Codex to follow `SKILL.md` at the repo root.

Then invoke it through your agent (in Claude Code, `/looker-migration-experimental`), or just ask to "migrate my Looker dashboards to Hex". The `description` frontmatter triggers it. If you also have the official `looker-migration` skill installed, name this one explicitly so the agent picks the right one.

## First-time setup
1. `cp credentials/looker.env.example credentials/looker.env` and fill in your Looker **base URL** + **API3 client_id/secret** (or use `~/.looker/looker.ini`). Gitignored — never commit it.
2. Connect your agent to the **Hex MCP server** and confirm the code-project tools are available (`create_code_project`, `write_code_project_file`, `evaluate_code_project_artifacts`, `get_code_project_screenshot`, `search_context`). They require a workspace with Hex 4.0 code projects enabled (currently a public beta). If you only see the classic notebook tools (`create_project`, `create_cell`, …), 4.0 isn't enabled. This skill won't work with those tools.
3. Know which **Hex data connection** the migrated cells should query, and whether the customer has a published **semantic project** on it they want reused.
4. *(Optional)* Install the [Hex CLI](https://hex.tech/product/cli) only to publish a guide (`hex guide`) or to look up connections read-only.
5. Smoke-test: `python3 scripts/looker_fetch.py whoami`. Looker source PNGs render over the API; Hex screenshots come from the MCP, so no browser setup is needed.

## What's in here
| Path | What |
|------|------|
| `SKILL.md` | The playbook — lean workflow spine (the agent reads this to run a migration) |
| `reference/` | On-demand detail: `connection-mapping.md`, `lookml-semantics.md` (understand the source: LookML → SQL + consolidation), `nested-data.md` + `liquid.md` (only when the dashboard uses them), `semantic-projects.md` (reuse an existing semantic project; SQL fallback), `build-code-project.md` (**the build** via Hex MCP), `sql-review.md` (SQL-fidelity gate + numeric parity), `visual-qa-loop.md` (render gate via MCP screenshots), `datasource-guide.md` (optional guide), `gotchas.md` |
| `scripts/looker_fetch.py` | Looker REST API 4.0 client — `whoami` / `list-*` / `connection` / `explore` / `dashboard` / `look` / `sql` / `query` / `shots` (dashboard → PNG) / `raw` |
| `credentials/` | `looker.env.example` (copy → `looker.env`, gitignored) |
| `looker_exports/`, `working/` | Local downloads + scratch (gitignored); not the code project's own `working/plan.md` |
| `looker-zoo/` | Offline regression fixtures. Their dry-run notes predate the code-project rewrite and still mention the old notebook build. |

## How to use it (short version)
One run = one dashboard.

0. **Pick one dashboard.** Name it, or ask the agent to help you choose (it can pull usage from Looker's System Activity).
1. **Migrate it end to end:** understand → find an existing semantic project → code project data layer → SQL-fidelity gate (numbers vs the API) → React app → visual-QA loop → final human confirm.
2. **Stop.** For the next dashboard, start a new run. The agent reuses connection and semantic-project choices from earlier runs, which it records in a local `migrations.json` log.

See [`SKILL.md`](SKILL.md) for each step in full.

## Credits

Based on the `looker-migration` skill in [`hex-inc/hex-skills`](https://github.com/hex-inc/hex-skills) by Rachel Herrera ([@rherrera89](https://github.com/rherrera89)), MIT license.
