# Shared context (research-kanban)

Loaded by every kanban skill. Same infrastructure as cyanluna.skills.

## Pipeline

```
Question -> Design -> Design Review -> Execute -> Audit -> Verify -> Done
 todo       planning   plan_review      impl       impl_review test    done
```

Agents: Architect (Design), Referee (Design Review), Runner + Replicator (Execute), Auditor (Audit), Verifier (Verify), Framer (refine, out-of-band).

For KPI-improvement cards, Architect and the Explore agent consult `kanban/interventions.md`, which ranks interventions by feasibility × expected effect per network context (default speed/delay lever on a dense grid: signal control).

## API

Base: the local kanban-board API (see `kanban-board/plugins/kanban-api.ts`). All calls include the project from `.claude/kanban.json`.

- `POST /api/task` — create. Body: `project, title, description, tags[], level, priority, card_type, epic_id?`. Defaults to status `todo`.
- `GET  /api/tasks?project=<p>` — list.
- `GET  /api/task/:id` — fetch one (all agent fields).
- `PATCH /api/task/:id` — update fields and/or status. Status changes must be valid transitions or the API rejects them.
- `DELETE /api/task/:id` — remove.

Field writes carry the signed header (see signature rule). Append to `agent_log` on every agent action.

## Error handling

- Board unreachable → tell the user to start it: `./kanban-board/start.sh` (or `~/.claude/kanban-board/start.sh`). Do not fall back to local files; the board is the single source of truth (Neon).
- Invalid transition → report the current status and the allowed next states; do not force.
- Missing `card_type` on a task entering the pipeline → stop and ask; behavior is undefined without it.

## Provenance & reuse

Infrastructure (simulation twins, data snapshots, harnesses) is built for program-wide reuse across papers, not scoped per card. Tag reusable infra cards `infra` and link them from the epics that consume them.
