# Review History — Auto-generated from PR Comments

Last generated: 2026-08-05, HEAD 25b600c
Most recent scan: 30 merged PRs (#262–298); incremental fetch limited to the 10 PRs newer than the prior scan's #285 ceiling (#287, #288, #289, #290, #292, #293, #295, #296, #297, #298) — 9 of 10 had `## Code Review` comments (#289 is a release-please PR); older PRs in the 30-window retain their prior-scan data.
Cumulative analysis window: ~232 merged PRs (103 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 154 | PR #298 | #298, #297, #296, #295, #293, #293, #292, #292, #290, #288, #287, #287, #284, #281, #281, #280, #280, #278, #274, #270, #269, #269, #268, #266, #266, #266, #265, #259, #258, #257, #253, #249, #248, #247, #247, #244, #244, #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, "never over-match"/"only ever" claims that still leave a gap, undocumented scope expansion, implementation gap vs. claimed scenario closure) | 97 | PR #297 | #297, #290, #290, #284, #280, #278, #269, #268, #268, #268, #258, #257, #253, #248, #244, #244, #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 90 | PR #298 | #298, #293, #293, #287, #278, #269, #269, #268, #256, #244, #244, #244, #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex, string constant, or version-pin bound duplicated across files | 57 | PR #295 | #295, #283, #268, #264, #264, #247, #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted, new trust-boundary widening untested; recurring shape: component-tested, integration/wiring-untested) | 48 | PR #298 | #298, #297, #296, #293, #293, #284, #283, #280, #278, #268, #264, #264, #259, #259, #253, #248, #247, #245, #244, #244, #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag; regex-completeness gaps in a tag-defang mechanism; unauthenticated comment-selector trusted for gate-determining content) | 28 | PR #298 | #298, #269, #264, #256, #256, #245, #245, #245, #245, #245, #218, #187, #158, #148, #126, #41, #40, #28, #23 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 27 | PR #296 | #296, #295, #268, #268, #265, #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 17 | PR #298 | #298, #278, #244, #219, #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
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
| `managed/review.py` | 174 | #298, #293, #278, #268, #241, #224, #221, #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 93 | #297, #296, #293, #284, #278, #268, #259, #245, #241, #219, #209, #204, #200, #190, #189, #187 |
| `plugins/air/commands/review.md` | 78 | #278, #270, #269, #268, #264, #256, #255, #248, #244, #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `managed/github_client.py` | 39 | #278, #266, #264, #241, #219, #217, #152, #146, #143, #130 |
| `managed/README.md` | 46 | #292, #281, #278, #266, #265, #244, #243, #238, #234, #229, #224, #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/setup.py` | 36 | #268, #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `docs/architecture.md` | 45 | #298, #280, #280, #266, #257, #253, #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `CLAUDE.md` | 45 | #298, #293, #293, #292, #284, #281, #278, #274, #268, #267, #257, #248, #247, #244, #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `.air-checks.sh` | 13 | #264, #249, #248, #247, #151, #40, #39, #22 |
| `.github/workflows/managed-review.yml` | 30 | #265, #247, #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `plugins/air/agents/code-reviewer.md` | 12 | #280, #280, #269, #70 |
| `plugins/air/agents/review-verifier.md` | 11 | #269, #249, #248, #70, #40 |
| `plugins/air/agents/ui-copy-reviewer.md` | 9 | #269, #136, #134, #130 |
| `plugins/air/lib/agent_md.py` | 2 | #268 |
| `managed/test-agent-md.py` | 1 | #268 |
| `plugins/air/lib/env.py` | 3 | #287, #281, #261 |
| `managed/test-gate-orphan.py` | 1 | #264 |
| `docs/post-merge-smoke.md` | 1 | #258 |
| `managed/air-learn-cron.caller.yml.example` | 2 | #274 |
| `managed/learn_headless.py` | 10 | #298, #292, #229, #224 |
| `plugins/air/lib/agent_loop.py` | 29 | #290, #290, #284, #284, #281, #245, #238, #235, #234, #204, #187, #189 |
| `plugins/air/lib/verdict.py` | 35 | #293, #293, #244, #249, #248, #241, #221, #220, #218, #217, #197 |
| `plugins/air/lib/tool_exec.py` | 18 | #187, #189 |
| `managed/salvage_review.py` | 9 | #221, #155 |
| `managed/session_runner.py` | 17 | #297, #247, #155, #154, #153, #152, #148, #143 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 8 | #244, #244, #248, #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `managed/analyze_cache_ttl.py` | 4 | #204 |
| `plugins/air/commands/review-solo.md` | 10 | #270, #270, #270, #270, #156 |
| `plugins/air/lib/solo_prompt.py` | 4 | #221, #156 |
| `managed/migrate_workspace_stores.py` | 6 | #283, #152 |
| `managed/memory_store.py` | 3 | #298, #283 |
| `managed/test-memory-store-api.py` | 3 | #283 |
| `plugins/air/lib/tests/test_port_refactor_lens.py` | 2 | #280 |
| `managed/test-multiagent.py` | 7 | #297, #152, #148 |
| `managed/test-headless.py` | 15 | #296, #220, #218, #200, #190, #189, #187 |
| `managed/test-agent-loop.py` | 9 | #290, #290, #284, #245, #235, #234 |
| `managed/learn_cron.py` | 1 | #243 |
| `plugins/air/lib/diff_hygiene.py` | 4 | #278, #217 |
| `plugins/air/commands/learn.md` | 19 | #256, #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 21 | #287, #40, #39, #21, #18 |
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
| `managed/test-verdict.py` | 3 | #293, #249, #248 |
| `pyproject.toml` | 1 | #253 |
| `.github/workflows/managed-tests.yml` | 1 | #253 |
| `.github/workflows/drift-checks.yml` | 3 | #257 |
| `plugins/air/lib/meta.py` | 5 | #296, #295, #295, #295, #287 |
| `plugins/air/lib/tests/test_meta_store.py` | 1 | #295 |
| `plugins/air/lib/wiki_cap.py` | 1 | #292 |
| `managed/pattern_writer.py` | 2 | #298, #298 |
| `managed/test-pattern-writer.py` | 1 | #298 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 868 | 30 | 4 | 103 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #298 | 2026-08-04 | fix(learn): create author pattern files — nothing ever created the first one | VorobiovD | 7 | 1 | 3 |
| #297 | 2026-08-04 | fix(caps): close the rest of the max_tokens audit + meta pagination guards | VorobiovD | 3 | 1 | 2 |
| #296 | 2026-08-04 | fix(headless): give the verifier its own output budget (16K truncated a real review) | VorobiovD | 7 | 0 | 1 |
| #295 | 2026-08-04 | fix(meta): directory-shaped path_prefix — unbreaks the learn counter fleet-wide | VorobiovD | 7 | 0 | 1 |
| #293 | 2026-07-29 | feat(gate): explain a gating verdict in its own banner | VorobiovD | 8 | 0 | 2 |
| #292 | 2026-07-28 | fix(learn): unfreeze curation past the 32K output wall; size REVIEW.md's ceiling to its aggregate | VorobiovD | 3 | 0 | 1 |
| #290 | 2026-07-26 | fix(agent-loop): answer tool_use blocks regardless of stop_reason | VorobiovD | 5 | 0 | 2 |
| #288 | 2026-07-25 | fix(verifier): a project doc permitting an exposure is not a compensating control | VorobiovD | 2 | 0 | 1 |
| #287 | 2026-07-25 | feat(learn): per-repo learn cadence via AIR_LEARN_REVIEWS_THRESHOLD | VorobiovD | 3 | 0 | 2 |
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

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #289, #285, #282, #279, #277, #272, #271, #262.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#287–#298, 9 reviewed): no new 0-finding PR this window — cumulative clean-PR count holds at 4 (prior scan: #275, #263, #254, #222). 2 new blockers this window (#297, #298) — lifetime total rises 28→30. All four previously-active author patterns had a status change and their REVIEW.md counters/PR-ref windows/inline examples were bumped accordingly: `Aspirational comments and inaccurate-claim prose` 81→84 (new: #290, #297), `Flow routing gaps and symmetric-branch drift` 68→72 (new: #287, #293×2, #298), `Stale documentation references and metadata drift` 112→123 (new: #287×2, #288, #290, #292×2, #293×2, #295, #296, #297, #298). `Fragile inline enumerations and hardcoded counts in prompts` had no new occurrence this window (the ninth consecutive clean streak from the prior scan continued through all 9 newly-reviewed PRs) — its clean counter crossed `ARCHIVE_AT=10` after the very first of these (#287), so the entry is now tagged `(archived)` at `last 10 PRs: 10 clean` (frozen at the archive trigger point, matching the frozen-counter precedent set by `Self-review author mismatch`). `Self-review author mismatch` (archived): no finding this window, unchanged at 66 clean. Per-pattern clean-PR counters for the three still-active matched patterns reset to 0 except Aspirational, whose last occurrence was #297 — the one subsequent reviewed PR (#298) was clean for it, so it resets to `last 1 PRs: 1 clean`.

**Notable findings this window (newest 5 PRs with reviews):**

PR #298 (fix(learn): create author pattern files): 3 rounds, 1 blocker (round 1 only). The bootstrap/case-sensitivity fix itself is well-tested, but the new author-file **seed** step called `fetch_recent_review_bodies` with no `bot_login`, so any GitHub user's comment starting with `## Code Review` would be accepted as legitimate review history and permanently seed a create-only, later-trusted pattern file — fixed round 2 by threading the resolved bot identity through both fetch sites. A same-round medium (fix scoped only to the opt-in headless learn path, the default `full`-architecture managed `learn.py` retains the bootstrap gap) and a doc gap (`docs/architecture.md` missed while `CLAUDE.md`/`managed/README.md` were updated) both persisted unfixed through all 3 rounds as non-blocking.

PR #297 (fix(caps): close the rest of the max_tokens audit): 2 rounds, 1 blocker (round 1 only, fixed round 2). Removing `max_tokens` from `TERMINAL_SUCCESS` was meant to fail closed on a truncated verifier turn, but the only raise path was gated on empty captured output — the realistic case (substantial partial text already captured) fell through unchanged from pre-PR behavior; fixed round 2 with an explicit `truncated` flag independent of `not output`, backed by 3 new regression tests including the exact partial-text scenario.

PR #296 (fix(headless): give the verifier its own output budget): 7 findings, 0 blockers, 1 round. The verifier-budget fix itself is correct and well-tested, but the PR quietly bundled a second, undescribed fix (`meta.py` directory-shaped `path_prefix`) whose own new cross-module parity test never actually runs in CI (the module it imports needs the `anthropic` SDK, which the CI job that collects it doesn't install) — the exact class of drift this bundled fix exists to close could recur silently with a fully green pipeline.

PR #295 (fix(meta): directory-shaped path_prefix): 7 findings, 0 blockers, 1 round. Correct root-cause fix for the API's directory-shape constraint on `path_prefix`, with a genuine security improvement (the author login no longer reaches the query string at all); the fix newly makes a pre-existing, previously-unreachable pagination gap in the same two call sites practically reachable (an author beyond the API's first listing page would now be silently misreported as new).

PR #293 (feat(gate): explain a gating verdict in its own banner): 2 independent fresh-review rounds against evolving commits, 0 blockers. `append_gate_note`'s gate-safety invariant (never changes what the deterministic gate parses) is genuinely verified by dedicated tests in both rounds; the persistent gap in both rounds is that the CLI's `/air:review` never gets the new gate-note explanation — wired into `headless.py` and `review.py` but not into `verdict.py`'s `--normalize-banner` dispatch or `review.md` Step 12.

**Blocker count:** 2 new blockers this window (9 reviewed PRs, 10 in window total), both fixed by the next round within the same PR. Lifetime total: 30 (up from 28).

**Observations:** The zero-blocker streak broke this window after roughly 25 consecutive clean PRs (since PR #256, the prior 3-blocker PR): #297 and #298 each opened with 1 blocker, and both were fixed by the very next review round within the same PR — the gate itself held (no blocker ever reached merge), but it's the first live blocker in ~7 weeks of history. Both blockers share a shape: a fix's own inline comment or PR-body claim ("surfaces as `SpecialistSessionError` so the caller decides," "any GitHub user... intentional") overstated what the code actually did, only caught by a specialist re-deriving the claim against source rather than trusting it — reinforcing Aspirational/inaccurate-claim prose as the pattern to watch closest for gate-relevant (not just doc-quality) impact going forward. The "component-tested, integration-untested" shape (flagged as recurring in the prior two scans) continued: PR #293's `append_gate_note` wiring was flagged as integration-untested in both of its rounds, and PR #296's new cross-module parity test was confirmed to never actually run in CI — a new sub-shape (a regression test that looks like coverage but is silently skipped) worth watching if it recurs. A second operational quirk continues: PR #293 (2 rounds) again shows independent FRESH `## Code Review` passes against evolving commits with no `(Re-review)` chaining, so the same unwired CLI gate-note gap was flagged twice rather than tracked once to resolution — the same shape noted for PR #280/#284 in the prior scan.
