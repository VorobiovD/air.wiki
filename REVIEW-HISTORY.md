# Review History — Auto-generated from PR Comments

Last generated: 2026-06-11
Most recent scan: 30 PRs (#114–#147); 8 had `## Code Review` comments (#126, #130, #134, #136, #142, #143, #146, #147).
Cumulative analysis window: ~118 merged PRs (35 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 82 | PR #147 | #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 59 | PR #146 | #146, #143, #136, #130, #126, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim, glob that replicates the miss, illustrative regex not covering listed shapes, untraceable quantitative claims, undocumented scope expansion, implementation gap vs. claimed scenario closure, imprecise inline comment misleading future maintainers) | 58 | PR #147 | #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp) | 45 | PR #147 | #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`, unanchored startswith selector, magic-number threshold literals) | 37 | PR #146 | #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested) | 12 | PR #147 | #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path) | 16 | PR #143 | #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 9 | PR #146 | #146, #134, #126, #51, #40, #28, #23, #11 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector | 13 | PR #126 | #126, #41, #40, #28, #23 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` | 11 | PR #147 | #147, #134, #119, #74, #51, #40, #39, #14 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors | 7 | PR #40 | #40, #39, #22 |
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
| Producer/consumer ordering coupling enforced by docstring rather than structure | 3 | PR #126 | #126, #40 |
| Unguarded flag combination | 2 | PR #33 | #33, #30 |
| Prompt structural / verdict-classification nesting | 1 | PR #70 | #70 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 153 | #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/test-precomp.py` | 3 | #147 |
| `managed/github_client.py` | 22 | #146, #143, #130 |
| `managed/verdict.py` | 14 | #143 |
| `managed/session_runner.py` | 7 | #143 |
| `managed/prompts.py` | 3 | #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `plugins/air/commands/review.md` | 44 | #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/agents/ui-copy-reviewer.md` | 8 | #136, #134, #130 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 8 | #70, #40 |
| `managed/setup.py` | 28 | #130, #74, #41, #23, #20, #14 |
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 22 | #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 29 | #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 9 | #104, #51 |
| `CLAUDE.md` | 18 | #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `README.md` | 17 | #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 14 | #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/README.md` | 18 | #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/api.py` | 8 | #41, #28, #23, #20, #14 |
| `plugins/air/.claude-plugin/plugin.json` | 7 | #36, #23, #22, #21, #20 |
| `plugins/air/lib/wiki_git.py` | 7 | #39 |
| `plugins/air/lib/pr_conversation.py` | 12 | #40 |
| `plugins/air/lib/tests/test_pr_conversation.py` | 5 | #40 |
| `plugins/air/agents/coordinator.md` | 9 | #124, #41 |
| `managed/prompts/learn-orchestrator.md` | 2 | #124 |
| `managed/test-promote-fastpath.py` | 3 | #126 |
| `managed/test-ui-scope.py` | 5 | #136, #134 |
| `managed/test-reliability.py` | 3 | #143 |
| `plugins/air/commands/platform-gitlab.md` | 5 | #40 |
| `.air-checks.sh` | 7 | #40, #39, #22 |
| `plugins/air/hooks/pre-commit-drift.py` | 6 | #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 6 | #36, #34, #23, #22 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 433 | 13 | 0 | 35 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #147 | 2026-06-10 | feat(managed): overlap codex with precomp + parallel blame/churn | VorobiovD | 11 | 1 | 3 |
| #146 | 2026-06-10 | feat(managed): diff hygiene, conversation tail-cap, codex skip on tiny deltas | VorobiovD | 9 | 0 | 3 |
| #143 | 2026-06-10 | fix(managed): GitHub I/O discipline, fence-aware extraction, verdict backfill | VorobiovD | 8 | 0 | 2 |
| #142 | 2026-06-09 | refactor(managed): split review.py into github_client / verdict / session_runner / prompts | VorobiovD | 5 | 0 | 1 |
| #136 | 2026-06-08 | fix(agents): ui-copy gate no longer treats internal docs/ as user-facing | VorobiovD | 4 | 0 | 1 |
| #134 | 2026-06-08 | feat(agents): extend ui-copy reviewer to CLI/TUI copy (PROJECT-PROFILE opt-in) | VorobiovD | 5 | 0 | 1 |
| #130 | 2026-06-08 | feat(agents): UI / business-audience copy reviewer (air-ui-copy-reviewer) | VorobiovD | 10 | 0 | 2 |
| #126 | 2026-06-08 | feat(managed): promote fast-path — re-review sibling promotes instead of full re-read | VorobiovD | 9 | 0 | 3 |
| #124 | 2026-06-08 | feat(prompts): safe cost/quality fixes from the 06-07 review audit | VorobiovD | 7 | 0 | 1 |
| #122 | 2026-06-07 | feat(ci): auth preflight — fail $0 on a missing/expired/no-access review token | VorobiovD | 2 | 0 | 1 |
| #119 | 2026-06-05 | feat(managed): deterministic store→wiki mirror render | VorobiovD | 11 | 0 | 2 |
| #117 | 2026-06-05 | feat(managed): opt-in single-agent solo review mode (AIR_REVIEW_MODE) | VorobiovD | 7 | 1 | 2 |
| #104 | 2026-06-03 | docs: correct Outcomes (grader loop, not telemetry) + storage sizing | VorobiovD | 4 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review): #144, #141, #140, #139, #138, #137, #135, #132, #129, #128, #127, #125, #123, #121, #120, #118, #116, #114.

**Open PRs with review comments (not yet merged):**
- **#149** ("fix(managed): A/B-surfaced fixes — watchdog attribution, capped-overlap guard, UI fail-open") — 3 findings, 0 blockers: 1 medium (UI fail-open guard applied to dead `_diff_touches_ui` helper; production inline dispatch in `run_review` unaffected), 1 low (residual cap gap + inaccurate test comment overstating precomp path reliability), 1 low (stale dispatch comment + README omission). Will enter timeline after merge.
- **#148** ("feat(managed): multiagent workspace-handoff behind AIR_MULTIAGENT") — 9 findings, 1 blocker (heredoc delimiter collision in TURN 0 bash template allows shell injection via PR content containing a bare `AIR_CTX_EOF` line). Additional: 2 medium (TURN 0 idle races drain-loop terminal condition; solo+MA creates `air-coordinator-ma` unconditionally ignoring `AIR_REVIEW_MODE`), 5 low/nit. Will enter timeline after merge.

Note: #133 is a synthetic test fixture ("DO NOT MERGE") — not a real PR, excluded from all counts.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters:

**New PRs since last scan (#147):**

- **#147** — 11 findings, 1 blocker. Findings map to: async lifecycle (+3: codex `create_task` lazy start / loop never yielded — blocker; event loop still blocked by sync SDK calls post-precomp; codex wall-clock budget not enforced during overlap window), aspirational prose (+3: aspirational overlap comments + false `overlapped` metric log line; aspirational comments claiming non-existent overlap scope; `_start_codex_task` docstring universal Python 3.12+ claim), stale documentation (+2: module docstring "runs sequentially BEFORE" stale; `managed/README.md` "sequential before the coordinator" stale), test coverage (+1: S1 async overlap has zero test coverage), dead code/nit (+1: redundant `import review` — disputed, load-bearing for monkeypatching, confirmed correct). Iterations: 3 (initial review + 2 re-reviews). Blocker resolved via `_start_codex_task` with `await asyncio.sleep(0)` + `asyncio.to_thread` for precomp and store I/O.

**Blocker count:** 1 new blocker in #147 (codex non-overlap, resolved before merge). Lifetime total: 13.

**Clean-PR counter corrections (this pass):**
- `Aspirational comments and inaccurate-claim prose`: findings in #147 → clean counter remains 0.
- `Flow routing gaps and symmetric-branch drift`: no flow-routing finding in #147; finding in open #149 → counter remains 0 (coordinator updated REVIEW.md with #149 finding; counter correctly reflects current state).
- `Stale documentation references and metadata drift`: findings in #147 → clean counter remains 0.
- `Fragile inline enumerations and hardcoded counts in prompts` (archived): no hardcoded-count-in-prompt finding in #147 → counter advances from 17 to **18 clean**. REVIEW.md updated.
- `Self-review author mismatch` (archived): no finding in #147 → counter advances from 39 to **40 clean**. REVIEW.md updated.

**Open-PR pre-capture (this pass):** REVIEW.md author-pattern counters updated with pre-merge findings from open PRs #148 and #149 (standard practice — patterns are tracked on review, not on merge). Aspirational bumped to 45x (+#147×2 for initial and re-review NEW-2, +#148, +#149); Stale doc bumped to 53x (+#147 for README wording, +#148 for architecture.md, +#149 for dispatch comment/README); Flow routing bumped to 44x (+#148 for solo+MA condition gap). Common Findings: heredoc delimiter collision note added to "Untrusted input" pattern from PR #148 blocker #1.
