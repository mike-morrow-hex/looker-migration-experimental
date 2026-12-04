# Looker → Hex Migration Skill (Experimental)

> [!WARNING]
> **This is an experimental version of the Looker migration skill.** It targets Hex 4.0 code projects and is still being tested, so expect rough edges and breaking changes. It is not the official release. The supported version lives in [`hex-inc/hex-skills`](https://github.com/hex-inc/hex-skills), and the install commands below install that version, not this one.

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

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add hex-inc/hex-skills
/plugin install looker-migration@hex-skills
```

### Any agent CLI (cross-tool, Agent Skills standard)

```
npx skills add hex-inc/hex-skills --skill looker-migration
```

### OpenAI Codex

Clone the repo and ask Codex to follow `SKILL.md` at the repo root.

Then invoke it via your agent (e.g. a `/looker-migration` command), or just ask to "migrate my Looker dashboards to Hex" — the `description` frontmatter triggers it.

## First-time setup
1. `cp credentials/looker.env.example credentials/looker.env` and fill in your Looker **base URL** + **API3 client_id/secret** (or use `~/.looker/looker.ini`). Gitignored — never commit it.
2. Connect your agent to the **Hex MCP server** and confirm the code-project tools are available (`create_code_project`, `write_code_project_file`, `evaluate_code_project_artifacts`, `get_code_project_screenshot`, `search_context`). They require a workspace with Hex 4.0 code projects enabled.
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
0. **Prioritize & organize** the customer's dashboards into one shortlist — migrate what's used (Looker's System Activity gives real usage), drop the dead weight.
1. **Pilot 1–2 dashboards** end-to-end: understand → find an existing semantic project → code project data layer → SQL-fidelity gate (numbers vs the API) → React app → visual-QA loop → final human confirm. Tune.
2. **Batch the rest** with the id-list loop + `migrations.json` manifest.

See [`SKILL.md`](SKILL.md) for each step in full.
