# Review History — Auto-generated from PR Comments

Last generated: 2026-07-25, HEAD f31eaf5
Most recent scan: 30 merged PRs (#254–285); incremental fetch limited to the 14 PRs newer than the prior scan's #269 ceiling (#270, #271, #272, #274, #275, #277, #278, #279, #280, #281, #282, #283, #284, #285) — 8 of 14 had `## Code Review` comments (#271, #272, #277, #279, #282, #285 are release-please/no-review-round PRs); older PRs in the 30-window retain their prior-scan data.
Cumulative analysis window: ~222 merged PRs (94 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 145 | PR #284 | #284, #281, #281, #280, #280, #278, #274, #270, #269, #269, #268, #266, #266, #266, #265, #259, #258, #257, #253, #249, #248, #247, #247, #244, #244, #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, "never over-match"/"only ever" claims that still leave a gap, undocumented scope expansion, implementation gap vs. claimed scenario closure) | 95 | PR #284 | #284, #280, #278, #269, #268, #268, #268, #258, #257, #253, #248, #244, #244, #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 88 | PR #278 | #278, #269, #269, #268, #256, #244, #244, #244, #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex, string constant, or version-pin bound duplicated across files | 56 | PR #283 | #283, #268, #264, #264, #247, #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted, new trust-boundary widening untested; recurring shape: component-tested, integration/wiring-untested) | 43 | PR #284 | #284, #283, #280, #278, #268, #264, #264, #259, #259, #253, #248, #247, #245, #244, #244, #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag; regex-completeness gaps in a tag-defang mechanism; unauthenticated comment-selector trusted for gate-determining content) | 27 | PR #269 | #269, #264, #256, #256, #245, #245, #245, #245, #245, #218, #187, #158, #148, #126, #41, #40, #28, #23 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 25 | PR #268 | #268, #268, #265, #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 16 | PR #278 | #278, #244, #219, #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` / dead variable instructions | 17 | PR #268 | #268, #265, #217, #217, #215, #154, #152, #147, #134, #119, #74, #51, #40, #39, #14 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors not tied to the emitted template line | 10 | PR #264 | #264, #249, #248, #40, #39, #22 |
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
| PR comment anti-spoof gap (fails-open when bot identity unresolvable, no author filter on chain walk) | 2 | PR #264 | #264, #218 |
| Prompt structural / verdict-classification nesting | 1 | PR #70 | #70 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |
| Cost/pricing calculation applies the wrong rate multiplier to a mixed-source data row | 1 | PR #229 | #229 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 172 | #278, #268, #241, #224, #221, #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 87 | #284, #278, #268, #259, #245, #241, #219, #209, #204, #200, #190, #189, #187 |
| `plugins/air/commands/review.md` | 78 | #278, #270, #269, #268, #264, #256, #255, #248, #244, #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `managed/github_client.py` | 39 | #278, #266, #264, #241, #219, #217, #152, #146, #143, #130 |
| `managed/README.md` | 45 | #281, #278, #266, #265, #244, #243, #238, #234, #229, #224, #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/setup.py` | 36 | #268, #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `docs/architecture.md` | 44 | #280, #280, #266, #257, #253, #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `CLAUDE.md` | 42 | #284, #281, #278, #274, #268, #267, #257, #248, #247, #244, #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `.air-checks.sh` | 13 | #264, #249, #248, #247, #151, #40, #39, #22 |
| `.github/workflows/managed-review.yml` | 30 | #265, #247, #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `plugins/air/agents/code-reviewer.md` | 12 | #280, #280, #269, #70 |
| `plugins/air/agents/review-verifier.md` | 11 | #269, #249, #248, #70, #40 |
| `plugins/air/agents/ui-copy-reviewer.md` | 9 | #269, #136, #134, #130 |
| `plugins/air/lib/agent_md.py` | 2 | #268 |
| `managed/test-agent-md.py` | 1 | #268 |
| `plugins/air/lib/env.py` | 2 | #281, #261 |
| `managed/test-gate-orphan.py` | 1 | #264 |
| `docs/post-merge-smoke.md` | 1 | #258 |
| `managed/air-learn-cron.caller.yml.example` | 2 | #274 |
| `managed/learn_headless.py` | 8 | #229, #224 |
| `plugins/air/lib/agent_loop.py` | 27 | #284, #284, #281, #245, #238, #235, #234, #204, #187, #189 |
| `plugins/air/lib/verdict.py` | 33 | #244, #249, #248, #241, #221, #220, #218, #217, #197 |
| `plugins/air/lib/tool_exec.py` | 18 | #187, #189 |
| `managed/salvage_review.py` | 9 | #221, #155 |
| `managed/session_runner.py` | 16 | #247, #155, #154, #153, #152, #148, #143 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 8 | #244, #244, #248, #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `managed/analyze_cache_ttl.py` | 4 | #204 |
| `plugins/air/commands/review-solo.md` | 10 | #270, #270, #270, #270, #156 |
| `plugins/air/lib/solo_prompt.py` | 4 | #221, #156 |
| `managed/migrate_workspace_stores.py` | 6 | #283, #152 |
| `managed/memory_store.py` | 2 | #283 |
| `managed/test-memory-store-api.py` | 3 | #283 |
| `plugins/air/lib/tests/test_port_refactor_lens.py` | 2 | #280 |
| `managed/test-multiagent.py` | 6 | #152, #148 |
| `managed/test-headless.py` | 14 | #220, #218, #200, #190, #189, #187 |
| `managed/test-agent-loop.py` | 7 | #284, #245, #235, #234 |
| `managed/learn_cron.py` | 1 | #243 |
| `plugins/air/lib/diff_hygiene.py` | 4 | #278, #217 |
| `plugins/air/commands/learn.md` | 19 | #256, #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #215, #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `README.md` | 20 | #156, #150, #149, #148, #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 16 | #270, #247, #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/api.py` | 8 | #41, #28, #23, #20, #14 |
| `plugins/air/.claude-plugin/plugin.json` | 7 | #36, #23, #22, #21, #20 |
| `plugins/air/lib/wiki_git.py` | 7 | #39 |
| `plugins/air/lib/pr_conversation.py` | 14 | #284, #284, #40 |
| `plugins/air/lib/tests/test_pr_conversation.py` | 5 | #40 |
| `plugins/air/agents/coordinator.md` | 10 | #148, #124, #41 |
| `managed/prompts/learn-orchestrator.md` | 2 | #124 |
| `managed/test-promote-fastpath.py` | 3 | #126 |
| `managed/test-ui-scope.py` | 5 | #136, #134 |
| `managed/test-reliability.py` | 8 | #243, #241, #143 |
| `managed/test-precomp.py` | 4 | #155, #147 |
| `plugins/air/hooks/pre-commit-drift.py` | 7 | #247, #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 7 | #247, #36, #34, #23, #22 |
| `managed/test-verdict.py` | 2 | #249, #248 |
| `pyproject.toml` | 1 | #253 |
| `.github/workflows/managed-tests.yml` | 1 | #253 |
| `.github/workflows/drift-checks.yml` | 3 | #257 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 823 | 28 | 4 | 94 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #284 | 2026-07-23 | fix(headless): verifier overload resilience — retry 429/5xx/529 + visible-failure comment | VorobiovD | 4 | 0 | 4 |
| #283 | 2026-07-23 | fix(store): repair Memories API calls broken by the SDK/API change (pattern-blind + learn crash) | VorobiovD | 4 | 0 | 1 |
| #281 | 2026-07-22 | fix(headless): self-heal an empty (thinking-only) completion instead of fail-closing | VorobiovD | 5 | 0 | 2 |
| #280 | 2026-07-22 | feat(review): port/refactor behavioral-diff lens (#276) | VorobiovD | 3 | 0 | 3 |
| #278 | 2026-07-22 | fix(review): scope the re-review inter-diff to the PR's own changed files | VorobiovD | 9 | 0 | 1 |
| #275 | 2026-07-15 | docs: fix stale secrets: inherit reference in learn-cron boundary note | VorobiovD | 0 | 0 | 1 |
| #274 | 2026-07-15 | chore(learn-cron): harden caller stub — explicit secret forwarding + permissions | VorobiovD | 3 | 0 | 1 |
| #270 | 2026-07-15 | feat(review): Codex in --solo + Mongoose index-readiness check + #269 nits | VorobiovD | 7 | 0 | 2 |
| #269 | 2026-07-15 | fix(review): surface untracked working-tree files in CLI PR Context (hermes#31 FP) — CLI-scoped, personas untouched | VorobiovD | 7 | 0 | 2 |
| #268 | 2026-07-15 | feat(models): per-session/client model override (AIR_MODEL_*) + fix managed inherit bug | VorobiovD | 10 | 0 | 2 |
| #267 | 2026-07-14 | fix(gate-orphan): generic dismissal reason (no tool name / gate mechanics on the PR) | VorobiovD | 1 | 0 | 1 |
| #266 | 2026-07-13 | fix(diff): local git-diff fallback for oversized PRs (>300 files) | VorobiovD | 8 | 0 | 2 |
| #265 | 2026-07-13 | chore(ci): log the resolved Codex model in each review run | VorobiovD | 3 | 0 | 1 |
| #264 | 2026-07-13 | fix(gate-orphan): stamp the sentinel on CLI verdicts + reason-aware dismissal message | VorobiovD | 7 | 0 | 3 |
| #263 | 2026-07-13 | fix(no-approve): don't announce the gate mode in the clean-review comment | VorobiovD | 0 | 0 | 1 |
| #261 | 2026-07-08 | fix(env): recognize the AIR_NEW_API_KEY_<REPO> key-handle family in report_env | VorobiovD | 1 | 0 | 1 |
| #259 | 2026-07-08 | fix(headless): salvage a footer-less verifier body on a clean end_turn | VorobiovD | 8 | 0 | 2 |
| #258 | 2026-07-08 | docs(ops): post-merge smoke runbook + stagger the learn-cron stub | VorobiovD | 3 | 0 | 1 |
| #257 | 2026-07-08 | chore(ci): run .air-checks.sh drift checks on every PR | VorobiovD | 4 | 0 | 2 |
| #256 | 2026-07-07 | fix(cli): first-run wiki push no longer aborts; empty-inter-diff carries statuses forward | VorobiovD | 15 | 3 | 5 |
| #255 | 2026-07-07 | fix(cli): BOT_LOGIN probe matches both BOT_REVIEW_PREFIXES | VorobiovD | 2 | 0 | 1 |
| #254 | 2026-07-07 | fix(gate-safety): re-review branch detection no longer depends on the header alone | VorobiovD | 0 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #285, #282, #279, #277, #272, #271.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#270–#284, 8 reviewed): PR #275 is the newest clean PR (0 findings), bringing the cumulative clean-PR count to 4 (prior scan: #263, #254, #222). 0 new blockers this window — lifetime total holds at 28. Three of the four active author patterns had a new occurrence somewhere in this window and their REVIEW.md counters/PR-ref windows/inline examples were bumped accordingly: `Aspirational comments and inaccurate-claim prose` 78→81 (new: #278, #280, #284), `Flow routing gaps and symmetric-branch drift` 67→68 (new: #278), `Stale documentation references and metadata drift` 105→112 (new: #270, #274, #278, #280×2, #281, #284). `Fragile inline enumerations and hardcoded counts in prompts` had no new occurrence this window — its clean counter advances from `last 1 PRs: 1 clean` to `last 9 PRs: 9 clean`, crossing the `DECLINE_AT=5` threshold, so the entry now carries the `(declining)` tag. `Self-review author mismatch` (archived): no finding this window, unchanged at 66 clean. Per-pattern clean-PR counters for the three matched patterns reset to 0 (last occurrence in each case is PR #284, the newest reviewed PR in-window) except Flow routing, whose last occurrence was #278 — 4 subsequent reviewed PRs (#280, #281, #283, #284) were clean for it, so it resets to `last 4 PRs: 4 clean`.

**Notable findings this window (newest 5 PRs with reviews):**

PR #284 (fix(headless): verifier overload resilience): 4 rounds against 4 separate pushes (not chained re-reviews — each is a fresh full review of the evolving commit), 0 blockers throughout. The retry-taxonomy fix itself held up across all 4 rounds; the persistent gaps were a stale CLAUDE.md "Headless mid-stream retry" section (never updated across any of the 4 pushes) and a new verifier-failure gate whose wiring (`_run_specialist`'s try/except → `_post_incomplete_comment` → re-raise) was flagged as integration-untested in every single round — the pieces are unit-tested but nothing drives a mocked failure through the real call path end-to-end.

PR #283 (fix(store): repair Memories API calls): 4 findings, 0 blockers, 1 round. Correctly fixes three breaking Memories-API changes (dropped `order_by`, bounded `depth`, directory-shaped `path_prefix`) consistently across both call sites; the API's new directory-shaped `path_prefix` forces single-file reads to pay a full-directory listing (unavoidable-by-design, not a regression), and the load-bearing "bare prefix returns full recursive listing" claim is live-verified but not regression-locked by a multi-level-nesting test.

PR #281 (fix(headless): self-heal an empty completion): 2 rounds (1 chained re-review), 0 blockers. The nudge-retry fix is sound and well-tested for the primary case; the new `AIR_EMPTY_COMPLETION_RETRIES` knob shipped undocumented in both CLAUDE.md/README.md and unregistered in `env.py`'s `KNOWN_AIR_VARS` (so `report_env()` misreports it as an unrecognized typo). Round 2's own defensive `try/except` around the nudge re-issue introduced a new low-severity scope-creep (the error-swallow guard never resets after the first nudge) — bounded in practice by downstream fail-closed gates.

PR #280 (feat(review): port/refactor behavioral-diff lens): 3 independent fresh-review rounds against the same unchanged commit (an unusual operational pattern — not a re-review chain), 0 blockers. Pure prompt/test addition; findings converged on the new lock-test's incomplete coverage (asserts 3 of 5 named failure classes, with its own comment overstating "four") and the new lens/test file not being reflected in `docs/architecture.md`'s per-agent inventory or the wiki's test-suite listings.

PR #278 (fix(review): scope the re-review inter-diff): 9 findings, 0 blockers, 1 round. Sound fail-open fix for the inter-diff ballooning bug; the two real edge cases were an existing test fixture now silently making live/unmocked network calls (the "network-free" CI contract broken without failing), and a scope filter that can zero out the inter-diff on a legitimate revert-to-base fix, reintroducing a narrower version of the exact false-skip bug this PR set out to close.

**Blocker count:** 0 new blockers this window (8 reviewed PRs, 14 in window total). Lifetime total: 28 (unchanged from prior scan).

**Observations:** The zero-blocker streak continues and lengthens: 18 consecutive reviewed PRs with no blocker finding since PR #256 (the last 3-blocker PR), spanning the #257–269 gate-safety-hardening window and now all 8 PRs in this window — the hardening appears durable. The "component-tested, integration-untested" shape flagged as an emerging pattern in the prior scan's Observations (PRs #259/#264/#268) recurred strongly this window: PR #284's new verifier-failure gate wiring was flagged as integration-untested in every one of its 4 review rounds, and PR #283/#280/#278 each had a similar-shaped test-coverage gap (a new mechanism's decision logic well-tested, its wiring or a completeness edge case not). This is now a confirmed recurring shape (folded into the general Test coverage gap bucket, now the project's 6th-largest lifetime category at 43) rather than a one-off. A second notable operational quirk: both PR #280 (3 rounds) and PR #284 (4 rounds) show multiple independent FRESH `## Code Review` passes against the same or evolving commit with no `(Re-review)` chaining — distinct from the usual re-review pattern and worth checking if it recurs, since it means the same underlying gap (e.g. PR #284's stale CLAUDE.md section) gets flagged repeatedly across rounds rather than tracked once to resolution.
