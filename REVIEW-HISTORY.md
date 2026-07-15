# Review History — Auto-generated from PR Comments

Last generated: 2026-07-15, HEAD e1a6ec5
Most recent scan: 30 merged PRs (#240–#269); incremental fetch limited to the 12 PRs newer than the prior scan's #257 ceiling (#258, #259, #260, #261, #262, #263, #264, #265, #266, #267, #268, #269) — 10 of 12 had `## Code Review` comments (#260, #262 are release-please PRs with no review round); older PRs in the 30-window retain their prior-scan data.
Cumulative analysis window: ~208 merged PRs (86 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 137 | PR #269 | #269, #269, #268, #266, #266, #266, #265, #259, #258, #257, #253, #249, #248, #247, #247, #244, #244, #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, "never over-match"/"only ever" claims that still leave a gap, undocumented scope expansion, implementation gap vs. claimed scenario closure) | 92 | PR #269 | #269, #268, #268, #268, #258, #257, #253, #248, #244, #244, #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 87 | PR #269 | #269, #269, #268, #256, #244, #244, #244, #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex, string constant, or version-pin bound duplicated across files | 55 | PR #268 | #268, #264, #264, #247, #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted, new trust-boundary widening untested) | 39 | PR #268 | #268, #264, #264, #259, #259, #253, #248, #247, #245, #244, #244, #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag; regex-completeness gaps in a tag-defang mechanism; unauthenticated comment-selector trusted for gate-determining content) | 27 | PR #269 | #269, #264, #256, #256, #245, #245, #245, #245, #245, #218, #187, #158, #148, #126, #41, #40, #28, #23 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 25 | PR #268 | #268, #268, #265, #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 15 | PR #244 | #244, #219, #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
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
| `managed/review.py` | 169 | #268, #241, #224, #221, #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 76 | #268, #259, #245, #241, #219, #209, #204, #200, #190, #189, #187 |
| `plugins/air/commands/review.md` | 76 | #269, #268, #264, #256, #255, #248, #244, #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `managed/github_client.py` | 36 | #266, #264, #241, #219, #217, #152, #146, #143, #130 |
| `managed/README.md` | 42 | #266, #265, #244, #243, #238, #234, #229, #224, #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/setup.py` | 36 | #268, #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `docs/architecture.md` | 42 | #266, #257, #253, #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `CLAUDE.md` | 38 | #268, #267, #257, #248, #247, #244, #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `.air-checks.sh` | 13 | #264, #249, #248, #247, #151, #40, #39, #22 |
| `.github/workflows/managed-review.yml` | 30 | #265, #247, #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `plugins/air/agents/code-reviewer.md` | 10 | #269, #70 |
| `plugins/air/agents/review-verifier.md` | 11 | #269, #249, #248, #70, #40 |
| `plugins/air/agents/ui-copy-reviewer.md` | 9 | #269, #136, #134, #130 |
| `plugins/air/lib/agent_md.py` | 2 | #268 |
| `managed/test-agent-md.py` | 1 | #268 |
| `plugins/air/lib/env.py` | 1 | #261 |
| `managed/test-gate-orphan.py` | 1 | #264 |
| `docs/post-merge-smoke.md` | 1 | #258 |
| `managed/air-learn-cron.caller.yml.example` | 2 | #258, #243 |
| `managed/learn_headless.py` | 8 | #229, #224 |
| `plugins/air/lib/agent_loop.py` | 19 | #245, #238, #235, #234, #204, #187, #189 |
| `plugins/air/lib/verdict.py` | 33 | #244, #249, #248, #241, #221, #220, #218, #217, #197 |
| `plugins/air/lib/tool_exec.py` | 18 | #187, #189 |
| `managed/salvage_review.py` | 9 | #221, #155 |
| `managed/session_runner.py` | 16 | #247, #155, #154, #153, #152, #148, #143 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 8 | #244, #244, #248, #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `managed/analyze_cache_ttl.py` | 4 | #204 |
| `plugins/air/commands/review-solo.md` | 6 | #156 |
| `plugins/air/lib/solo_prompt.py` | 4 | #221, #156 |
| `managed/migrate_workspace_stores.py` | 5 | #152 |
| `managed/test-multiagent.py` | 6 | #152, #148 |
| `managed/test-headless.py` | 14 | #220, #218, #200, #190, #189, #187 |
| `managed/test-agent-loop.py` | 3 | #245, #235, #234 |
| `managed/learn_cron.py` | 1 | #243 |
| `plugins/air/lib/diff_hygiene.py` | 3 | #217 |
| `plugins/air/commands/learn.md` | 19 | #256, #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #215, #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `README.md` | 20 | #156, #150, #149, #148, #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 15 | #247, #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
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
| `plugins/air/hooks/pre-commit-drift.py` | 7 | #247, #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 7 | #247, #36, #34, #23, #22 |
| `managed/test-verdict.py` | 2 | #249, #248 |
| `pyproject.toml` | 1 | #253 |
| `.github/workflows/managed-tests.yml` | 1 | #253 |
| `.github/workflows/drift-checks.yml` | 3 | #257 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 760 | 28 | 3 | 86 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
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
| #253 | 2026-07-07 | chore(ci): auto-collect all managed test suites (test-gate-orphan was never run) | VorobiovD | 3 | 0 | 2 |
| #249 | 2026-07-07 | fix(gate-safety): tighten Blockers-suffix regex + close the CHK-I substring hole | VorobiovD | 2 | 0 | 1 |
| #248 | 2026-07-07 | fix(gate-safety): count blockers under a decorated heading; lock gate anchors both ways | VorobiovD | 5 | 0 | 1 |
| #247 | 2026-07-07 | fix(security): trust-gate + de-secret the pre-commit hook; pin CI deps | VorobiovD | 8 | 0 | 2 |
| #246 | 2026-07-08 | chore(main): release 1.46.1 | github-actions[bot] | 0 | 0 | 1 |
| #245 | 2026-07-03 | fix(headless,security): defang the untrusted-tool-output wrapper tag | VorobiovD | 5 | 0 | 3 |
| #244 | 2026-07-03 | fix(rereview): honor cross-FILE fixes + annotate FIXED->NOT FIXED rewrites | VorobiovD | 11 | 0 | 3 |
| #243 | 2026-07-02 | feat(learn): AIR_LEARN_CRON_LIVE — cron as sole learn executor | VorobiovD | 5 | 0 | 2 |
| #241 | 2026-07-02 | feat(review): AIR_NO_APPROVE advisory mode + AGENTS.md fallback | VorobiovD | 9 | 1 | 3 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #262, #260, #252, #250, #251, #242, #240.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#240–#269): 23 PRs reviewed; PR #263 is the newest clean PR (0 findings), bringing the cumulative clean-PR count to 3 (with the prior scan's #254, #222). 0 new blockers this window — lifetime total holds at 28. All four active author patterns had a new occurrence somewhere in this window and their REVIEW.md counters/PR-ref windows/inline examples were bumped accordingly: `Aspirational comments and inaccurate-claim prose` 73→78 (new: #258, #268×3, #269), `Flow routing gaps and symmetric-branch drift` 64→67 (new: #268, #269×2), `Fragile inline enumerations and hardcoded counts in prompts` 13→16 (new: #264×2, #268), `Stale documentation references and metadata drift` 96→105 (new: #258, #259, #265, #266×3, #268, #269×2). Per-pattern clean-PR counters: three of the four reset to 0 (last occurrence is PR #269, the newest reviewed PR); `Fragile inline enumerations` resets to `last 1 PRs: 1 clean` since its last occurrence was PR #268 and the subsequent PR #269 did not trigger it. `Self-review author mismatch` (archived): no finding this window, unchanged at 66 clean.

**Notable findings this window (newest 5 PRs with reviews):**

PR #269 (fix(review): surface untracked working-tree files in CLI PR Context): 7 findings across 2 rounds, 0 blockers. Round 1 found the new `git ls-files`-based gate contradicted the agent frontmatter's "Bash is ONLY for git log, git blame" claim, left the newest specialist (`ui-copy-reviewer.md`) out of the file-membership gate's list, embedded the untracked-file enumeration into every prompt with no size cap, and shipped the new cross-file gate sentence with no drift-lock anchor unlike this repo's own established convention. Round 2 found the verifier's own dedicated file-membership re-verification step was deleted in the same change with no equivalent replacement.

PR #268 (feat(models): per-session/client model override): 10 findings across 2 rounds, 0 blockers — the largest finding count this window. The new `AIR_MODEL_*` override mechanism silently downgrades unrecognized frontmatter `model:` values with zero diagnostic, its CLI `--resolve-model` shim suppresses the only diagnostic for a typo'd override, ships a dead `--agents-dir` CLI argument, and duplicates `_OVERRIDE_ALIASES` from `setup.py`'s `MODEL_ALIASES` with no compile-time link between the two tables. Round 2 flagged the PR's own opt-in framing not covering a live frontmatter-tier default change bundled into the same diff, plus asymmetric per-alias handling between `setup.py` and `headless.py`.

PR #267 (fix(gate-orphan): generic dismissal reason): 1 finding, 0 blockers — a narrow doc-consistency nit (unprecedented `[[wiki-link]]` bracket syntax introduced in CLAUDE.md).

PR #266 (fix(diff): local git-diff fallback for oversized PRs): 8 findings across 2 rounds, 0 blockers. The new local-fallback path for >300-file PRs has a credentials gap on the rescue `git fetch` (fails on private repos — exactly the diverged-base case the PR's own test targets), an in-memory diff buffer bounded only by a fixed 180s timeout with no size bound, and two stale-doc misses (`managed/README.md`'s diff-hygiene section, `docs/architecture.md`'s test-suite inventory) in the same PR that shipped the fallback. Round 2 flagged a stale "three knobs" header after the same PR added a 4th bullet under it.

PR #265 (chore(ci): log the resolved Codex model): 3 findings, 0 blockers — a JSON-parser assuming a stable catalog shape with no explicit failure signal, a functionally dead config-pin `grep` branch, and `managed/README.md` documenting a stale Codex default model.

**Blocker count:** 0 new blockers this window (10 reviewed PRs, 12 in window total). Lifetime total: 28 (unchanged from prior scan).

**Observations:** This window's most notable signal is the absence of blockers — zero across 10 reviewed PRs, following the 3-blocker PR #256 in the prior window and the #248/#249/#253/#257 gate-safety hardening cluster; that hardening appears to be holding. The two dominant lifetime patterns still lead this window's findings: stale documentation (9 new occurrences, concentrated on new-mechanism PRs — footer salvage #259, model overrides #268, diff fallback #266, PR-context gate centralization #269 — each shipping without a paired doc/frontmatter update) and aspirational/inaccurate framing (5 new, same PRs). A minor emerging shape worth tracking if it recurs next window: three separate PRs (#259, #264, #268) shipped a new gate/decision mechanism whose test suite exercised only the pure decision function, never the actual wiring into its call path (`_run_specialist`, Check J's three sub-checks, `sync_agents`'s env-forwarding) — currently folded into the general Test coverage gap pattern (+5 this window, still the 6th-highest lifetime bucket) but distinct enough in shape (component-tested, integration-untested) to warrant its own row if it shows up again.
