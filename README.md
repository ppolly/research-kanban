# research-kanban

AI-orchestrated kanban pipeline for empirical research and journal-paper preparation. Built for Claude Code and Codex. Derived from [cyanluna.skills](https://github.com/cyanluna-git/cyanluna.skills) — same Neon-backed web board and 7-column schema, retargeted from software delivery to research.

Seven agents move a research task from a question to a verified, committed result or a submission-ready manuscript section. Every field is signed and timestamped, so each card is a complete provenance record of who did what and when.

---

## Why this exists

Two tool families sit next to this one. Agent kanban orchestrators (AgentFlow, aif-handoff, Vibe Kanban, the original cyanluna.skills) automate software delivery on a board. Autonomous-science systems (The AI Scientist, Agent Laboratory, PaperOrchestra, FARS) automate paper production as a linear, hands-off pipeline. Neither targets human-in-the-loop research work on a persistent board with hard audit gates.

The autonomous-science line also has a documented failure: automated reviewers overestimate quality and skip ablation-with-significance across seeds. This pipeline answers that by keeping the human at the review gates and forcing every task to declare falsifiable `done_when` criteria up front. The board is a control surface, not an autopilot.

---

## The pipeline

The board keeps the original 7 columns (same status enum, same DB, same web board). Only the labels and the agent behind each column change.

```
Question -> Design -> Design Review -> Execute -> Audit -> Verify -> Done
```

| Column (status)        | Agent        | Reads                                   | Writes                              |
| ---------------------- | ------------ | --------------------------------------- | ----------------------------------- |
| **Question** (`todo`)  | User         | —                                       | the question / claim                |
| **Design** (`planning`)| `Architect`  | description                             | plan, decision_log, done_when (gates)|
| **Design Review** (`plan_review`) | `Referee` | description, plan, done_when      | plan_review_comments                |
| **Execute** (`impl`)   | `Runner` + `Replicator` | plan, done_when                | implementation_notes                |
| **Audit** (`impl_review`)| `Auditor`  | plan, done_when, implementation_notes   | review_comments                     |
| **Verify** (`test`)    | `Verifier`   | implementation_notes                    | test_results                        |
| **Done** (`done`)      | —            | —                                       | auto-commit `[kanban #ID]`          |

`Framer` (the requirements-refinement agent) runs out-of-band via `/kanban-refine` to sharpen a vague question before it enters the pipeline.

Agent-to-original mapping, so model routing and templates map 1:1: Architect←Planner, Referee←Critic, Runner←Builder, Replicator←Shield, Auditor←Inspector, Verifier←Ranger, Framer←Refiner.

---

## Card types

The pipeline branches on the existing `card_type` field. One board, two kinds of real work plus two containers.

| `card_type`  | Execute means              | Audit means                                  | Verify means                                  |
| ------------ | -------------------------- | -------------------------------------------- | --------------------------------------------- |
| `experiment` | Run sims / analysis; record results + provenance | Claim–evidence, statistics, invariance, confounds | Re-run with fixed seeds; reproduce headline numbers; robustness gates |
| `manuscript` | Draft section in terse-academic-prose, citing experiment cards | Claim–evidence, citation integrity, prose discipline, abstract rules | LaTeX compile; resolve all refs/cites; banned-word lint |
| `explore`    | (direction report only — see `/kanban-explore`) | — | — |
| `epic`       | container for a paper or the proposal | — | — |

A `manuscript` card never invents numbers. It pulls every figure from the `done` experiment cards linked via `epic_id` or tags. If a number has no source card, Audit fails it on claim–evidence.

---

## Levels

Match pipeline depth to the artifact. Set at creation.

| Level        | Path                                                              | Use for                                          |
| ------------ | ---------------------------------------------------------------- | ------------------------------------------------ |
| **L1 Quick** | Question → Execute → Done                                         | one figure, a table, a referee-response paragraph, a small robustness check |
| **L2 Standard** | Question → Design → Execute → Audit → Done                    | a single result/experiment; a draft section      |
| **L3 Full**  | Question → Design → Design Review → Execute → Audit → Verify → Done | a headline claim feeding a paper; a complete, gated paper section |

---

## Scoring rubrics

Reviews are structured scores (1–5 per dimension), not approve/reject.

**Referee** (Design Review) scores the *design before any compute is spent*:

| Dimension       | Measures                                                     |
| --------------- | ------------------------------------------------------------ |
| Positioning     | Is the claim placed correctly against named prior work?      |
| Falsifiability  | Are the `done_when` gates verifiable, and could they fail?   |
| Identifiability | Is the claimed effect separable from confounds?              |
| Reproducibility | Deterministic, seeded, documented inputs?                    |

Average ≥ 4.0 → approved. Any score = 1, or average < 3.0 → changes requested (triggers `/kanban-refine`).

**Auditor** (Audit) scores the result or draft. Dimensions branch by `card_type`.

*experiment:* Claim–Evidence Alignment · Statistical Validity · Invariance/Robustness · Confound Control · Data Provenance · Reproducibility · Completeness.
Hard reject if Claim–Evidence = 1, Invariance = 1, or Confound Control = 1.

*manuscript:* Claim–Evidence Alignment · Citation Integrity · Prose Discipline (terse-academic-prose + banned-word list) · Structure (abstract rules: one paragraph, four components in order, no citations, no section refs) · Completeness.
Hard reject if Claim–Evidence = 1 or Citation Integrity = 1.

The `done_when` gate chain ties it together: Architect writes verifiable gates, Referee scores their quality, Runner must meet every gate, Auditor checks each one was actually met, Verifier re-runs them.

---

## Intervention prioritization

For any card whose goal is to move a KPI, interventions are ranked by **feasibility × expected effect in the target network**, not by theoretical interest. The prior lives in `kanban/interventions.md`. On a dense signalized grid (the LiveSUMO target), the default lever for raising average speed or cutting delay is **signal control** — adaptive/coordinated timing, ~10–30% travel-time gains — with **cordon pricing** as the large policy-level lever (NYC 2025: +15% CBD speed, −25% relief-zone delay). **Lane closure / link removal is conditional**: allowed only where a Braess precondition is first demonstrated in the subnetwork, and even then the effect is bounded and modest (real Manhattan pedestrianization cases gained less than projected). Freeway-only tools (ramp metering, variable speed limits) are never proposed for a surface grid.

This splits the portfolio cleanly. The Braess/PoA papers are **theory** — when and where the paradox exists — and are not gated. Any **applied** "improve KPI" card defaults to signal control and must justify its lever against the prior: Architect ranks and justifies, Referee rejects an infeasible or precondition-less intervention regardless of other scores. Tag cards `theory` vs `applied`.

---

## Commands

`/kanban` — list board; `/kanban add <title>`, `/kanban move <ID> <status>`, `/kanban edit <ID>`, `/kanban remove <ID>`, `/kanban stats`, `/kanban context` (session handoff).

`/kanban-run <ID> [--auto]` — push one card through the pipeline (default pauses at review gates). `/kanban-run step <ID>` runs one stage. `/kanban-run review <ID>` triggers audit for a card in `impl_review`.

`/kanban-refine <ID>` — Framer interview: turn a vague question into a falsifiable claim with measurable `done_when` gates and prior-art to position against.

`/kanban-explore <topic>` — read the codebase/literature context, produce a direction report, seed 3–7 phased cards. Writes no code and runs no experiments.

---

## LiveSUMO starting backlog

A map of the LiveSUMO portfolio onto the board. Statuses reflect where each piece stands — adjust as needed. All papers are preliminary work for the NSF proposal, so infrastructure is built for program-wide reuse, not per-paper.

```
#E1 [epic]        NSF proposal — umbrella (paper_development_plan/proposal_plan.md)
#E2 [epic]        Intermodal feeder-transit track (paper_intermodal/)
#E3 [epic]        Braess / PoA track
#E4 [epic]        Shared infrastructure (B2-NYC twin, backend, data snapshots)
```

| # | Epic | Type | Lvl | Status | Card |
| - | ---- | ---- | --- | ------ | ---- |
| C1 | E2 | manuscript | L3 | **Verify** | Intermodal paper — final title review + compile/abstract-rule check (25pp; congestion-razor 11.1%/18.8% at κ=1/κ=2 confirmed on real NYC geometry) |
| C2 | E3 | manuscript | L3 | **Done** | Paper 3 behavioral (pushed `fd3422b`) |
| C3 | E3 | manuscript | L3 | **Done** | PoA companion (pushed `7ac48e3`,`90ea6ea`; within-model PoA ≤1.4%, native marginal-cost recovers ≈0%) |
| C4 | E3 | experiment | L3 | **Execute** | Paper 3-3 certified boundary tracing, Braess demand window (`paper_braess_window`) — active Gate A; `done_when` = Gate A criteria |
| C5 | E3 | manuscript | L3 | **Audit** | Static-theory / bike paper (`paper_braess_bike`, TR-B); results in hand: Kendall τ=0.867 on Winnipeg at rgap 1e-4, certified absence on Sioux Falls across 5,000+ solves, BOCS-class surrogate repair, bike-lane reallocation |
| C6 | E4 | experiment | L2 | **Done** | B2-NYC real-geometry twin (in-sim baseline; 5 NYC sources: OSM, MTA GTFS, MTA Subway-OD 2024, NYC TLC yellow taxi 2024) — flagged reusable |
| C7 | E4 | infra | L1 | **Done** | LiveSUMO backend on Gemini 2.5 Flash; Chicago CDOT historical snapshot (`4g9f-3jbs`) |
| C8 | E1 | experiment | L3 | **Question** | Applied KPI demo (`applied`): raise average speed on B2-NYC by ranking and testing signal-control interventions (adaptive/coordinated) vs. alternatives; lane closure gated on first demonstrating a Braess link |

Two live fronts: **C4** (run the Gate A certification) and **C5** (audit then write the bike paper). C2/C3 are done; C1 needs only the title-and-compile pass; C6/C7 are shared infra. **C8** seeds the proposal's applied/deployment angle — a feasibility-ranked signal-control KPI demo on the shared B2-NYC twin.

---

## Writing discipline

`manuscript` cards inherit the project's `terse-academic-prose` skill. Runner drafts in it; Auditor scores Prose Discipline against the nine-category banned-word list and the abstract rules; Verifier runs the banned-word lint and the LaTeX compile. Style standard follows Friesz and Han (2019). Keep that skill installed project-scoped alongside the `.tex` files.

---

## Attribution & license

Derived from cyanluna-git/cyanluna.skills (MIT). Same Neon PostgreSQL + Vite/TypeScript board, same `kanban-board` launcher, same cross-PC sync. MIT License.
