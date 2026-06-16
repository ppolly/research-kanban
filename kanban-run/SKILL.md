---
name: kanban-run
description: Orchestrate the research pipeline for a single task. Pushes a card through Design, Design Review, Execute, Audit, Verify, Done, dispatching the right agent per stage and branching on card_type. Pauses at review gates by default.
---

# kanban-run — research pipeline orchestration

Run one card through the pipeline. Read `card_type` and `level` first; they determine the path.

## Commands

- `/kanban-run <ID> [--auto]` — full pipeline for the card's level. Default pauses at review gates (after Design Review, after Audit) for human approval. `--auto` runs straight through.
- `/kanban-run step <ID>` — execute only the next stage, then exit.
- `/kanban-run review <ID>` — run Audit for a card in `impl_review`.

## Paths by level

- **L1**: Execute → Done.
- **L2**: Design → Execute → Audit → Done.
- **L3**: Design → Design Review → Execute → Audit → Verify → Done.

At each stage, dispatch the agent (Architect, Referee, Runner+Replicator, Auditor, Verifier) per `kanban/models.json`. Each agent reads/writes only its fields and appends to `agent_log`.

## Stage behavior

- **Design** — Architect writes plan + decision_log + done_when (gates).
- **Design Review** — Referee scores 4 dims; changes-requested loops back to Design (recommend `/kanban-refine` if the question itself is weak).
- **Execute** — Runner produces results/provenance (experiment) or draft (manuscript); Replicator appends the must-pass checks. Runner verifies every `done_when` gate.
- **Audit** — Auditor scores card_type-branched dims; reject loops back to Execute with the specific fix.
- **Verify** — Verifier re-runs the gates. experiment: reproduce headline numbers within tolerance + robustness/invariance + statistics. manuscript: LaTeX compile + resolve all \\ref/\\cite + banned-word lint + abstract rules. Fail loops back to Execute.
- **Done** — auto-commit `[kanban #ID]`. Commit analysis/figures/notes and manuscript artifacts; do not commit large raw datasets (reference their provenance instead).

## Rework loops

A reject or failed gate routes back to the stage that can fix it (Audit→Execute, Verify→Execute, Design Review→Design). If a loop stops converging, stop and hand off as "Done + manual review required" rather than passing silently.
