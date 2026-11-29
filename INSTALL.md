# Installing Agentflow

Two paths: the **manual procedure** (primary, works anywhere) and the **optional installer script**.
Both are non-destructive and repeatable. Re-running never overwrites existing files — existing
project rules are preserved; conflicts are listed for you to decide.

## Path A — Manual procedure

1. **Dry run (optional):** list what will be created. Nothing below touches existing files except
   the managed blocks in step 4.
2. **Create `.agentflow/` and `agentflow_output/`** in the project root:
   - `.agentflow/skills/` and `.agentflow/scripts/`
   - `agentflow_output/ACTIVE.md`, `agentflow_output/ARCHIVE.md`, `agentflow_output/NOTES.md`
3. **Copy framework files** from this repository into `.agentflow/`:
   - `src/init/*.md` → `.agentflow/` (project.md, gates.md, lanes.md, safety.md, protected.md,
     workflow-map.md, STATE.md, CHEATSHEET.md)
   - `src/skills/*` → `.agentflow/skills/`
   Skip any file that already exists in the target — project copies override shared ones (and the
   override is visible/logged).
4. **Adapters & core slash commands:** append to `AGENTS.md` (and `CLAUDE.md`) the managed block
   from `src/adapters/AGENTS.md`, wrapped in `<!-- agentflow:begin v1.0.0 -->` … `<!-- agentflow:end -->`.
   Generate lightweight `.agents/skills/af-*/SKILL.md` stubs for the 8 core commands from `workflow-map.md`, plus `report.html` in the project root.
5. **Gitignore:** ensure `.agentflow/scripts/__pycache__/` and `*.pyc` are ignored. Warn:
   committed records in `agentflow_output/` can contain business-sensitive requirements — review before pushing to a public repo.
6. **Stamp the version:** `project.md` carries `framework_version`; update it on upgrades.

## Path B — Optional installer script (Python 3, zero dependencies)

```bash
# Preview exactly what would be created or changed:
python tools/install.py <project-root> --dry-run

# Install:
python tools/install.py <project-root>
```

The script creates `.agentflow/` and `agentflow_output/`, copies skills/scripts where missing,
generates the 8 core `.agents/skills/af-*` stubs + root `report.html`, appends managed blocks to `AGENTS.md`/`CLAUDE.md`, and adds a recommended `.gitignore` only if you
have none. Existing files are never overwritten; re-runs update only the managed block.

## After install

1. Open your agent (Claude Code, OpenCode, Cursor, Codex, Windsurf, Cline, Copilot agent mode, or
   plain chat) and run `/af-start` or say "follow AGENTS.md".
2. The agent tests what it can do (write a file? run a command?), declares its **tier**, and
   proposes a **defaults sheet** for you to approve — this creates `project.md`.
3. Per-agent permission guidance: `docs/adapter-guide.md`. Keep "auto-approve everything" modes
   OFF — bypass modes undermine human approvals.

## Uninstall

`python tools/install.py <project-root> --uninstall` (archives `.agentflow/` as a readable folder,
removes only managed blocks), or follow `UNINSTALL.md`.
