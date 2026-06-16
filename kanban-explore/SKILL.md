---
name: kanban-explore
description: Explore a codebase and the relevant literature for a research direction, produce a structured direction report, and seed phased tasks on the board. Writes no code and runs no experiments.
---

# kanban-explore

Use when you have a research direction but not yet a concrete plan. Explores both the LiveSUMO codebase/infra and the relevant prior art, then proposes directions and seeds cards.

## Commands

- `/kanban-explore <topic>` — explore, report, seed phased cards.
- `/kanban-explore` — no topic: enter a clarification interview first.

## Workflow

1. Validate topic context — check that *why* and *where* are present, not word count. If missing, ask.
2. Launch an Explore agent with a structured prompt covering: (A) codebase/infra structure relevant to the topic; (B) existing results and `done` cards that bear on it; (C) prior art and the gap (name the references); (D) constraints (data, compute, venue).
3. Produce a report: current state → key findings → 2–3 directions with pros/cons → recommendation. For each direction, note what would falsify the central claim.
4. The user chooses a direction (or "Cancel — save report only").
5. Seed 3–7 phased cards, each tagged `phase:N`, with `card_type` set (experiment or manuscript), linked to the report and to the relevant epic. For KPI-improvement topics, the report includes a ranked intervention shortlist (feasibility × effect from `interventions.md`), leads with realistic levers (e.g. signal control on a dense grid), and flags low-feasibility levers with the reason; never seed an exotic intervention (e.g. lane closure) as a phase-1 card for a practical KPI goal.
6. Save the full report permanently as an `[Explore]` epic (`#REPORT_ID`).

**Cancel path**: the report is still saved as an epic; no phased cards are created.

Does not write code or run experiments. Use `/kanban-refine <ID>` on a seeded card to sharpen it before `/kanban-run`.
