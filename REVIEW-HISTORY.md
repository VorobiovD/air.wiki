# Review History — Auto-generated from PR Comments

Last generated: 2026-05-22
Most recent scan: 30 PRs (#41–#73); 1 had new `## Code Review` comments since last run on 2026-05-14 (PR #70, 3 review iterations).
Cumulative analysis window: 51 merged PRs (21 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 67 | PR #70 | #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 41 | PR #70 | #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events) | 40 | PR #41 | #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`) | 32 | PR #51 | #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim that overstates parity, glob that replicates the miss the PR was meant to prevent, illustrative regex that doesn't cover the shapes it lists, hardcoded ordinal prefix that drifts on reorg) | 35 | PR #70 | #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors) | 11 | PR #40 | #40, #39, #38, #30, #28, #20, #14 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (`<pr-conversation>`, `<codex-findings>`) | 12 | PR #41 | #41, #40, #28, #23 |
| Two-phase API loops with redundant fetches / re-implemented shared regex (pagination duplication, re-paginating same endpoint, inline pat re-defining `_PRIOR_STATUS_RE`) | 6 | PR #51 | #51, #40, #28, #23, #11 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors | 7 | PR #40 | #40, #39, #22 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` | 7 | PR #51 | #51, #40, #39, #14 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 5 | PR #39 | #39, #38, #36, #14 |
| Missing HTTP status / response validation before parsing | 5 | PR #23 | #23, #14, #11 |
| Token-bearing wiki URL leaks through subprocess error paths | 4 | PR #39 | #39, #23 |
| Producer/consumer ordering coupling enforced by docstring rather than structure | 2 | PR #40 | #40 |
| Imports / module-level side effects (inline imports, atexit/signal at import time, unused imports, shadowed names) | 4 | PR #40 | #40, #39, #14 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion) | 4 | PR #40 | #40, #39 |
| Unguarded flag combination | 2 | PR #33 | #33, #30 |
| Bash precedence / quoting / empty-subshell guard in shell chains (unquoted `$VAR`, double-quoted regex placeholder) | 4 | PR #70 | #70, #40, #30, #22 |
| Resource leak (orphan subprocess, unclosed client, in-progress sessions on shutdown) | 2 | PR #27 | #27, #23 |
| CI workflow permissions / `persist-credentials` / concurrency / `cancel-in-progress` verdict-mid-flight | 3 | PR #51 | #51, #36 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Tool/permission minimality violation (agent declares unused tools, sandbox-bypass subprocess inherits full env) | 3 | PR #41 | #41, #14 |
| Coordinator session protocol: dispatch contract, placeholder substitution, wiki push rebase retry | 4 | PR #41 | #41 |
| Per-session timeout vs GHA cap budget mismatch | 2 | PR #41 | #41 |
| Prompt structural / verdict-classification nesting (sub-clause exits to a peer verdict) | 1 | PR #70 | #70 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 122 | #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `plugins/air/commands/review.md` | 40 | #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 8 | #70, #40 |
| `managed/setup.py` | 22 | #41, #23, #20, #14 |
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 16 | #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 19 | #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 25 | #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 5 | #51 |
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
| `plugins/air/agents/coordinator.md` | 8 | #41 |
| `plugins/air/commands/platform-gitlab.md` | 5 | #40 |
| `managed/config.json` | 6 | #14 |
| `.air-checks.sh` | 7 | #40, #39, #22 |
| `plugins/air/hooks/pre-commit-drift.py` | 6 | #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 6 | #36, #34, #23, #22 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 332 | 11 | 0 | 21 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #70 | 2026-05-14 | feat(prompts+respond): exposure escalation + CLAUDE.md gotcha grep + paired-doc drift + gate-output symmetry + category-symmetric respond gate | VorobiovD | 15 | 0 | 3 |
| #51 | 2026-05-05 | feat: blocker-only re-review gate + carry-forward suppression + workflow concurrency | VorobiovD | 11 | 0 | 1 |
| #41 | 2026-04-28 | feat: migrate managed reviews to multi-agent coordinator (5 sessions → 1) | VorobiovD | 19 | 0 | 3 |
| #40 | 2026-04-25 | feat: give reviewers current PR conversation context | VorobiovD | 53 | 0 | 8 |
| #39 | 2026-04-24 | feat: wiki-backed shared /air:learn counter | VorobiovD | 30 | 3 | 4 |
| #38 | 2026-04-24 | feat: add Codex as a 5th managed-review specialist (opt-in) | VorobiovD | 11 | 0 | 1 |
| #36 | 2026-04-24 | feat: automate releases with release-please | VorobiovD | 10 | 0 | 2 |
| #34 | 2026-04-24 | chore: bump to v1.8.0 | VorobiovD | 4 | 0 | 1 |
| #33 | 2026-04-24 | fix: address 9 findings from PR #30's post-merge review | VorobiovD | 4 | 0 | 2 |
| #30 | 2026-04-24 | feat: allow opt-in review of closed/merged PRs | VorobiovD | 9 | 0 | 1 |
| #28 | 2026-04-24 | feat: auto-detect re-review mode + skip-if-unchanged gating | VorobiovD | 20 | 3 | 2 |
| #27 | 2026-04-23 | fix: interrupt orphan sessions on driver shutdown | VorobiovD | 31 | 0 | 4 |
| #23 | 2026-04-23 | refactor: client-side orchestrator for managed reviews (v1.7.0) | VorobiovD | 20 | 3 | 1 |
| #22 | 2026-04-23 | feat: pre-commit drift-check hook (v1.6.0) | VorobiovD | 14 | 0 | 1 |
| #21 | 2026-04-23 | fix: session-scoped /tmp to prevent parallel-run collisions (v1.5.1) | VorobiovD | 10 | 2 | 1 |
| #20 | 2026-04-23 | perf: model tiering + prompt-cache discipline (v1.5.0) | VorobiovD | 14 | 0 | 1 |
| #18 | 2026-04-23 | feat: 10 improvements from real-world usage feedback | VorobiovD | 6 | 0 | 1 |
| #14 | 2026-04-11 | feat: Managed Agent for automated PR reviews | VorobiovD | 35 | 0 | 5 |
| #12 | 2026-04-09 | feat: expand agent checklists — reuse, quality, efficiency | VorobiovD | 7 | 0 | 1 |
| #11 | 2026-04-09 | feat: author pattern lifecycle + review pipeline fixes | VorobiovD | 7 | 0 | 1 |
| #8 | 2026-04-09 | feat: add GitLab support (dual-platform) | VorobiovD | 2 | 0 | 2 |

PRs in the analysis window with **no review comments** (chore / version-bump / fix / docs passes that bypassed review): #73, #72, #69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #50, #49, #48, #47, #46, #45, #44, #43, #42, #37, #35, #32, #31, #29, #26, #24, #19, #17, #16, #15, #13, #10, #9. Excluded from author totals. (PR #71 was closed unmerged.)

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters:
- VorobiovD's most recent reviewed PR (#70) added findings to all four active author patterns: "Aspirational comments and inaccurate-claim prose" (+4 → 18x), "Flow routing gaps and symmetric-branch drift" (+2 → 24x), "Stale documentation references and metadata drift" (+3 → 37x). "Fragile inline enumerations and hardcoded counts in prompts" picked up no new occurrences (no specialist-count / threshold-literal regressions on #70; remains 6x). Clean-PR streak remains 0 across all four. Consistent.
- `Self-review author mismatch` remains archived (29 clean PRs since first occurrence, no recurrence).
- Post-#70 PRs (#71-#73) were release / docs / single-fix passes; #71 closed without merge; #72 is the release-please release commit; #73 is the roadmap consolidation doc PR. None solicited a `## Code Review` comment. They do not count toward the clean-PR streak under the author-pattern lifecycle, which scopes "clean" to *reviewed* PRs. The "last 0 PRs: 0 clean" counter on every active pattern remains correct: zero reviewed PRs have landed since the finding-producing PR (#70).
