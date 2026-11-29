# Completed Tickets

| ID | Title | Closed | Actual | Review |
|---|---|---|---|---|
| T-003-licence | Owner chooses and records the framework licence | 2026-11-17 | — | changes-requested |
| T-004-cleanup-git | Remove test artifacts and initialise git for publishing | 2026-11-17 | — | approved |
| T-005-agtsy-skills | Expose /af-* commands as native Antigravity skills | 2026-11-21 | — | approved |
| T-006-node-install-loop | Node.js/npx installer with question loop and no-coding gate | 2026-11-21 | — | approved |
| T-007-one-command-init | Single init command combining install + loop + doctor | 2026-11-21 | — | approved |
| T-008-ergonomics-and-craft | Overhaul agent workflow speed, UI/UX craft standards, runtime verification, and CLI parity | 2026-11-25 | — | approved |
| T-009-html-status-dashboard | Add live HTML Project Status Dashboard skill, generator, charts, and auto-install wiring | 2026-11-25 | — | approved |
| T-010-auto-git-init | Automatically initialize git repository on init, install, and /af-start | 2026-11-25 | — | approved |
| T-011-clean-context-build-loop | Add clean-context BUILD-BRIEF generator, /af-build loop command, and fresh-session handoff | 2026-11-25 | — | approved |
| T-012-github-owner-identity | Use current GitHub username as project owner and replace generic "owner" in decision and confirmation records | 2026-11-25 | — | approved |
| T-013-python-automation-scripts | Add Python automation scripts for record/plan/test creation, verification execution, and gate checks | 2026-11-25 | — | approved |
| T-014-full-python-cli-automation | Add full Python automation for env-probe, coverage, diff-check, next router, live smoke, commit, batch req, and git hooks | 2026-11-25 | 25m, ~18k (approximate) | approved |

## Detailed Records

<!-- id: T-003-licence | status: done | closed: 2026-11-17T16:05:30Z -->
<details><summary>T-003-licence: Owner chooses and records the framework licence (changes-requested, 2026-11-17)</summary>

- **Lane:** standard | **Priority:** must | **Size:** S | **Actual:** —
- **AC1:** ✅ Given the owner states a licence choice, then a LICENSE file exists and a decision record D-<id>.md records it (two-way decision).
- **AC2:** ✅ Given attribution is owed for inspiration sources, then attribution is recorded or explicitly declared none.
- **AC1:** ✅ document-review + user-confirmation (owner's verbatim words in the approval record)
- **AC2:** ✅ document-review
- **Verification (command-output):** pass — - LICENSE present with MIT text (Copyright (c) 2026 Agentflow Project).
- **Review (fresh-session):** changes-requested — Reviewer: fresh-session agent (independent of the author). Reviewer re-ran
- **Review (fresh-session):** changes-requested — Reviewer: same independent reviewer persona as round 1 (fresh session, read-only).

</details>

<!-- id: T-004-cleanup-git | status: done | closed: 2026-11-17T17:31:00Z -->
<details><summary>T-004-cleanup-git: Remove test artifacts and initialise git for publishing (approved, 2026-11-17)</summary>

- **Lane:** standard | **Priority:** must | **Size:** S | **Actual:** —
- **AC1:** ✅ Given temp install-test directories exist in %TEMP%, when cleaned, then none remain.
- **AC2:** ✅ Given evals/_gen_golden.py is a build helper, when removed, then the golden fixture still validates PASS.
- **AC3:** ✅ Given git init + initial commit run, then the repo is a valid git repository with a clean first commit containing the framework.
- **AC4:** ✅ Given the changes, then python tools/validate.py . still PASSes.
- **Manifest:** %TEMP%/af-install-test*, evals/_gen_golden.py, evals/scale/, evals/state-fixtures/, evals/scenarios/bad-behaviour/, evals/scenarios/wrong-command/, tools/validate.mjs, tools/validate.ps1, tools/validate.sh, tools/__pycache__/, evals/RUN-EVALS.md, .gitignore, .git, .agentflow/events/, .agentflow/verifications/, .agentflow/STATE.md | Approved: owner
- **Verification (command-output):** pass — - AC1: 0 temp install-test dirs remain (was 3).
- **Review (fresh-session):** changes-requested — Reviewer: fresh-session agent, read-only. Re-verified all deletions, retained content,
- **Review (fresh-session):** approved — Reviewer: same independent persona as round 1 (fresh session, read-only). All three

</details>

<!-- id: T-005-agtsy-skills | status: done | closed: 2026-11-21T09:15:00Z -->
<details><summary>T-005-agtsy-skills: Expose /af-* commands as native Antigravity skills (approved, 2026-11-21)</summary>

- **Lane:** standard | **Priority:** must | **Size:** S | **Actual:** —
- **AC1:** ✅ Given the installer runs, then each command in `.agentflow/commands/af-<name>.md` is also copied to `.agents/skills/af-<name>/SKILL.md` (front matter name/description preserved), non-destructively.
- **AC2:** ✅ Given a re-run of the installer, then existing `.agents/skills/` files are skipped, not overwritten.
- **AC3:** ✅ Given the Antigravity docs mechanism (skills auto-convert to slash commands; `/skills reload` refreshes), then the adapter guide documents this with the verification date.
- **AC4:** ✅ Given a fresh temp install, then `.agents/skills/af-start/SKILL.md` exists with valid front matter, and the repo validator still PASSes.
- **Manifest:** tools/install.py, docs/adapter-guide.md, src/adapters/antigravity.md, C:/Users/User/Desktop/Test-adm/sample-app/.agents/skills/** (owner's project, non-destructive copy only), %TEMP%/af-agtsy-test*, .agentflow/events/, .agentflow/verifications/, .agentflow/evidence/, .agentflow/STATE.md | Approved: owner
- **Verification (command-output):** pass — - AC1: installer copies each `af-<name>.md` command to `.agents/skills/af-<name>/SKILL.md` (88 total incl. 34 skills) — temp test PASS.
- **Review (fresh-session):** approved — Reviewer: fresh-session agent, read-only. Independently re-verified all four ACs: source

</details>

<!-- id: T-006-node-install-loop | status: done | closed: 2026-11-21T09:31:00Z -->
<details><summary>T-006-node-install-loop: Node.js/npx installer with question loop and no-coding gate (approved, 2026-11-21)</summary>

- **Lane:** standard | **Priority:** must | **Size:** L | **Actual:** —
- **AC1:** ✅ `npx <repo>/bin/agentflow.js install <project>` (or `npm install -g .` + `agentflow install <project>`) installs the framework into a target project non-destructively.
- **AC2:** ✅ `agentflow loop <project>` scans `.agentflow/questions/` for blocking unanswered questions, prompts the developer one at a time, writes verbatim answer records, and repeats until no open blocking questions remain.
- **AC3:** ✅ `agentflow doctor <project>` (pre-edit gate) refuses to proceed if any blocking question is unanswered OR requirements are not baselined, unless `--skip-questions` is passed.
- **AC4:** ✅ The edit lock / manifest check honors the gate: manifests created while open blocking questions exist carry a `questions_closed: false` flag and are rejected by the gate.
- **AC5:** ✅ All existing functionality (Python validator, existing installer, adapters) keeps working; new Node.js CLI is additive.
- **AC4:** ✅ document-review + command-output (manifest flag + doctor rejection)
- **AC5:** ✅ command-output (`python tools/validate.py .` still PASS)
- **Manifest:** package.json, bin/agentflow.js, tools/agentflow-gate.js, tools/agentflow-loop.js, docs/quickstart.md, tools/install.py, tools/validate.py, .agentflow/events/, .agentflow/verifications/, .agentflow/evidence/, .agentflow/STATE.md
- **Verification (command-output):** pass — - AC1: package.json bin field → bin/agentflow.js; `npx github:GurunathJadhav/ADM-TOOL install <project>` resolves and runs.
- **Review (fresh-session):** approved — Reviewer: fresh-session agent, read-only. Re-verified all four ACs:

</details>

<!-- id: T-007-one-command-init | status: done | closed: 2026-11-21T17:40:00Z -->
<details><summary>T-007-one-command-init: Single init command combining install + loop + doctor (approved, 2026-11-21)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** —
- **AC1:** ✅ `agentflow init <project>` runs install → loop → doctor sequentially and stops if any step fails.
- **AC2:** ✅ If install finds the project already has `.agentflow/`, init skips install and proceeds to loop.
- **AC3:** ✅ If loop finds no open blocking questions, init proceeds directly to doctor.
- **AC4:** ✅ If doctor is blocked, init exits non-zero and tells the user to run `agentflow loop` then `agentflow doctor`.
- **AC5:** ✅ Validator still PASSes after the change.
- **AC5:** ✅ command-output (`python tools/validate.py .`)
- **Manifest:** bin/agentflow.js, .agentflow/events/, .agentflow/verifications/, .agentflow/evidence/, .agentflow/STATE.md
- **Verification (command-output):** pass — **Method:** `node bin/agentflow.js init test-init-target`
- **Review (fresh-session):** approved — Verified `bin/agentflow.js` `init`, `install`, `loop`, and `doctor` flows cleanly orchestrate setup, blocking question loop, and gate diagnostics.

</details>

<!-- id: T-008-ergonomics-and-craft | status: done | closed: 2026-11-25T13:30:01Z -->
<details><summary>T-008-ergonomics-and-craft: Overhaul agent workflow speed, UI/UX craft standards, runtime verification, and CLI parity (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** —
- **AC1:** ✅ `src/init/project.md`, `gates.md`, `lanes.md`, `workflow-map.md`, and `af-start.md` support workflow presets (`rapid`, `balanced` default, `strict`), slice-level editing in `rapid`/`balanced` (not 1-file halt), expanded S/M budgets, and streamlined solo review without stalling on external reviewers.
- **AC2:** ✅ New skill `src/skills/frontend-and-ui-craft/SKILL.md` exists and `src/profiles/web-app/PROFILE.md` + `src/skills/lean-architecture/SKILL.md` + `src/skills/using-agentflow/SKILL.md` mandate polished design tokens, responsive layout, empty/loading/error/interactive states, and clarify that lean architecture never means bare/unstyled UI.
- **AC3:** ✅ `src/commands/af-verify.md`, `af-edit-plan.md`, `af-start-ticket.md`, `af-review.md`, `af-done.md`, and `src/skills/tdd-implementation/SKILL.md` support vertical-slice edits and mandate real runtime/smoke verification (build + tests + live render/interaction/console-error check) before closing UI/app tickets.
- **AC4:** ✅ `src/adapters/AGENTS.md` (<=60 lines), `src/adapters/antigravity.md`, and repo `AGENTS.md` reflect the streamlined, craft-focused instructions cleanly.
- **AC5:** ✅ `bin/agentflow.js` mirrors `/af-*` commands and skills into `.agents/skills/` (non-destructively), exposes `validate`, removes dead hardcoded paths in `tools/agentflow-loop.js`, `tools/validate.py` handles slugged/short ticket IDs + preset modes, and `README.md` documents the current CLI accurately.
- **AC6:** ✅ `node bin/agentflow.js init <temp-dir>` installs `.agentflow/`, `.agents/skills/af-start/SKILL.md`, `AGENTS.md`, `CLAUDE.md`, passes `doctor`, and `python tools/validate.py .` passes with exit 0.
- **AC6:** ✅ command-output (`node bin/agentflow.js init`, `doctor`, `validate.py .`)
- **Manifest:** src/init/project.md, src/init/lanes.md, src/init/gates.md, src/init/workflow-map.md, src/adapters/AGENTS.md, src/adapters/antigravity.md, src/skills/lean-architecture/SKILL.md, src/skills/tdd-implementation/SKILL.md, src/skills/using-agentflow/SKILL.md, src/profiles/web-app/PROFILE.md, src/commands/af-start.md, src/commands/af-edit-plan.md, src/commands/af-start-ticket.md, src/commands/af-verify.md, src/commands/af-review.md, src/commands/af-done.md, bin/agentflow.js, tools/agentflow-loop.js, tools/validate.py, README.md, AGENTS.md, .agentflow/**, src/skills/frontend-and-ui-craft/SKILL.md, .agentflow/** | Approved: owner
- **Verification (command-output):** pass — - Updated `src/init/project.md`, `lanes.md`, `gates.md`, `workflow-map.md` for `rapid` / `balanced` (default) / `strict` modes, cohesive vertical-slice workflow, and expanded S/M budgets.
- **Review (fresh-session):** approved — Reviewed all modified framework templates, commands, skills, profiles, adapters, CLI (`bin/agentflow.js`), `tools/agentflow-loop.js`, `tools/validate.py`, and `README.md`:

</details>

<!-- id: T-009-html-status-dashboard | status: done | closed: 2026-11-25T17:25:35Z -->
<details><summary>T-009-html-status-dashboard: Add live HTML Project Status Dashboard skill, generator, charts, and auto-install wiring (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** —
- **AC1:** ✅ `tools/agentflow-report.js` parses `.agentflow/` Markdown records (project, state, requirements, tickets, events, verifications, reviews, blockers, risks, waivers, questions) with zero external dependencies and writes a responsive, modern, theme-toggleable `.agentflow/report.html` with mathematically accurate inline SVG pie/donut charts, grouped/stacked bar charts, MVP & story progress, estimated vs actual timings, token consumption, quality gate coverage, and searchable ticket table.
- **AC2:** ✅ `bin/agentflow.js` copies `tools/agentflow-report.js` to `.agentflow/report.js` and generates initial `.agentflow/report.html` during `install`/`init`, exposes `agentflow report <project>`, and checks it in `doctor`.
- **AC3:** ✅ New skill `src/skills/project-status-dashboard/SKILL.md` exists and is mirrored into `.agents/skills/` on install.
- **AC4:** ✅ `src/templates/ticket.md`, `src/commands/af-ticket.md`, `src/commands/af-report.md`, `src/commands/af-done.md`, `src/commands/af-start.md`, `src/adapters/AGENTS.md` (<=60 lines), `AGENTS.md`, `tools/install.py`, and `README.md` are updated so agents record `mvp`/`est_minutes`/`actual_minutes`/`approx_tokens` and keep `.agentflow/report.html` updated automatically.
- **AC5:** ✅ Verified on both `ADM-Tool` itself and `evals/golden-project` + fresh `init` temp project; `tools/validate.py .` and `evals/golden-project` pass with exit 0.
- **AC5:** ✅ command-output (`node bin/agentflow.js report`, `init`, `doctor`, `validate.py`)
- **Manifest:** bin/agentflow.js, tools/install.py, src/templates/ticket.md, src/commands/af-report.md, src/commands/af-done.md, src/commands/af-start.md, src/commands/af-ticket.md, src/adapters/AGENTS.md, AGENTS.md, README.md, .agentflow/**, tools/agentflow-report.js, src/skills/project-status-dashboard/SKILL.md, .agentflow/** | Approved: owner
- **Verification (command-output):** pass — All ACs pass:
- **Review (fresh-session):** approved — Verified zero-dependency dashboard generator, SVG chart math, theme toggle, responsive layout, skill instructions, CLI `report` integration, and `validate.py` compliance. Caught and fixed `decisions` reference bug prior to sign-off; re-ran end-to-end tests cleanly.

</details>

<!-- id: T-010-auto-git-init | status: done | closed: 2026-11-25T17:29:10Z -->
<details><summary>T-010-auto-git-init: Automatically initialize git repository on init, install, and /af-start (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** S | **Actual:** —
- **AC1:** ✅ `bin/agentflow.js` (`install` / `init`) and `tools/install.py` run `git init -b main` (fallback `git init`) when `<target>` is not already inside a git repository, skip safely when already inside a git repo, and support `--dry-run`.
- **AC2:** ✅ `bin/agentflow.js doctor` checks git repository initialization status.
- **AC3:** ✅ `src/commands/af-start.md`, `src/skills/git-workflow/SKILL.md`, and `README.md` ensure git initialization during `/af-start` and establish a clean initial baseline commit (`HEAD`) safely after `.gitignore` verification.
- **AC4:** ✅ Tested in an isolated non-git scratch folder (`git init` runs, `doctor` reports git ready, re-run skips cleanly) and `tools/validate.py` passes.
- **Manifest:** bin/agentflow.js, tools/install.py, src/commands/af-start.md, src/skills/git-workflow/SKILL.md, README.md, .agentflow/**, .agentflow/** | Approved: owner
- **Verification (command-output):** pass — All ACs pass:
- **Review (fresh-session):** approved — Verified `ensureGitRepo` placement, parent-repo nesting guard (`--show-toplevel`), `--dry-run` safety, `doctor` check, Python installer parity, and `/af-start` baseline commit instructions.

</details>

<!-- id: T-011-clean-context-build-loop | status: done | closed: 2026-11-25T17:34:05Z -->
<details><summary>T-011-clean-context-build-loop: Add clean-context BUILD-BRIEF generator, /af-build loop command, and fresh-session handoff (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** —
- **AC1:** ✅ `tools/agentflow-build.js` builds `.agentflow/BUILD-BRIEF.md` (distilled requirements, ADRs, environment build/test/smoke commands, ordered MVP ticket queue) and `.agentflow/BUILD-PROMPT.txt` (copy-pasteable fresh-session loop prompt) cleanly from `.agentflow/` records with zero external dependencies.
- **AC2:** ✅ `bin/agentflow.js` installs `tools/agentflow-build.js` → `.agentflow/build.js` on `init`/`install` (and `tools/install.py` matches), exposes `agentflow build <project> [--batch=N] [--ticket=T-...]`, and checks `.agentflow/build.js` in `doctor`.
- **AC3:** ✅ New command `src/commands/af-build.md` (mirrored to `.agents/skills/af-build/SKILL.md` on install) and new skill `src/skills/clean-context-build-loop/SKILL.md` define the fresh-session loop and anti-context-pollution reading discipline.
- **AC4:** ✅ `src/commands/af-gate.md`, `src/commands/af-handoff.md`, `src/skills/session-handoff-resume/SKILL.md`, `src/init/workflow-map.md`, `src/init/CHEATSHEET.md`, `src/adapters/AGENTS.md` (<=60 lines), `AGENTS.md`, and `README.md` wire `/af-build` cleanly at the Planning → Implementation handoff.
- **AC5:** ✅ Verified `node bin/agentflow.js build` on both `ADM-Tool` and `evals/golden-project` + fresh `init` temp project; `tools/validate.py` passes cleanly.
- **Manifest:** bin/agentflow.js, tools/install.py, src/commands/af-gate.md, src/commands/af-handoff.md, src/skills/session-handoff-resume/SKILL.md, src/init/workflow-map.md, src/init/CHEATSHEET.md, src/adapters/AGENTS.md, AGENTS.md, README.md, .agentflow/**, tools/agentflow-build.js, src/commands/af-build.md, src/skills/clean-context-build-loop/SKILL.md, .agentflow/** | Approved: owner
- **Verification (command-output):** pass — All ACs pass:
- **Review (fresh-session):** approved — Fixed an escaped backtick bug in `renderBuildBrief` caught during `node --check`, re-ran syntax and end-to-end tests cleanly across `evals/golden-project` and a fresh scratch init, and verified `AGENTS.md` stays at 38 lines.

</details>

<!-- id: T-012-github-owner-identity | status: done | closed: 2026-11-25T17:40:35Z -->
<details><summary>T-012-github-owner-identity: Use current GitHub username as project owner and replace generic "owner" in decision and confirmation records (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** —
- **AC1:** ✅ `bin/agentflow.js` and `tools/install.py` detect the current GitHub username (`gh api user -q .login` -> `git config github.user` -> git `origin` owner -> `git config user.name` -> OS user) and populate `owner:`, `approvers:`, `reviewers:`, and `name:` in `.agentflow/project.md` on install/init.
- **AC2:** ✅ `bin/agentflow.js doctor` verifies `owner` is populated (no `<owner-name>` placeholder).
- **AC3:** ✅ `src/templates/decision.md`, `src/templates/approval.md`, and commands (`af-start.md`, `af-decide.md`, `af-confirm-understanding.md`, `af-gate.md`, `af-accept.md`, `af-glossary.md`, `af-edit-plan.md`, `af-approvals.md`) explicitly forbid writing literal `"owner"` or `"<owner-name>"` in decision/confirmation/approval records and require using the GitHub username from `project.md`.
- **AC4:** ✅ `tools/agentflow-loop.js`, `tools/agentflow-build.js`, `tools/agentflow-report.js`, and `.agentflow/project.md` use the resolved GitHub username cleanly.
- **AC5:** ✅ Verified on fresh scratch `init` + `doctor` + `validate.py` passing exit 0.
- **Manifest:** bin/agentflow.js, tools/install.py, tools/agentflow-loop.js, tools/agentflow-build.js, tools/agentflow-report.js, src/templates/decision.md, src/templates/approval.md, src/commands/af-start.md, src/commands/af-decide.md, src/commands/af-confirm-understanding.md, src/commands/af-gate.md, src/commands/af-accept.md, src/commands/af-glossary.md, src/commands/af-edit-plan.md, src/commands/af-approvals.md, .agentflow/**, .agentflow/** | Approved: GurunathJadhav
- **Verification (command-output):** pass — All ACs pass:
- **Review (fresh-session):** approved — Verified GitHub username resolution chain (origin remote → git github.user → gh hosts.yml → gh api → noreply email → git user.name → OS user), template/command enforcement against generic `"owner"`, and loop/report/build updates.

</details>

<!-- id: T-013-python-automation-scripts | status: done | closed: 2026-11-25T17:46:32Z -->
<details><summary>T-013-python-automation-scripts: Add Python automation scripts for record/plan/test creation, verification execution, and gate checks (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** —
- **AC1:** ✅ `tools/scripts/af_records.py` generates valid Crockford-base32 IDs, compact UTC timestamps, and compliant records + events for `ticket`, `plan` (manifest), `start` (baseline + unlock), `req`, `question`, `decision`, `approval`, and `state-rebuild` using GitHub owner from `project.md` (single or JSON batch mode).
- **AC2:** ✅ `tools/scripts/af_test_runner.py` scaffolds test files from ticket acceptance criteria (`scaffold`) and runs commands with trimmed output saved to `.agentflow/evidence/` + `.agentflow/verifications/V-*.md` (`verify`).
- **AC3:** ✅ `tools/scripts/af_gate_runner.py` checks phase gates (`check-gate`), advances gates with GitHub user approval + `build.js` handoff (`advance-gate`), and closes tickets with `report.js` + `build.js` refresh (`close-ticket`).
- **AC4:** ✅ New skill `src/skills/python-script-automation/SKILL.md` created; `bin/agentflow.js` and `tools/install.py` copy `tools/scripts/*.py` into `.agentflow/scripts/`; `af-ticket.md`, `af-edit-plan.md`, `af-verify.md`, `af-gate.md`, `af-done.md`, `AGENTS.md`, and `README.md` reference the scripts.
- **AC5:** ✅ Verified running all 3 Python scripts end-to-end inside an isolated scratch project, and `tools/validate.py` passes exit 0 on both generated scratch records and repo.
- **Manifest:** bin/agentflow.js, tools/install.py, src/commands/af-ticket.md, src/commands/af-edit-plan.md, src/commands/af-verify.md, src/commands/af-gate.md, src/commands/af-done.md, src/adapters/AGENTS.md, AGENTS.md, README.md, .agentflow/**, tools/scripts/af_records.py, tools/scripts/af_test_runner.py, tools/scripts/af_gate_runner.py, src/skills/python-script-automation/SKILL.md, .agentflow/** | Approved: GurunathJadhav
- **Verification (command-output):** pass — All ACs pass:
- **Review (fresh-session):** approved — Verified zero-dependency Python 3 stdlib scripts (`af_records.py`, `af_test_runner.py`, `af_gate_runner.py`), Crockford base32 compliance, GitHub owner identity propagation, live end-to-end ticket lifecycle execution, and `validate.py` exit 0.

</details>

<!-- id: T-014-full-python-cli-automation | status: done | closed: 2026-11-25T17:59:54Z -->
<details><summary>T-014-full-python-cli-automation: Add full Python automation for env-probe, coverage, diff-check, next router, live smoke, commit, batch req, and git hooks (approved, 2026-11-25)</summary>

- **Lane:** standard | **Priority:** must | **Size:** M | **Actual:** 25m, ~18k (approximate)
- **AC1:** ✅ `af_records.py` adds `env-probe` (writes `environment/runtime.md`, `environment.md`, event) and `req --batch-stdin` (batch create requirements).
- **AC2:** ✅ `af_test_runner.py` adds `diff-check` (checks `git diff` vs active manifest + scans for secrets/`debugger`/`pdb`, writes `V-*-diff-check.md` + `evidence/`) and `smoke` (optional `--start`, HTTP `--url` probe, optional Playwright console error check, clean process teardown, writes `V-*-smoke.md` + `evidence/`).
- **AC3:** ✅ `af_gate_runner.py` adds `coverage` (audits REQ↔Ticket coverage, writes `traceability.md`, logs `coverage-verified`), `next` (deterministic next-command router without loading 29KB `workflow-map.md`), and `commit` (stages & commits `[T-xxxx] ...` cleanly with optional `--branch`).
- **AC4:** ✅ `bin/agentflow.js` and `tools/install.py` install `tools/hooks/pre-commit` and `commit-msg` into `.git/hooks/` non-destructively (with `--no-hooks` opt-out); `src/skills/python-script-automation/SKILL.md`, `af-env.md`, `af-coverage.md`, `af-diff-check.md`, `af-next.md`, and `README.md` are updated cleanly.
- **AC5:** ✅ Verified all new subcommands + git hooks + live smoke test + `tools/validate.py` passing exit 0.
- **Manifest:** tools/scripts/af_records.py, tools/scripts/af_test_runner.py, tools/scripts/af_gate_runner.py, bin/agentflow.js, tools/install.py, src/skills/python-script-automation/SKILL.md, src/commands/af-env.md, src/commands/af-coverage.md, src/commands/af-diff-check.md, src/commands/af-next.md, README.md, .agentflow/**, .agentflow/** | Approved: GurunathJadhav
- **Verification (command-output):** pass — All ACs pass:
- **Review (fresh-session):** approved — Verified all new Python automation subcommands (`env-probe`, `req --batch-stdin`, `coverage`, `next`, `diff-check`, `smoke`, `commit`) end-to-end in `task-943`, confirmed opt-in `--hooks` behavior prevents Windows sandbox MSYS2 hook crashes while preserving native Python pre-commit checks in `af_gate_runner.py commit`, and verified clean `validate.py` compliance.

</details>

