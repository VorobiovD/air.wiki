# Review History — Auto-generated from PR Comments

Last generated: 2026-07-08, HEAD e3242f1
Most recent scan: 30 merged PRs (#228–#257); incremental fetch limited to the 5 PRs newer than the prior scan's #253 ceiling (#246, #254, #255, #256, #257) — all 5 had `## Code Review` comments; older PRs in the 30-window retain their prior-scan data.
Cumulative analysis window: ~196 merged PRs (76 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 128 | PR #257 | #257, #253, #249, #248, #247, #247, #244, #244, #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, "never over-match"/"only ever" claims that still leave a gap, undocumented scope expansion, implementation gap vs. claimed scenario closure) | 87 | PR #257 | #257, #253, #248, #244, #244, #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 84 | PR #256 | #256, #244, #244, #244, #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex, string constant, or version-pin bound duplicated across files | 52 | PR #247 | #247, #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted, new trust-boundary widening untested) | 34 | PR #253 | #253, #248, #247, #245, #244, #244, #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag; regex-completeness gaps in a tag-defang mechanism; unauthenticated comment-selector trusted for gate-determining content) | 25 | PR #256 | #256, #256, #245, #245, #245, #245, #245, #218, #187, #158, #148, #126, #41, #40, #28, #23 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 22 | PR #218 | #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 15 | PR #244 | #244, #219, #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` / dead variable instructions | 15 | PR #217 | #217, #217, #215, #154, #152, #147, #134, #119, #74, #51, #40, #39, #14 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors not tied to the emitted template line | 9 | PR #249 | #249, #248, #40, #39, #22 |
| Headless sandbox git-path bypass (plain path arg, magic pathspec `:(glob)`/`:(icase)`, wildcard pathspec `*.key`/`.e??`, `--no-index` flag outside deny list, reversed fnmatch comparison direction, tool-output tag escape) | 8 | PR #187 | #187 |
| Token-bearing wiki URL leaks through subprocess error paths (CalledProcessError cmd list, TimeoutExpired __str__) | 5 | PR #189 | #189, #39, #23 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 5 | PR #39 | #39, #38, #36, #14 |
| Missing HTTP status / response validation before parsing | 5 | PR #23 | #23, #14, #11 |
| Imports / module-level side effects (inline imports, atexit/signal at import time, unused imports, shadowed names) | 4 | PR #40 | #40, #39, #14 |
| Bash precedence / quoting / empty-subshell guard in shell chains | 4 | PR #70 | #70, #40, #30, #22 |
| Tool/permission minimality violation (agent declares unused tools, sandbox-bypass subprocess inherits full env, unrestricted toolset on CLI solo agent) | 4 | PR #156 | #156, #41, #14 |
| Coordinator session protocol: dispatch contract, placeholder substitution, wiki push rebase retry | 4 | PR #41 | #41 |
| Unguarded flag combination | 4 | PR #156 | #156, #156, #33, #30 |
| CI workflow permissions / `persist-credentials` / concurrency / `cancel-in-progress` verdict-mid-flight / missing job `timeout-minutes` on an untrusted-script job | 4 | PR #257 | #257, #51, #36 |
| Per-session timeout vs GHA cap budget mismatch | 3 | PR #117 | #117, #41 |
| Producer/consumer ordering coupling enforced by docstring rather than structure | 3 | PR #126 | #126, #40 |
| Resource leak (orphan subprocess, unclosed client, in-progress sessions on shutdown) | 2 | PR #27 | #27, #23 |
| Prompt structural / verdict-classification nesting | 1 | PR #70 | #70 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |
| PR comment anti-spoof gap (fails-open when bot identity unresolvable, no author filter on chain walk) | 1 | PR #218 | #218 |
| Cost/pricing calculation applies the wrong rate multiplier to a mixed-source data row | 1 | PR #229 | #229 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 168 | #241, #224, #221, #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 65 | #245, #241, #219, #209, #204, #200, #190, #189, #187 |
| `managed/learn_headless.py` | 8 | #229, #224 |
| `plugins/air/lib/agent_loop.py` | 19 | #245, #238, #235, #234, #204, #187, #189 |
| `plugins/air/lib/verdict.py` | 33 | #244, #249, #248, #241, #221, #220, #218, #217, #197 |
| `plugins/air/lib/tool_exec.py` | 18 | #187, #189 |
| `managed/salvage_review.py` | 9 | #221, #155 |
| `managed/session_runner.py` | 16 | #247, #155, #154, #153, #152, #148, #143 |
| `managed/github_client.py` | 28 | #241, #219, #217, #152, #146, #143, #130 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 8 | #244, #244, #248, #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `managed/analyze_cache_ttl.py` | 4 | #204 |
| `plugins/air/commands/review.md` | 71 | #256, #255, #248, #244, #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/commands/review-solo.md` | 6 | #156 |
| `plugins/air/lib/solo_prompt.py` | 4 | #221, #156 |
| `plugins/air/agents/ui-copy-reviewer.md` | 8 | #136, #134, #130 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 10 | #249, #248, #70, #40 |
| `managed/setup.py` | 33 | #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `managed/migrate_workspace_stores.py` | 5 | #152 |
| `managed/test-multiagent.py` | 6 | #152, #148 |
| `managed/test-headless.py` | 14 | #220, #218, #200, #190, #189, #187 |
| `managed/test-agent-loop.py` | 3 | #245, #235, #234 |
| `managed/learn_cron.py` | 1 | #243 |
| `plugins/air/lib/diff_hygiene.py` | 3 | #217 |
| `plugins/air/commands/learn.md` | 19 | #256, #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #215, #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 28 | #247, #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 41 | #257, #253, #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `CLAUDE.md` | 36 | #257, #248, #247, #244, #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `README.md` | 20 | #156, #150, #149, #148, #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 15 | #247, #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/README.md` | 39 | #244, #243, #238, #234, #229, #224, #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/api.py` | 8 | #41, #28, #23, #20, #14 |
| `plugins/air/.claude-plugin/plugin.json` | 7 | #36, #23, #22, #21, #20 |
| `plugins/air/lib/wiki_git.py` | 7 | #39 |
| `plugins/air/lib/pr_conversation.py` | 12 | #40 |
| `plugins/air/lib/tests/test_pr_conversation.py` | 5 | #40 |
| `plugins/air/agents/coordinator.md` | 10 | #148, #124, #41 |
| `managed/prompts/learn-orchestrator.md` | 2 | #124 |
| `managed/test-promote-fastpath.py` | 3 | #126 |
| `managed/test-ui-scope.py` | 5 | #136, #134 |
| `managed/test-reliability.py` | 8 | #243, #241, #143 |
| `managed/test-precomp.py` | 4 | #155, #147 |
| `.air-checks.sh` | 11 | #249, #248, #247, #151, #40, #39, #22 |
| `plugins/air/hooks/pre-commit-drift.py` | 7 | #247, #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 7 | #247, #36, #34, #23, #22 |
| `managed/air-learn-cron.caller.yml.example` | 1 | #243 |
| `managed/test-verdict.py` | 2 | #249, #248 |
| `pyproject.toml` | 1 | #253 |
| `.github/workflows/managed-tests.yml` | 1 | #253 |
| `.github/workflows/drift-checks.yml` | 3 | #257 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 712 | 28 | 2 | 76 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #257 | 2026-07-08 | chore(ci): run .air-checks.sh drift checks on every PR | VorobiovD | 4 | 0 | 2 |
| #256 | 2026-07-07 | fix(cli): first-run wiki push no longer aborts; empty-inter-diff carries statuses forward | VorobiovD | 15 | 3 | 5 |
| #255 | 2026-07-07 | fix(cli): BOT_LOGIN probe matches both BOT_REVIEW_PREFIXES | VorobiovD | 2 | 0 | 1 |
| #254 | 2026-07-07 | fix(gate-safety): re-review branch detection no longer depends on the header alone | VorobiovD | 0 | 0 | 1 |
| #253 | 2026-07-07 | chore(ci): auto-collect all managed test suites (test-gate-orphan was never run) | VorobiovD | 3 | 0 | 2 |
| #249 | 2026-07-07 | fix(gate-safety): tighten Blockers-suffix regex + close the CHK-I substring hole | VorobiovD | 2 | 0 | 1 |
| #248 | 2026-07-07 | fix(gate-safety): count blockers under a decorated heading; lock gate anchors both ways | VorobiovD | 5 | 0 | 1 |
| #247 | 2026-07-07 | fix(security): trust-gate + de-secret the pre-commit hook; pin CI deps | VorobiovD | 8 | 0 | 2 |
| #246 | 2026-07-08 | chore(main): release 1.46.1 | github-actions[bot] | 0 | 0 | 1 |
| #245 | 2026-07-03 | fix(headless,security): defang the untrusted-tool-output wrapper tag | VorobiovD | 5 | 0 | 3 |
| #244 | 2026-07-03 | fix(rereview): honor cross-FILE fixes + annotate FIXED->NOT FIXED rewrites | VorobiovD | 11 | 0 | 3 |
| #243 | 2026-07-02 | feat(learn): AIR_LEARN_CRON_LIVE — cron as sole learn executor | VorobiovD | 5 | 0 | 2 |
| #241 | 2026-07-02 | feat(review): AIR_NO_APPROVE advisory mode + AGENTS.md fallback | VorobiovD | 9 | 1 | 3 |
| #238 | 2026-07-01 | feat(cost): intro-aware Sonnet 5 pricing in cost telemetry | VorobiovD | 4 | 0 | 2 |
| #235 | 2026-06-30 | fix(headless): address review nits on the stream-retry | VorobiovD | 3 | 0 | 1 |
| #234 | 2026-06-30 | fix(headless): retry transient mid-stream disconnects instead of dying | VorobiovD | 7 | 0 | 1 |
| #229 | 2026-06-28 | feat(learn): cost/cache/token telemetry for headless learn | VorobiovD | 6 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #252, #250, #251, #242, #240, #239, #236, #232, #237, #233, #231, #230, #228.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#228–#257): 17 PRs reviewed; PR #254 is the newest fully clean PR (0 findings), bringing the cumulative clean-PR count to 2 (with the prior scan's #222). 3 new blockers this window, all on PR #256 (bot-identity/gate-integrity, converged to 0 open by round 5). The three active author patterns with a new occurrence this window (Aspirational, Flow routing, Stale doc) correctly reset their clean-PR counters to 0 in REVIEW.md; `Fragile inline enumerations` had no new occurrence this window (unchanged). `Self-review author mismatch` (archived): no finding this window, no additional recurrence — counter unchanged at 66 clean.

**Notable findings this window (newest 5 PRs with reviews):**

PR #256 (fix(cli): first-run wiki push + empty-inter-diff carry-forward): 15 findings across 5 rounds, 3 blockers — the window's most significant PR. Round 1 found that the new empty-inter-diff carry-forward branch newly *trusts* a comment selector that was previously dormant (content was discarded, not read) — converting a long-documented-but-inert unauthenticated-selector gap into an active bypass where a forged `## Code Review` comment could flip a real blocker to FIXED. Rounds 2-4 iteratively hardened this (closing a `#N` numbering collision in the carry-forward pin, then a missing `\n` anchor, then a missing footer-SHA check) via a mandatory independent source-confirmation sub-check, converging to 0 open blockers by round 5. The root `BOT_LOGIN` first-match-no-identity-filter probe remains open as a non-gating advisory — bounded by the source-confirmation backstop but not itself fixed.

PR #257 (chore(ci): run .air-checks.sh drift checks on every PR): 4 findings across 2 rounds, 0 blockers, all fixed by round 2 — adds a CI job for the drift checks previously only enforced by the local pre-commit hook (closing the `--no-verify`/non-Claude-commit/web-edit bypass gap). Findings were the project's two highest-volume recurring shapes in miniature: the new workflow itself wasn't added to the `CLAUDE.md`/`docs/architecture.md` workflow-tree inventories (stale-doc pattern), and the PR's own comment about exec-bit relevance was imprecise (aspirational/inaccurate-claim pattern) — plus a missing `timeout-minutes` on the new untrusted-script-running job.

PR #255 (fix(cli): BOT_LOGIN probe matches both BOT_REVIEW_PREFIXES): 2 findings, 0 blockers — closes a promote-fastpath context-leak gap by widening one jq probe to match both canonical prefixes. Both findings were minor (a jq style inconsistency, and a pre-existing note that three sibling prior-review-comment selectors in the same file remain unanchored — a recurring, already-tracked gap, not introduced by this PR).

PR #254 (fix(gate-safety): re-review branch detection no longer depends on the header alone): 0 findings — a clean, well-verified fix widening re-review detection to header-OR-section with a verified-monotone gate change and 6 new tests.

PR #246 (chore(main): release 1.46.1): 0 findings — mechanical release-please version bump, verified as touching only version strings and CHANGELOG.

**Blocker count:** 3 new blockers this window (all PR #256, all resolved by round 5). Lifetime total: 28 (was 25).

**Observations:** This window continues the security/correctness-hardening cluster from the prior scan (#244/#245/#247/#248/#249/#253) with its most significant single instance yet: PR #256's 5-round, 3-blocker convergence on the empty-inter-diff carry-forward gate is the first PR in the project's history where a *newly added* code path (not a pre-existing one) itself introduced an active bot-identity-spoofing bypass, rather than merely failing to close a documented pre-existing one — worth watching for recurrence given `BOT_LOGIN`'s root unauthenticated-probe gap is still open as a tracked advisory. The remaining 4 reviewed PRs (#257, #255, #254, #246) were comparatively minor — one clean CI-hygiene addition (#257) that nonetheless repeated the project's two highest-volume patterns in miniature (stale doc-tree, imprecise self-description), one small identity-probe widening (#255), and two fully clean PRs (#254, #246). Lifetime pattern volumes are largely stable this window; no new pattern categories were needed — all new findings mapped onto existing tracked categories.
