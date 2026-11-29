# Active Work

<!-- Plain-English sequential IDs. Active & ready tickets live here with inline manifest, approval, verification, and review. -->

## In Progress
*(none)*

## Ready (Backlog)

<!-- id: T-001-eval-runs | status: ready | ts: 2026-11-16T18:26:10Z -->
### T-001-eval-runs: Run the eval suite with real agents and report pass rates
- **Lane:** standard | **Priority:** must | **Size:** M | **Req:** REQ-001-eval-runs
- **Story:** As a framework owner, I want the eval suite executed against real agents, so that enforcement claims are evidence-based rather than aspirational.
- AC1: ⬜ Given the scenario files in evals/scenarios/, when each is run ≥3 times per agent, then a dated pass-rate report exists with grader identity recorded.
- AC2: ⬜ Given at least two agents are tested including one weaker model, then results are reported per agent and model size.
- AC3: ⬜ Given a Tier 0 chat-only flow is tested, then its results appear in the same report.
- AC4: ⬜ Given a weak model fails to follow a rule, then the failing rule is flagged for simplification (shorter skill, more examples) rather than more text.
- AC5: ⬜ Given the golden project walkthrough, then it completes using only recommended commands.

<!-- id: T-002-compat-matrix | status: ready | ts: 2026-11-16T18:26:11Z -->
### T-002-compat-matrix: Fill the dated compatibility matrix from verified runs
- **Lane:** standard | **Priority:** should | **Size:** S | **Req:** REQ-002-compat-matrix
- **Story:** As a framework user, I want a compatibility matrix with verified/unverified cells, so that I know which features actually work in my agent before relying on them.
- AC1: ⬜ Given eval runs are complete, then every agent×feature cell is marked verified (with date and evidence ref) or unverified.
- AC2: ⬜ Given any unverified cell, then no doc claims that feature works for that agent.

