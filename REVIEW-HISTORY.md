# Review History — Auto-generated from PR Comments

Last generated: 2026-07-03, HEAD d81cb7d
Most recent scan: 29 PRs (#214–#243); 15 had `## Code Review` comments (#214, #215, #217, #218, #219, #220, #221, #222, #224, #229, #234, #235, #238, #241, #243).
Cumulative analysis window: ~185 merged PRs (66 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 119 | PR #243 | #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim, glob that replicates the miss, illustrative regex not covering listed shapes, untraceable quantitative claims, undocumented scope expansion, implementation gap vs. claimed scenario closure, imprecise inline comment misleading future maintainers) | 82 | PR #241 | #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 80 | PR #243 | #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #126, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex or string constant duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`, unanchored startswith selector, magic-number threshold literals, status-enum duplication across regex variants, duplicated module-level enumerations or verdict-body strings not imported from canonical source) | 51 | PR #241 | #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted) | 28 | PR #243 | #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 22 | PR #218 | #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 14 | PR #219 | #219, #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag) | 18 | PR #218 | #218, #187, #158, #148, #126, #41, #40, #28, #23 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` / dead variable instructions | 15 | PR #217 | #217, #217, #215, #154, #152, #147, #134, #119, #74, #51, #40, #39, #14 |
| Token-bearing wiki URL leaks through subprocess error paths (CalledProcessError cmd list, TimeoutExpired __str__) | 5 | PR #189 | #189, #39, #23 |
| Headless sandbox git-path bypass (plain path arg, magic pathspec `:(glob)`/`:(icase)`, wildcard pathspec `*.key`/`.e??`, `--no-index` flag outside deny list, reversed fnmatch comparison direction, tool-output tag escape) | 8 | PR #187 | #187 |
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
| PR comment anti-spoof gap (fails-open when bot identity unresolvable, no author filter on chain walk) | 1 | PR #218 | #218 |
| Cost/pricing calculation applies the wrong rate multiplier to a mixed-source data row | 1 | PR #229 | #229 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 168 | #241, #224, #221, #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 64 | #241, #219, #209, #204, #200, #190, #189, #187 |
| `managed/learn_headless.py` | 8 | #229, #224 |
| `plugins/air/lib/agent_loop.py` | 13 | #238, #235, #234, #204, #187, #189 |
| `plugins/air/lib/verdict.py` | 23 | #241, #221, #220, #218, #217, #197 |
| `plugins/air/lib/tool_exec.py` | 18 | #187, #189 |
| `managed/salvage_review.py` | 9 | #221, #155 |
| `managed/session_runner.py` | 15 | #155, #154, #153, #152, #148, #143 |
| `managed/github_client.py` | 28 | #241, #219, #217, #152, #146, #143, #130 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 5 | #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `managed/analyze_cache_ttl.py` | 4 | #204 |
| `plugins/air/commands/review.md` | 53 | #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/commands/review-solo.md` | 6 | #156 |
| `plugins/air/lib/solo_prompt.py` | 4 | #221, #156 |
| `plugins/air/agents/ui-copy-reviewer.md` | 8 | #136, #134, #130 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 8 | #70, #40 |
| `managed/setup.py` | 33 | #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `managed/migrate_workspace_stores.py` | 5 | #152 |
| `managed/test-multiagent.py` | 6 | #152, #148 |
| `managed/test-headless.py` | 14 | #220, #218, #200, #190, #189, #187 |
| `managed/test-agent-loop.py` | 2 | #235, #234 |
| `managed/test-reliability.py` | 5 | #243, #241 |
| `managed/learn_cron.py` | 1 | #243 |
| `plugins/air/lib/diff_hygiene.py` | 3 | #217 |
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #215, #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 27 | #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 39 | #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `CLAUDE.md` | 32 | #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `README.md` | 20 | #156, #150, #149, #148, #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 14 | #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/README.md` | 38 | #243, #238, #234, #229, #224, #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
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
| `.air-checks.sh` | 8 | #151, #40, #39, #22 |
| `plugins/air/hooks/pre-commit-drift.py` | 6 | #39, #22 |
| `plugins/air/hooks/builtin-checks.sh` | 6 | #36, #34, #23, #22 |
| `managed/air-learn-cron.caller.yml.example` | 1 | #243 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 657 | 25 | 1 | 66 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #243 | 2026-07-02 | feat(learn): AIR_LEARN_CRON_LIVE — cron as sole learn executor | VorobiovD | 5 | 0 | 2 |
| #241 | 2026-07-02 | feat(review): AIR_NO_APPROVE advisory mode + AGENTS.md fallback | VorobiovD | 9 | 1 | 3 |
| #238 | 2026-07-01 | feat(cost): intro-aware Sonnet 5 pricing in cost telemetry | VorobiovD | 4 | 0 | 2 |
| #235 | 2026-06-30 | fix(headless): address review nits on the stream-retry | VorobiovD | 3 | 0 | 1 |
| #234 | 2026-06-30 | fix(headless): retry transient mid-stream disconnects instead of dying | VorobiovD | 7 | 0 | 1 |
| #229 | 2026-06-28 | feat(learn): cost/cache/token telemetry for headless learn | VorobiovD | 6 | 0 | 1 |
| #224 | 2026-06-28 | feat(learn): MA-independent headless learn + CLI store-awareness | VorobiovD | 8 | 0 | 1 |
| #222 | 2026-06-27 | fix(billing): preflight fail-fast on the "specified API usage limits" cap | VorobiovD | 0 | 0 | 1 |
| #221 | 2026-06-26 | fix(review): restore the --respond footer on managed/headless/solo reviews | VorobiovD | 6 | 0 | 2 |
| #220 | 2026-06-26 | feat(cli): wire #198 origin-anchor into the CLI re-review pin | VorobiovD | 8 | 0 | 2 |
| #219 | 2026-06-26 | feat(context): surface concurrent open PRs in managed/headless reviews | VorobiovD | 6 | 0 | 2 |
| #218 | 2026-06-26 | feat(verdict): #198 origin-anchor — un-poison round-3+ re-review chains | VorobiovD | 7 | 1 | 2 |
| #217 | 2026-06-26 | feat: share diff-hygiene with the CLI + SHA-validate the CLI gate | VorobiovD | 7 | 0 | 1 |
| #215 | 2026-06-25 | feat: remove experimental GitLab support (GitHub-only) | VorobiovD | 3 | 0 | 1 |
| #214 | 2026-06-25 | refactor: single-source the agents/*.md frontmatter parser | VorobiovD | 5 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #242, #240, #239, #237, #236, #233, #232, #231, #230, #228, #227, #226, #223, #216.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#214–#243): 15 PRs reviewed; PR #222 was fully clean (0 findings across both an independent solo pass and a full multi-agent pass) — the only clean PR in the window. One new blocker each in #218 (origin-anchor reversed-chain, resolved before merge) and #241 (`AIR_NO_APPROVE` never wired into the managed workflow env, resolved before merge). All four active author patterns (Aspirational, Flow routing, Stale doc, Fragile enumerations) had at least one new occurrence somewhere in the window, so their clean-PR counters correctly stay at 0 — no upward adjustment needed. `Self-review author mismatch` (archived): no finding in window → counter advanced from 51 to 60 clean (9 more PRs reviewed since the last scan with no recurrence).

**Notable findings in current window's reviewed PRs:**

PR #241 (feat(review): AIR_NO_APPROVE advisory mode):
- Blocker #1: `AIR_NO_APPROVE` documented as a caller/org repo variable but never added to `managed-review.yml`'s "Run review" step `env:` block — every sibling kill switch has an explicit forwarding line; this one didn't, so the feature was inert on every GitHub Actions run despite correct, well-tested decision logic in `verdict.py`.
- Medium #2: the terminal-state tuple used to detect "already reviewed" didn't include the new `COMMENTED` state, so a clean re-review under advisory mode could mis-classify its own prior verdict.
- Both fixed in round 2; round 2 introduced a further edge-case regression (a PR could stay permanently un-approved if `AIR_NO_APPROVE` was toggled off with no new commit) which was fixed in round 3 along with a regression test.
- 9 total findings across 3 rounds; 1 blocker (resolved).

PR #243 (feat(learn): AIR_LEARN_CRON_LIVE):
- Medium #1: the flag gated the wiki-backed learn branch identically to the store-backed branch, but the cron only enumerates store-backed repos — setting the flag on a wiki repo silently disabled inline learn there with no fallback and no cron to pick up the slack. Fixed in re-review: the wiki-backed branch now always claims + runs learn inline regardless of the flag, with an operator-visible `[warn]` when the flag is mis-set on a wiki repo.
- Two low-severity doc gaps (caller stub, README section) and a missing-test nit also fixed in re-review; one pre-existing nit left unaddressed (author's call).

PR #224 (feat(learn): MA-independent headless learn):
- Medium #1/#2: two stale-documentation gaps (`docs/architecture.md` file listing, `managed/README.md` missing four new env-var knobs) — the recurring highest-volume pattern, directly parallel to PR #219 medium #1.
- Low #3: `learn_headless.main()` unconditionally returns 0 even on total curation failure, so the `[warn] … counter not reset` visibility that `learn.py --poll` gives operators doesn't fire on the new path.
- Low #4: routing to the new headless-learn path re-derives `AIR_REVIEW_MODE` from the environment instead of the already-computed `review_arch` value, so `--mode messages-api` passed without the matching env var silently mis-routes (production unaffected since GHA always sets the env var).
- Low #5: a "refused" curation (size-floor/fidelity guard rejection) isn't distinguished from a "failed" curation in the cadence-reset guard, so an all-refused run could still reset the counter.
- Low #6: no per-call timeout on the synchronous Anthropic client used by the 8-way thread pool — a single stalled stream could hold a thread for up to 600s.
- 8 total findings; 0 blockers.

PR #229 (feat(learn): cost/cache/token telemetry):
- Low #1: the 50%-off batch-pricing multiplier was applied uniformly to every cost row including the REVIEW-HISTORY regen row, which never goes through the Batch API — under-pricing that row by exactly 50% whenever `AIR_LEARN_BATCH=1`. A genuine correctness bug in cost accounting, not caught by the existing test suite.
- Low #2: new `[cost]`/`[learn] complete` log-line contract (parsed by air-stats) undocumented in README/CLAUDE.md — stale-doc pattern.

PR #234/#235 (fix(headless): stream-retry): Clean reliability fix, no blockers across either PR; the recurring doc-parity miss (new env vars missing from `managed/README.md`'s headless-knobs list) appeared again in #234 and was the only medium-weight finding of the pair — everything else was low/nit test-coverage and log-message polish, fully addressed in the #235 follow-up.

PR #238 (feat(cost): intro-aware Sonnet 5 pricing): No blockers across two review rounds; findings were a lighter-degree recurrence of the doc-parity pattern (new kill switch present in docs but not given its own dedicated section) plus a genuine but narrow accuracy gap — `analyze_cache_ttl.py` re-prices historical logs using today's date-dependent rate rather than the rate active at capture time, which only affects the tool's absolute dollar display, not its internal same-run TTL comparison.

PR #221 (fix(review): restore --respond footer): 6 low/nit findings, all fixed in re-review — a duplicated `RESPOND_HINT` string constant (single-sourced to `verdict.py` in the fix) and an unconditional footer-append on run-failed diagnostic bodies (gated on `review_extracted` in the fix).

PR #222 (fix(billing): preflight fail-fast): Fully clean across two independent review passes (a $0 solo pass and a full multi-agent pass) — the only clean PR in this window.

**Blocker count:** 2 new blockers in window (#218, #241; both resolved). Lifetime total: 25.

**Observations:** The 15 reviewed PRs in this window (#214–#243) are dominated by the **out-of-band/headless-learn build-out** (#224, #226, #227, #229, #231, #233, #243 — MA-independent curation, Batch API, telemetry, and finally the scheduled cron with the `AIR_LEARN_CRON_LIVE` single-flag go-live) and **headless-review hardening** (#234/#235 stream-retry, #238 pricing correction, #241 advisory mode). The stale-documentation pattern continued at a high rate (7 new occurrences, 119 cumulative) with the SAME shape recurring almost every PR in the headless-learn build-out: a new env-var knob ships without its README/architecture.md entry. The flow-routing pattern produced this window's more serious findings: PR #241's blocker (a kill switch silently inert because it was never added to the workflow's explicit env-forwarding list) is a new, sharper instance of a previously doc-only version of this same shape (PR #219's `AIR_RELATED_PRS` was merely undocumented, not non-functional) — worth flagging as the pattern's most consequential recurrence to date. PR #243's medium finding is the mirror-image gap: a flag scoped correctly in the cron but not in the review-side gate it pairs with.
