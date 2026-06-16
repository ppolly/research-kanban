---
name: kanban
description: Research task CRUD and board view for the research-kanban pipeline. Use to create, list, move, edit, and remove research tasks (experiments and manuscript sections) on the Neon-backed board. Branches behavior on card_type (experiment / manuscript / explore / epic).
---

# kanban — research task CRUD & board

Manage research tasks on a 7-column board backed by Neon PostgreSQL. Columns, in order: **Question → Design → Design Review → Execute → Audit → Verify → Done** (status enum `todo, planning, plan_review, impl, impl_review, test, done`). See `shared.md` for the API contract and `schema.md` for field formats.

## Commands

- `/kanban` or `/kanban list` — render the board as a markdown table (group by status, show #ID, type, level, priority, title).
- `/kanban context` — session handoff: per-column counts, active cards, what each in-flight agent last wrote.
- `/kanban add <title>` — create a task. Prompt for: `card_type` (experiment / manuscript / explore / epic), `level` (L1/L2/L3), `priority`, `description`, `tags`, and optional `epic_id`. New tasks default to `todo`.
- `/kanban move <ID> <status>` — move a card. The API enforces valid transitions.
- `/kanban edit <ID>` — edit fields interactively.
- `/kanban remove <ID>` — delete a card (confirm first).
- `/kanban stats` — counts per column and completion rate.

## card_type branching

Every downstream agent reads `card_type`:

- **experiment** — produces results/data. Execute runs simulation/analysis and records results + provenance. Audit/Verify apply the experiment rubric and gates.
- **manuscript** — produces paper text. Execute drafts in the `terse-academic-prose` skill, sourcing every number from linked `done` experiment cards. Audit/Verify apply the manuscript rubric and gates.
- **explore** — direction report; owned by `/kanban-explore`; not run.
- **epic** — container (a paper, the proposal). Holds child cards via `epic_id`. Never run.

## Levels

- **L1** Question → Execute → Done
- **L2** Question → Design → Execute → Audit → Done
- **L3** Question → Design → Design Review → Execute → Audit → Verify → Done

## Signature rule

Every agent prepends a header to the field it writes:
`> **<Nickname>** \`<model>\` · <ISO8601>`
This makes each card a complete, attributable provenance record.

## Rendering

`/kanban list` prints columns with the research labels above. Never print the raw enum to the user; map `todo→Question`, `planning→Design`, `plan_review→Design Review`, `impl→Execute`, `impl_review→Audit`, `test→Verify`, `done→Done`.
