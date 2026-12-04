# Visual-QA loop (screenshot → diff → fix)

The **render gate** for the migrated app. The numbers are proven by the SQL-fidelity
gate ([`sql-review.md`](sql-review.md)); this loop proves the *right value shows in
the right place, styled like the source*. Both sides are captured headlessly: Looker
through its render-task API, Hex through the MCP screenshot tools. No browser login
or local Playwright profile is needed.

## The two screenshot sources

| Side | Tool | Notes |
|---|---|---|
| **Source (Looker)** | `scripts/looker_fetch.py shots <dashboard_id>` | Looker's **render-task API** (`POST /render_tasks/dashboards/{id}/png` → poll → fetch), with the same API3 key as the rest of the skill. Pass `--width`/`--height` to match the source aspect. |
| **Migrated (Hex)** | `get_code_project_screenshot {projectRefId, cellName?}` | Renders the **unpublished preview**. With `cellName`, one React cell; without it, the full app. Pair it with `get_code_project_console` for runtime errors. |

After publishing (only on request), `get_code_app_screenshot` captures the published
app.

> **Looks:** `looker_fetch.py shots` renders **dashboards**. A single **Look** has no
> dashboard to capture — QA it side by side with the Look in Looker, or add a
> `render_tasks/looks/{id}/png` call if you need an automated source PNG.

## What screenshots can't show

- **Only the initial render.** Screenshots don't take parameter overrides, so they
  show the dashboard at its `hexdag.yaml` defaults. Check other filter states
  numerically with `evaluate_code_project_artifacts` + `parameters`
  ([`sql-review.md`](sql-review.md) §4a).
- **No interactions.** Changing an input, clicking, and hovering for tooltips aren't
  exercised. The customer tests the controls in the browser at the final confirm.
- **A short empty-state capture isn't a layout bug.** If evaluation has rows but
  the preview shows none, read the cell: table artifacts arrive as decoded table
  objects, so use `artifactToRows(value)` or `value.toArray()`, not `Array.isArray`.

## The loop

Repeat until the diff is clean. Never assume a fix landed; **re-screenshot and
re-diff every round.**

```
1. get_code_project_console + get_code_project_screenshot (full app)  +  the Looker PNG
2. diff panel by panel — for each tile, compare:
     • layout / position / relative size (row order from dashboard_layout)
     • the displayed numbers (against the gated artifacts + Looker's own values)
     • titles, colors (vs. the styling-spec hex codes), number/date formats, legends, sort
3. zero discrepancies? → EXIT (hand to the customer for the final confirm)
   else → continue
4. fix the source: edit the React cell's props or source, App.tsx, or (for a value
   problem) the dataflow/ cell, then re-gate that cluster
5. check_code_project_app (if your edit didn't already rebuild), then go to 1
```

### Diffing well

- **Compare per panel against a fixed checklist** (layout, numbers, titles, colors,
  formats). A whole-image pixel diff is noisy (fonts and antialiasing differ) and
  misses semantic errors. Use `cellName` captures to zoom in on one tile.
- **Numbers are verified against the gated artifacts**, not the picture. The
  screenshot confirms placement; the gate confirms correctness.
- **Fix in place.** Edit existing cells rather than creating replacements, and don't
  retry a screenshot or build without changing something.
- **Runtime errors first.** Clear errors from `get_code_project_console` before
  judging layout.

## Exit

The loop exits when a round produces zero discrepancies. Then the **final human
confirm**: give the customer the editor link (or `previewUrl`) and the Looker PNGs
side by side, and ask them to **exercise every filter and control**. Record in the
handoff what you inspected (screenshots) and what they tested (interactions)
separately.

## Cheat-sheet

- Looker source PNG: `python3 scripts/looker_fetch.py shots <dashboard_id> -o working/shots/looker-<id>.png`.
- Hex full app: `get_code_project_screenshot {projectRefId}`; one tile: add `cellName`.
- Runtime errors: `get_code_project_console {projectRefId}`.
- Rebuild check: `check_code_project_app {projectRefId}`.
- Other filter states: `evaluate_code_project_artifacts` with `parameters` (screenshots can't).
