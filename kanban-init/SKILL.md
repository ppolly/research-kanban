---
name: kanban-init
description: Register the current project with the research-kanban board. Writes project config for Claude and Codex and a board launcher. Project data is isolated by the project column in Neon.
---

# kanban-init

Run once inside a project (e.g. the LiveSUMO repo).

## What it writes

- `.claude/kanban.json` — `{"project":"<slug>"}` (e.g. `livesumo`).
- `.codex/kanban.json` — same.
- `kanban-board/start.sh` — launcher (prefers `~/.codex/kanban-board`, falls back to `~/.claude/kanban-board`).

## Behavior

- Infer the slug from the directory name; confirm with the user.
- Do not create or migrate any database. All task data lives in Neon under the `project` column; the board and DB are shared infrastructure across projects and machines.
- After init, `/kanban add` and the rest operate against this project.
