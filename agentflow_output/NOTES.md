# Project Knowledge

## Requirements

<!-- id: REQ-001-eval-runs | priority: must | status: in-progress | ts: 2026-11-16T18:26:00Z -->
- **REQ-001-eval-runs:** The eval suite (bad-behaviour scenarios, guidance fixtures, golden project) must be run with real agents — at least 3 runs per scenario per agent, at least two agents including one weaker model, plus one Tier 0 chat-only flow — and pass rates reported honestly.

<!-- id: REQ-002-compat-matrix | priority: should | status: baselined | ts: 2026-11-16T18:26:01Z -->
- **REQ-002-compat-matrix:** A dated compatibility matrix (agent and model size × feature: auto-loads skills, honours hooks, slash commands, pre-edit hooks, permission options, MCP) where every cell is marked verified or unverified, filled from real eval runs.

<!-- id: REQ-003-licence-decision | priority: must | status: baselined | ts: 2026-11-16T18:26:02Z -->
- **REQ-003-licence-decision:** The framework states a licence (owner's decision, recorded as a decision record), keeps the changelog current, and records attribution where inspired by others. No copied third-party text.

## Decisions

<!-- id: D-001-licence-mit | type: two-way | status: approved | approved_by: GurunathJadhav | ts: 2026-11-17T15:45:00Z -->
- **D-001-licence-mit: Publish Agentflow under the MIT licence** — Approved by `GurunathJadhav`.

## Environment

<!-- id: ENV-001-claude-code | label: verified | ts: 2026-11-17T15:47:10Z -->
- **ENV-001-claude-code:** claude-code-agent-md-format = Claude Code reads CLAUDE.md (./CLAUDE.md or ./.claude/CLAUDE.md) and, when both CLAUDE.md and AGENTS.md exist, reads only CLAUDE.md by default; CLAUDE.md must import AGENTS.md via @AGENTS.md. Direct AGENTS.md reading requires v2.1.277+.

<!-- id: ENV-002-opencode | label: verified | ts: 2026-11-17T15:47:11Z -->
- **ENV-002-opencode:** opencode-agents-md-format = OpenCode reads AGENTS.md in the project root (wins over CLAUDE.md); extra instruction files via opencode.json instructions field (globs supported); Claude Code fallbacks honours .claude/CLAUDE.md and .claude/skills unless OPENCODE_DISABLE_CLAUDE_CODE=1.

<!-- id: ENV-003-cursor | label: verified | ts: 2026-11-17T15:47:12Z -->
- **ENV-003-cursor:** cursor-rules-format = Cursor reads AGENTS.md natively (project root and nested subdirectories). .cursor/rules/*.mdc requires frontmatter (description/globs/alwaysApply); plain .md files in .cursor/rules are ignored.

<!-- id: ENV-004-antigravity | label: verified | ts: 2026-11-17T15:47:13Z -->
- **ENV-004-antigravity:** antigravity-rules-format = Antigravity loads AGENTS.md/GEMINI.md from workspace and parent folders up to repo root (always-on, no frontmatter). Optional modular rules in .agents/rules/*.md require trigger frontmatter (always_on|model_decision|glob|manual); 24 KB per-file limit.

<!-- id: ENV-005-generic-agents | label: verified | ts: 2026-11-17T15:49:00Z -->
- **ENV-005-generic-agents:** codex-windsurf-devin-cline-copilot-agents-md = All four read AGENTS.md natively. Codex: global ~/.codex/AGENTS.md + project walk-down, 32 KiB cap, AGENTS.override.md wins. Windsurf=Devin Desktop: AGENTS.md/AGENTS.local.md always-on, .devin/rules/*.md with trigger frontmatter, legacy .windsurfrules imported. Cline: project AGENTS.md + ~/.agents/AGENTS.md, optional .clinerules/ with paths frontmatter. Copilot: AGENTS.md anywhere in repo (nearest wins), .github/copilot-instructions.md repo-wide, .github/instructions/*.instructions.md path-specific with applyTo.

## Questions & Answers

<!-- id: Q-001-licence | blocking: true | status: answered | ts: 2026-11-16T18:26:22Z -->
- **Q-001-licence:** "MIT (Recommended)" — owner, 2026-11-17, via structured approval (recorded verbatim in approval `A-k1m3-licence-fixture.md`: *"Permissive; allows bundling Agentflow into any project, matches the template-pack distribution model. Recommended default in Q-n7p8."*) (answer event: `events/20261117T154632Z-none-question-answered-E-p7q8-q-n7p8-licence-answer.md`)

## Lessons

<!-- id: L-001-event-names | category: mistake | ts: 2026-11-16T18:26:20Z -->
- **L-001-event-names:** Event filenames with hyphenated ids are ambiguous for naive parsers

<!-- id: L-002-full-validator | category: mistake | ts: 2026-11-17T19:11:00Z -->
- **L-002-full-validator:** Never commit on filtered validator output; done-gate needs a linked approval record

## Blockers

<!-- id: B-001-licence | status: resolved | ts: 2026-11-16T18:26:21Z -->
- **B-001-licence:** licence (resolved)

## Risks
*(none active)*

## Waivers
*(none active)*

## Spikes
*(none active)*
