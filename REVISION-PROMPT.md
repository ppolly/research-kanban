# REVISION PROMPT — run in Claude Code

Paste the block below into Claude Code from inside a fresh clone of `cyanluna.skills`. It rewrites the skills for empirical research and journal-paper preparation while preserving all infrastructure (DB schema, web board, API contract, launcher, cross-PC sync). It changes prose and agent behavior only — no schema migration.

---

You are retargeting this repository (a clone of cyanluna-git/cyanluna.skills) from software delivery to empirical research and journal-paper preparation. Read the existing files before editing; transform them, do not regenerate blindly. Preserve all infrastructure: the PostgreSQL status enum, `kanban-board/` web app, `plugins/kanban-api.ts`, the `POST /api/task` contract (`project, title, description, tags, level, priority, card_type, epic_id`, default `todo`), `start.sh`, models.json structure, and cross-PC Neon sync. Do not migrate the DB. Keep the 7-column board; only relabel columns and rewrite agent behavior.

## 1. Column relabeling (UI only — status enum unchanged)

| status (keep)  | new label       |
| -------------- | --------------- |
| `todo`         | Question        |
| `planning`     | Design          |
| `plan_review`  | Design Review   |
| `impl`         | Execute         |
| `impl_review`  | Audit           |
| `test`         | Verify          |
| `done`         | Done            |

Find every user-facing column label in `kanban-board/` (board headers, list view, chronicle/timeline event labels, card-detail progress bar) and the markdown table renderer in `kanban/SKILL.md`, and apply the new labels. Update the lifecycle event names in the Chronicle view to: Created · Designed · Reviewed · Executed · Audited · Verified · Completed.

## 2. Agent rename (1:1 — keep signature pattern and models.json routing)

| old (nickname / file)            | new nickname | new file                              |
| -------------------------------- | ------------ | ------------------------------------- |
| Planner / plan-agent.md          | Architect    | templates/design-agent.md             |
| Critic / review-agent.md         | Referee      | templates/design-review-agent.md      |
| Builder / worker-agent.md        | Runner       | templates/execute-agent.md            |
| Shield / tdd-tester.md           | Replicator   | templates/replication-agent.md        |
| Inspector / code-review-agent.md | Auditor      | templates/audit-agent.md              |
| Ranger / test-runner.md          | Verifier     | templates/verify-agent.md             |
| Refiner                          | Framer       | (kanban-refine)                       |

Keep the signature rule. Header format stays: `> **Architect** \`opus\` · <ISO8601>`. Update models.json keys to the new nicknames, preserving the existing model routes (the agent that was opus stays opus, etc., for both Claude and Codex routes).

## 3. Card types (use the existing `card_type` field — no schema change)

Support four values: `experiment`, `manuscript`, `explore`, `epic`. Every pipeline agent must read `card_type` and branch:

- `experiment` — Execute runs simulations/analysis and records results + data provenance into `implementation_notes`. Audit and Verify use the experiment dimensions/gates below.
- `manuscript` — Execute drafts the section in the project's `terse-academic-prose` style, pulling every number from linked `done` experiment cards (via `epic_id` or tags). It must never invent a figure; an unsourced number is a claim–evidence failure. Audit and Verify use the manuscript dimensions/gates below.
- `explore` — direction report only; `/kanban-explore` owns it; not run through the pipeline.
- `epic` — container; never run.

## 4. Rewrite the rubrics

**Referee (Design Review)** — 4 dimensions, scored 1–5:
Positioning (claim placed against named prior work), Falsifiability (`done_when` gates verifiable and able to fail), Identifiability (effect separable from confounds), Reproducibility (deterministic, seeded, documented inputs).
Average ≥ 4.0 → approved. Any 1, or average < 3.0 → changes requested + recommend `/kanban-refine`.

**Auditor (Audit)** — branch on `card_type`:
- experiment: Claim–Evidence Alignment, Statistical Validity, Invariance/Robustness, Confound Control, Data Provenance, Reproducibility, Completeness. Hard reject if Claim–Evidence=1, Invariance=1, or Confound Control=1.
- manuscript: Claim–Evidence Alignment, Citation Integrity, Prose Discipline (terse-academic-prose + banned-word list), Structure (abstract rules: one paragraph, four components in order, no citations, no section references), Completeness. Hard reject if Claim–Evidence=1 or Citation Integrity=1.

## 5. Redefine `done_when` semantics

`done_when` is the falsifiable gate set (the project's "Gate A / Gate R" idea). Architect writes gates a skeptic could check and that could fail — e.g. "headline effect reproduces within ±X% across N seeds", "κ=0 invariance holds", "all cited numbers trace to a `done` card", "manuscript compiles with zero undefined references". Vague gates ("results look good") must be rejected by Referee.

## 5b. Intervention prior for KPI cards

Add `kanban/interventions.md`: an evidence-based ranking of traffic interventions by feasibility × expected KPI effect, segmented by network context (dense signalized grid / arterial / freeway). For a dense grid, default the speed/delay lever to signal control (adaptive/coordinated); rank cordon pricing as the large policy-level lever; mark ramp metering and variable speed limits as freeway-only; gate lane closure / link removal (Braess exploitation) on a demonstrated precondition. Wire it in: for any KPI card, Architect states the network context, enumerates context-appropriate candidates, ranks by feasibility × effect, and justifies the chosen lever — citing a Braess-precondition card before proposing link removal. Referee rejects an infeasible or precondition-less intervention regardless of other scores. Explore seeds a ranked shortlist that leads with realistic levers. Keep theory cards (Braess/PoA existence, boundaries, PoA bounds) exempt from the precondition gate; tag cards `theory` vs `applied`. Ground the magnitudes in cited sources (FHWA ASCT, NYC CBD tolling evaluations, the 4/3 PoA bound).

## 6. Rewrite each SKILL.md and template body

- `kanban/SKILL.md` + `shared.md` + `schema.md`: replace the software framing (build/test/lint/commit-of-code) with the research framing above; keep API endpoints, error handling, and field formats. `schema.md` documents the same fields, with research-specific guidance for `card_type`, `done_when` (gates), and the agent-written fields.
- `kanban-run/SKILL.md`: same orchestration, research stage names; Verify branches by card_type (experiment: re-run with fixed seeds + reproduce headline numbers within tolerance + robustness/invariance gates + statistical tests; manuscript: LaTeX compile + resolve every \\ref/\\cite + banned-word lint + abstract-rule check). Done auto-commits `[kanban #ID]` (commit the manuscript/result artifacts and notes; for experiment cards, commit the analysis/figure outputs, not large raw data).
- `kanban-refine/SKILL.md` (Framer): interview that converts a vague question into a precise falsifiable claim, measurable `done_when` gates, and a short list of prior work to position against.
- `kanban-explore/SKILL.md`: explore the codebase AND the relevant literature/prior art; produce a direction report (current state → key findings → 2–3 directions with pros/cons → recommendation); seed 3–7 phased cards; save the report as an `[Explore]` epic. Writes no code, runs no experiments.
- `kanban-init/SKILL.md`: unchanged behavior; still writes `.claude/kanban.json`, `.codex/kanban.json`, and the launcher; project isolation via the `project` column.

## 7. Templates content

Each agent template must: state the nickname and signature header; read the listed fields; branch on `card_type` where relevant; and write only its own field. The Runner template for `manuscript` cards must instruct: load the `terse-academic-prose` skill, draft only from sourced numbers, follow the banned-word list and abstract rules. The Replicator template defines, before/alongside execution, the checks the result must pass (experiment: seeds, perturbations, ablations, invariance; manuscript: claim-evidence checklist + required citation list).

## 8. README and docs

Rewrite `README.md` and `SETUP-KANBAN.md` for the research pipeline (columns, agents, card types, levels, rubrics, commands). Keep install/sync/board instructions. Add an attribution line: derived from cyanluna-git/cyanluna.skills (MIT).

## 9. Do not touch

`model-router` and `gemini-claude-loop` references — leave as-is or remove if absent locally. Do not add network calls or phone-home. Keep skills pinned to the local board.

When done, print a summary of every file changed and the new column/agent/rubric mapping, and run a dry `/kanban list` against the existing board to confirm the relabel renders without schema errors.
