# Review History — Auto-generated from PR Comments

Last generated: 2026-06-08
Most recent scan: 30 PRs (#93–#125); 5 had `## Code Review` comments (#104, #117, #119, #122, #124).
Cumulative analysis window: 100 merged PRs (27 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 70 | PR #122 | #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 49 | PR #119 | #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim that overstates parity, glob that replicates the miss the PR was meant to prevent, illustrative regex that doesn't cover the shapes it lists, untraceable quantitative claims, undocumented scope expansion, implementation gap vs. claimed scenario closure, imprecise inline comment misleading future maintainers) | 45 | PR #124 | #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events) | 41 | PR #117 | #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`, unanchored startswith selector matching too broadly) | 33 | PR #124 | #124, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (`<pr-conversation>`, `<codex-findings>`) | 12 | PR #41 | #41, #40, #28, #23 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors) | 12 | PR #119 | #119, #40, #39, #38, #30, #28, #20, #14 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` | 9 | PR #119 | #119, #74, #51, #40, #39, #14 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors | 7 | PR #40 | #40, #39, #22 |
| Two-phase API loops with redundant fetches / re-implemented shared regex | 6 | PR #51 | #51, #40, #28, #23, #11 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion) | 6 | PR #119 | #119, #117, #40, #39 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 5 | PR #39 | #39, #38, #36, #14 |
| Missing HTTP status / response validation before parsing | 5 | PR #23 | #23, #14, #11 |
| Token-bearing wiki URL leaks through subprocess error paths | 4 | PR #39 | #39, #23 |
| Imports / module-level side effects (inline imports, atexit/signal at import time, unused imports, shadowed names) | 4 | PR #40 | #40, #39, #14 |
| Bash precedence / quoting / empty-subshell guard in shell chains | 4 | PR #70 | #70, #40, #30, #22 |
| CI workflow permissions / `persist-credentials` / concurrency / `cancel-in-progress` verdict-mid-flight | 3 | PR #51 | #51, #36 |
| Tool/permission minimality violation (agent declares unused tools, sandbox-bypass subprocess inherits full env) | 3 | PR #41 | #41, #14 |
| Coordinator session protocol: dispatch contract, placeholder substitution, wiki push rebase retry | 4 | PR #41 | #41 |
| Per-session timeout vs GHA cap budget mismatch | 3 | PR #117 | #117, #41 |
| Resource leak (orphan subprocess, unclosed client, in-progress sessions on shutdown) | 2 | PR #27 | #27, #23 |
| Producer/consumer ordering coupling enforced by docstring rather than structure | 2 | PR #40 | #40 |
| Unguarded flag combination | 2 | PR #33 | #33, #30 |
| Prompt structural / verdict-classification nesting | 1 | PR #70 | #70 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 127 | #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `plugins/air/commands/review.md` | 40 | #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 8 | #70, #40 |
| `managed/setup.py` | 23 | #74, #41, #23, #20, #14 |
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 16 | #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 21 | #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 25 | #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 9 | #104, #51 |
| `docs/legacy/cost-optimization-plan.md` | 4 | #41 |
| `CLAUDE.md` | 17 | #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `README.md` | 14 | #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 12 | #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/README.md` | 14 | #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `.air-meta.json` | 8 | #39 |
| `managed/api.py` | 8 | #41, #28, #23, #20, #14 |
| `plugins/air/.claude-plugin/plugin.json` | 7 | #36, #23, #22, #21, #20 |
| `plugins/air/lib/wiki_git.py` | 7 | #39 |
| `plugins/air/lib/pr_conversation.py` | 12 | #40 |
| `plugins/air/lib/tests/test_pr_conversation.py` | 5 | #40 |
| `plugins/air/agents/coordinator.md` | 9 | #124, #41 |
| `managed/prompts/learn-orchestrator.md` | 2 | #124 |
| `plugins/air/agents/security-auditor.md` | 2 | #124 |
| `plugins/air/commands/platform-gitlab.md` | 5 | #40 |
| `managed/config.json` | 6 | #14 |
| `.air-checks.sh` | 7 | #40, #39, #22 |
| `plugins/air/hooks/pre-commit-drift.py` | 6 | #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 6 | #36, #34, #23, #22 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 372 | 12 | 0 | 27 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #124 | 2026-06-08 | feat(prompts): safe cost/quality fixes from the 06-07 review audit | VorobiovD | 7 | 0 | 1 |
| #122 | 2026-06-07 | feat(ci): auth preflight — fail $0 on a missing/expired/no-access review token | VorobiovD | 2 | 0 | 1 |
| #119 | 2026-06-05 | feat(managed): deterministic store→wiki mirror render | VorobiovD | 11 | 0 | 2 |
| #117 | 2026-06-05 | feat(managed): opt-in single-agent solo review mode (AIR_REVIEW_MODE) | VorobiovD | 7 | 1 | 2 |
| #104 | 2026-06-03 | docs: correct Outcomes (grader loop, not telemetry) + storage sizing | VorobiovD | 4 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / release / fix / docs passes that bypassed review): #125, #123, #121, #120, #118, #116, #115, #114, #113, #112, #111, #110, #109, #108, #107, #106, #105, #103, #102, #101, #100, #99, #98, #97, #93.

**Open PR with review comment (not yet merged):** #126 ("feat(managed): promote fast-path — re-review sibling promotes instead of full re-read") — 9 findings, 0 blockers; will enter timeline after merge.

Gap window (PRs #74–#91, merged between old scan window and current window): #74 had 1 code review (5 findings, 0 blockers; findings captured in cumulative tables above). PRs #75–#91 bypassed review. Note: PRs #80, #81, #86, #90, #92 appear in REVIEW.md author-pattern refs but have no `## Code Review` comments — those refs appear to have been written by the coordinator during a prior learn pass without a corresponding posted review; treated as non-reviewed for history purposes.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters:

**PR #124 attribution:** Merged 2026-06-08. Review comment from air-machine (7 findings, 0 blockers). Key findings:
- Finding about `startswith("## Code Review")` selector matching too broadly (LOW) → "Hardcoded counts / pinned strings / shared regex" (frequency table +1)
- Finding about imprecise `# skip PRs with no review` comment in `learn-orchestrator.md` (LOW) → "Aspirational / inaccurate prose" (already in REVIEW.md refs from prior pass when PR was open)
- Findings about jq splice (NIT, downgraded from medium) and coordinator.md Part A run-on (NIT) — below pattern-tracking threshold
- 2 pre-existing issues (security-auditor churn, coordinator underspecification) — not counted for author pattern

**Clean-PR counter corrections (this pass):**
- `Flow routing gaps and symmetric-branch drift`: PR #124 reviewed, no flow-routing finding → counter advances from 1 to 2. REVIEW.md updated.
- `Fragile inline enumerations and hardcoded counts in prompts`: PR #124 reviewed, no hardcoded-count finding → counter advances from 8 to 9; still declining (archive threshold: 10). REVIEW.md updated.
- `Stale documentation references and metadata drift`: PR #124 reviewed, no doc-drift finding (finding 3 classified as aspirational prose, not metadata drift) → counter advances from 2 to 3. REVIEW.md updated.
- `Self-review author mismatch` (archived): counter advances from 30 to 31. REVIEW.md updated.
- `Aspirational comments and inaccurate-claim prose`: PR #124 had finding (imprecise comment) → clean counter remains 0. REVIEW.md refs already included #124 from prior pass when PR was open.

**Blocker count:** No new blockers in #124. Lifetime total: 12 (unchanged).

**PR #125 note:** chore/release PR (v1.24.0 bump) — no review comment. Counted as bypassed.

**PR #126 note:** PR #126 ("feat(managed): promote fast-path") has a Code Review comment (9 findings, 0 blockers, 2 medium). PR is open (not merged). The coordinator already added findings to REVIEW.md's "Aspirational comments" refs (#126 entry) in a prior pass. Will be included in merged-PR history after merge.
