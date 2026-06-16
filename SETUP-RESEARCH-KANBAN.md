# Setup

Two ways to stand this up. Both reuse the cyanluna.skills board and DB unchanged.

## Path A — derive from your existing install (recommended)

You already run cyanluna.skills. Apply the research retarget on top.

1. Clone this repo (or your pushed copy) and the source skills:
   ```
   git clone https://github.com/<you>/research-kanban.git
   git clone https://github.com/cyanluna-git/cyanluna.skills.git
   ```
2. Open `cyanluna.skills` in Claude Code and run `REVISION-PROMPT.md` from this repo. It transforms the skills in place.
3. Copy the transformed skills into your skills dirs (same as the original install):
   ```
   cp -R cyanluna.skills/kanban         ~/.claude/skills/
   cp -R cyanluna.skills/kanban-run     ~/.claude/skills/
   cp -R cyanluna.skills/kanban-refine  ~/.claude/skills/
   cp -R cyanluna.skills/kanban-init    ~/.claude/skills/
   cp -R cyanluna.skills/kanban-explore ~/.claude/skills/
   # Codex: symlink the same folders into ~/.codex/skills/
   ```
4. Restart Claude Code so the `/kanban*` commands reload.

The web board, Neon DB, and `start.sh` are untouched. No migration. Existing cards keep working under the new labels.

## Path B — install this repo's reference skills directly

This repo ships a complete reference implementation. Use it if you want the research version without running the prompt.

```
REPO="$PWD/research-kanban"
mkdir -p ~/.claude/skills
cp -R "$REPO"/kanban         ~/.claude/skills/
cp -R "$REPO"/kanban-run     ~/.claude/skills/
cp -R "$REPO"/kanban-refine  ~/.claude/skills/
cp -R "$REPO"/kanban-init    ~/.claude/skills/
cp -R "$REPO"/kanban-explore ~/.claude/skills/
```
Point them at your existing `~/.claude/kanban-board` (the board is shared infra; this repo does not duplicate it).

## Per-project

Inside the LiveSUMO repo:
```
/kanban-init
```
Writes `.claude/kanban.json` / `.codex/kanban.json` with `{"project":"livesumo"}` and the launcher. All LiveSUMO cards then live under the `livesumo` project column in Neon, alongside any other projects on the same board.

## Writing skill

Keep `terse-academic-prose` installed project-scoped in the LiveSUMO repo. `manuscript` cards depend on it.
