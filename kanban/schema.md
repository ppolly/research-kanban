# Schema & field formats (research-kanban)

PostgreSQL `tasks` table (Neon). Same columns as cyanluna.skills; semantics retargeted. No migration required.

## Columns

- `id` — task number, surfaced as `#ID`.
- `project` — isolates per-project data (e.g. `livesumo`). Set by kanban-init.
- `title`, `description` — the research question / claim and its context.
- `tags[]` — free tags; reserved: `phase:N`, `infra`, `[Explore]`.
- `level` — `L1` | `L2` | `L3`.
- `priority` — `low` | `med` | `high`.
- `card_type` — `experiment` | `manuscript` | `explore` | `epic`.
- `epic_id` — parent epic (a paper or the proposal). Null for epics.
- `status` — `todo, planning, plan_review, impl, impl_review, test, done`.

## Agent-written fields

- `plan` — Architect's research design. experiment: hypotheses, factors, data sources + provenance, seeds, what would falsify the claim. manuscript: section outline, claim list, which experiment cards supply each number, target-venue conventions.
- `decision_log` — Architect's choices and their rationale.
- `done_when` — the falsifiable gate set. Each item is checkable by a skeptic and able to fail. Examples: "headline effect reproduces within ±2% across 5 seeds"; "κ=0 invariance holds"; "every cited number traces to a `done` card"; "LaTeX compiles, zero undefined \\ref/\\cite". Vague gates are rejected at Design Review.
- `plan_review_comments` — Referee's 4-dimension scores (Positioning, Falsifiability, Identifiability, Reproducibility) + decision.
- `implementation_notes` — Runner's results/provenance (experiment) or draft text (manuscript); Replicator appends the checks the result must pass.
- `review_comments` — Auditor's card_type-branched scores + decision.
- `test_results` — Verifier's gate run: reproduction + statistics (experiment) or compile + reference resolution + lint (manuscript).
- `agent_log` — chronological record of every agent action.

## done_when is the contract

The chain: Architect writes gates → Referee scores their quality → Runner meets every gate → Auditor checks each was met → Verifier re-runs them. A claim is `done` only when its gates verifiably hold.
