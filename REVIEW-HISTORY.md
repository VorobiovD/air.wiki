# Review History — Auto-generated from PR Comments

Last generated: 2026-06-23
Most recent scan: 30 PRs (#159–#189); 2 had `## Code Review` comments (#187, #189).
Cumulative analysis window: ~132 merged PRs (46 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 95 | PR #187 | #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 71 | PR #187 | #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #126, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim, glob that replicates the miss, illustrative regex not covering listed shapes, untraceable quantitative claims, undocumented scope expansion, implementation gap vs. claimed scenario closure, imprecise inline comment misleading future maintainers) | 72 | PR #189 | #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp) | 50 | PR #189 | #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`, unanchored startswith selector, magic-number threshold literals, status-enum duplication across regex variants, duplicated module-level enumerations not imported from canonical source) | 45 | PR #187 | #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Headless sandbox git-path bypass (plain path arg, magic pathspec `:(glob)`/`:(icase)`, wildcard pathspec `*.key`/`.e??`, `--no-index` flag outside deny list, reversed fnmatch comparison direction, tool-output tag escape) | 8 | PR #187 | #187 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file) | 18 | PR #187 | #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 21 | PR #187 | #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag) | 17 | PR #187 | #187, #158, #148, #126, #41, #40, #28, #23 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 13 | PR #189 | #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` | 12 | PR #154 | #154, #152, #147, #134, #119, #74, #51, #40, #39, #14 |
| Token-bearing wiki URL leaks through subprocess error paths (CalledProcessError cmd list, TimeoutExpired __str__) | 5 | PR #189 | #189, #39, #23 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors | 7 | PR #40 | #40, #39, #22 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 5 | PR #39 | #39, #38, #36, #14 |
| Missing HTTP status / response validation before parsing | 5 | PR #23 | #23, #14, #11 |
| Imports / module-level side effects (inline imports, atexit/signal at import time, unused imports, shadowed names) | 4 | PR #40 | #40, #39, #14 |
| Bash precedence / quoting / empty-subshell guard in shell chains | 4 | PR #70 | #70, #40, #30, #22 |
| CI workflow permissions / `persist-credentials` / concurrency / `cancel-in-progress` verdict-mid-flight | 3 | PR #51 | #51, #36 |
| Tool/permission minimality violation (agent declares unused tools, sandbox-bypass subprocess inherits full env, unrestricted toolset on CLI solo agent) | 4 | PR #156 | #156, #41, #14 |
| Coordinator session protocol: dispatch contract, placeholder substitution, wiki push rebase retry | 4 | PR #41 | #41 |
| Per-session timeout vs GHA cap budget mismatch | 3 | PR #117 | #117, #41 |
| Resource leak (orphan subprocess, unclosed client, in-progress sessions on shutdown) | 2 | PR #27 | #27, #23 |
| Producer/consumer ordering coupling enforced by docstring rather than structure | 3 | PR #126 | #126, #40 |
| Unguarded flag combination | 4 | PR #156 | #156, #156, #33, #30 |
| Prompt structural / verdict-classification nesting | 1 | PR #70 | #70 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 165 | #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 34 | #189, #187 |
| `plugins/air/lib/tool_exec.py` | 18 | #187 |
| `plugins/air/lib/agent_loop.py` | 6 | #187, #189 |
| `managed/salvage_review.py` | 8 | #155 |
| `managed/session_runner.py` | 15 | #155, #154, #153, #152, #148, #143 |
| `managed/github_client.py` | 24 | #152, #146, #143, #130 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 5 | #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `plugins/air/commands/review.md` | 50 | #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/commands/review-solo.md` | 6 | #156 |
| `plugins/air/lib/solo_prompt.py` | 3 | #156 |
| `plugins/air/lib/verdict.py` | 5 | #158, #156 |
| `plugins/air/agents/ui-copy-reviewer.md` | 8 | #136, #134, #130 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 8 | #70, #40 |
| `managed/setup.py` | 33 | #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `managed/migrate_workspace_stores.py` | 5 | #152 |
| `managed/test-multiagent.py` | 6 | #152, #148 |
| `managed/test-headless.py` | 4 | #189, #187 |
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 25 | #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 34 | #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `CLAUDE.md` | 24 | #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `README.md` | 20 | #156, #150, #149, #148, #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 14 | #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/README.md` | 22 | #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/api.py` | 8 | #41, #28, #23, #20, #14 |
| `plugins/air/.claude-plugin/plugin.json` | 7 | #36, #23, #22, #21, #20 |
| `plugins/air/lib/wiki_git.py` | 7 | #39 |
| `plugins/air/lib/pr_conversation.py` | 12 | #40 |
| `plugins/air/lib/tests/test_pr_conversation.py` | 5 | #40 |
| `plugins/air/agents/coordinator.md` | 10 | #148, #124, #41 |
| `managed/prompts/learn-orchestrator.md` | 2 | #124 |
| `managed/test-promote-fastpath.py` | 3 | #126 |
| `managed/test-ui-scope.py` | 5 | #136, #134 |
| `managed/test-reliability.py` | 3 | #143 |
| `managed/test-precomp.py` | 4 | #155, #147 |
| `plugins/air/commands/platform-gitlab.md` | 5 | #40 |
| `.air-checks.sh` | 8 | #151, #40, #39, #22 |
| `plugins/air/hooks/pre-commit-drift.py` | 6 | #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 6 | #36, #34, #23, #22 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 542 | 23 | 0 | 46 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #189 | 2026-06-23 | feat(headless): feed precomp signals + learned patterns to headless reviews | VorobiovD | 9 | 0 | 2 |
| #187 | 2026-06-23 | feat(headless): experimental messages-api review mode (self-hosted loop, opt-in) | VorobiovD | 34 | 8 | 6 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #188, #186, #185, #184, #183, #182, #181, #180, #179, #178, #177, #176, #175, #174, #173, #172, #171, #170, #169, #168, #167, #166, #165, #164, #163, #162, #161, #160, #159.

**PRs reviewed since last scan (entered timeline this pass):**

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #189 | 2026-06-23 | feat(headless): feed precomp signals + learned patterns to headless reviews | VorobiovD | 9 | 0 | 2 |
| #187 | 2026-06-23 | feat(headless): experimental messages-api review mode (self-hosted loop, opt-in) | VorobiovD | 34 | 8 | 6 |

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#159–#189): Two PRs reviewed — #187 (34 findings, 8 blockers, 6 iterations) and #189 (9 findings, 0 blockers, 2 iterations). All other PRs in the window bypassed the `review_requested + air-machine` gate.

**Notable findings in current window's reviewed PRs:**

PR #187 (feat(headless): experimental messages-api review mode):
- 8 unique blockers across 6 review rounds: plain path-arg bypass of `_deny_glob_check` (round 1); TypeError crash from missing args in `submit_review_verdict` and `dismiss_stale_air_verdicts` (round 1); headless exits 0 on failure where all other branches `sys.exit(1)` explicitly (round 1); magic pathspec `:(glob)` / `:(icase)` bypass (round 2); wildcard pathspec `.e??` reversed fnmatch direction (round 3); `--no-index` flag not in `_GIT_DENY_FLAG_RE` (round 4); raw PR diff interpolated without `html.escape` into `<diff>` block (round 4); tool output not escaped against `</untrusted-tool-output>` tag injection (round 5).
- Medium: `MODEL_ALIASES` and `SPECIALISTS` list duplicated in `headless.py` instead of imported from canonical source; CLAUDE.md and PROJECT-PROFILE.md not updated for new files/mode; `agent_loop.run_agent` zero test coverage.
- Low: missing `asyncio.wait_for` on specialist gather; verifier tier hardcoded `"sonnet"` instead of derived; `_deny_glob_check` false-positives on ref names containing `*secret*`/`*credential*` substrings.

PR #189 (feat(headless): feed precomp signals + learned patterns to headless reviews):
- Medium: `subprocess.TimeoutExpired` leaks token-bearing wiki URL through broad `except Exception` handler — violates inline "NEVER print the URL" comment and `_redact` docstring guarantee.
- Low: PR-conversation gather missing `return_exceptions=True`; `fetch_bot_login`, precomp, and `stage_patterns` run sequentially when independent; N+1 store reads in `stage_patterns` (14 API calls when 8 suffice via `list_memories`).
- Nit/aspirational: CLAUDE.md "context parity" headline overstated scope (only P1 precomp+patterns delivered, not full parity).

**Blocker count:** 8 new blockers in PR #187 (all sandbox-escape or gate-bypass class). Lifetime total: 23 (prior: 15; PR #187 added 8). All 8 were resolved before merge across the 6 review rounds.

**Clean-PR counter status (current window):**
- Active patterns (Aspirational, Flow routing, Stale doc, Fragile enumerations): findings present in #187 and/or #189 for all → clean counters remain 0. `Fragile inline enumerations` was archived at 27 clean PRs; PR #187 (MODEL_ALIASES + SPECIALISTS duplication) reactivated it — counter: 9x, 0 clean, archive suffix removed.
- `Self-review author mismatch` (archived): no finding in #187 or #189 → advances from **49 clean** to **51 clean**. REVIEW.md updated.
- REVIEW.md fragile-enumerations pattern de-archived and updated.

**Observations:** PR #187 introduced the experimental `messages-api`/headless review mode — the largest single-PR security surface in the project's history with 8 unique blockers across 6 review rounds, all in the `tool_exec.py` sandbox and the headless flow-gate. The sandbox bypass pattern (git path arg → deny-glob screen) required three successive rounds to close: plain path args (round 1), magic pathspecs (round 2), wildcard pathspecs (round 3). The `--no-index` and raw-diff-injection blockers emerged in round 4 on a fresh review pass. This multi-round convergence pattern — where each fix uncovers a sibling bypass class — suggests the deny-glob screen requires adversarial test coverage for ALL pathspec forms before a sandbox ships, not just the colon-refspec form. PR #189's single medium finding (TimeoutExpired token leak) follows the same "NEVER print the URL" shape documented 5 PRs ago (PR #39) — the established `_redact()` helper was available on the path and the inline docstring explicitly documented the invariant, yet the broad except handler bypassed it. The three active author patterns (aspirational, flow routing, stale doc) remain at 0 clean PRs across the reviewed set; the new `messages-api` mode documents and `CLAUDE.md` remain the most consistent miss targets.
