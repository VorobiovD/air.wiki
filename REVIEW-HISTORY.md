# Review History — Auto-generated from PR Comments

Last generated: 2026-09-08, HEAD 826083e
Most recent scan: 30 merged PRs (#275–307); incremental fetch limited to the 3 PRs newer than the prior scan's #304 ceiling (#305, #306, #307) — all 3 had `## Code Review` comments; older PRs in the window retain their prior-scan data.
Cumulative analysis window: ~241 merged PRs (112 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 158 | PR #307 | #307, #305, #301, #301, #298, #297, #296, #295, #293, #293, #292, #292, #290, #288, #287, #287, #284, #281, #281, #280, #280, #278, #274, #270, #269, #269, #268, #266, #266, #266, #265, #259, #258, #257, #253, #249, #248, #247, #247, #244, #244, #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, "never over-match"/"only ever" claims that still leave a gap, undocumented scope expansion, implementation gap vs. claimed scenario closure) | 98 | PR #300 | #300, #297, #290, #290, #284, #280, #278, #269, #268, #268, #268, #258, #257, #253, #248, #244, #244, #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 90 | PR #298 | #298, #293, #293, #287, #278, #269, #269, #268, #256, #244, #244, #244, #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex, string constant, or version-pin bound duplicated across files | 60 | PR #307 | #307, #306, #303, #295, #283, #268, #264, #264, #247, #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted, new trust-boundary widening untested; recurring shape: component-tested, integration/wiring-untested) | 50 | PR #307 | #307, #305, #298, #297, #296, #293, #293, #284, #283, #280, #278, #268, #264, #264, #259, #259, #253, #248, #247, #245, #244, #244, #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag; regex-completeness gaps in a tag-defang mechanism; unauthenticated comment-selector trusted for gate-determining content) | 28 | PR #298 | #298, #269, #264, #256, #256, #245, #245, #245, #245, #245, #218, #187, #158, #148, #126, #41, #40, #28, #23 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure; local git-subprocess absence-vs-lookup-failure ambiguity) | 29 | PR #307 | #307, #307, #296, #295, #268, #268, #265, #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Ledger/pin trust-widening logic credits FIXED on insufficient evidence (basename-only touched-file match, forged/ambiguous author-date or blob-absence evidence) | 4 | PR #307 | #307, #307, #305 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 19 | PR #307 | #307, #306, #298, #278, #244, #219, #189, #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` / dead variable instructions | 17 | PR #268 | #268, #265, #217, #217, #215, #154, #152, #147, #134, #119, #74, #51, #40, #39, #14 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors not tied to the emitted template line | 10 | PR #264 | #264, #249, #248, #40, #39, #22 |
| Headless sandbox git-path bypass (plain path arg, magic pathspec `:(glob)`/`:(icase)`, wildcard pathspec `*.key`/`.e??`, `--no-index` flag outside deny list, reversed fnmatch comparison direction, tool-output tag escape) | 8 | PR #187 | #187 |
| Token-bearing wiki URL leaks through subprocess error paths (CalledProcessError cmd list, TimeoutExpired __str__) | 5 | PR #189 | #189, #39, #23 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 5 | PR #39 | #39, #38, #36, #14 |
| Missing HTTP status / response validation before parsing | 5 | PR #23 | #23, #14, #11 |
| Imports / module-level side effects (inline imports, atexit/signal at import time, unused imports, shadowed names) | 4 | PR #40 | #40, #39, #14 |
| Bash precedence / quoting / empty-subshell guard in shell chains | 5 | PR #306 | #306, #70, #40, #30, #22 |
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
| `managed/review.py` | 180 | #307, #307, #307, #307, #300, #300, #298, #293, #278, #268, #241, #224, #221, #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 96 | #300, #300, #300, #297, #296, #293, #284, #278, #268, #259, #245, #241, #219, #209, #204, #200, #190, #189, #187 |
| `plugins/air/commands/review.md` | 80 | #307, #300, #278, #270, #269, #268, #264, #256, #255, #248, #244, #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `managed/github_client.py` | 41 | #307, #307, #278, #266, #264, #241, #219, #217, #152, #146, #143, #130 |
| `managed/README.md` | 47 | #307, #292, #281, #278, #266, #265, #244, #243, #238, #234, #229, #224, #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
| `managed/setup.py` | 36 | #268, #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `docs/architecture.md` | 45 | #298, #280, #280, #266, #257, #253, #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `CLAUDE.md` | 48 | #305, #301, #301, #298, #293, #293, #292, #284, #281, #278, #274, #268, #267, #257, #248, #247, #244, #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `.air-checks.sh` | 14 | #306, #264, #249, #248, #247, #151, #40, #39, #22 |
| `.github/workflows/managed-review.yml` | 32 | #306, #306, #265, #247, #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `plugins/air/agents/code-reviewer.md` | 12 | #280, #280, #269, #70 |
| `plugins/air/agents/review-verifier.md` | 11 | #269, #249, #248, #70, #40 |
| `plugins/air/agents/ui-copy-reviewer.md` | 9 | #269, #136, #134, #130 |
| `plugins/air/lib/verdict.py` | 43 | #307, #305, #303, #303, #303, #300, #300, #300, #293, #293, #244, #249, #248, #241, #221, #220, #218, #217, #197 |
| `plugins/air/lib/agent_md.py` | 2 | #268 |
| `managed/test-agent-md.py` | 1 | #268 |
| `managed/test-headless.py` | 16 | #307, #296, #220, #218, #200, #190, #189, #187 |
| `managed/test-verdict.py` | 5 | #305, #303, #293, #249, #248 |
| `plugins/air/lib/env.py` | 3 | #287, #281, #261 |
| `managed/test-gate-orphan.py` | 1 | #264 |
| `docs/post-merge-smoke.md` | 1 | #258 |
| `managed/air-learn-cron.caller.yml.example` | 2 | #274 |
| `managed/learn_headless.py` | 11 | #301, #298, #292, #229, #224 |
| `plugins/air/lib/agent_loop.py` | 30 | #301, #290, #290, #284, #284, #281, #245, #238, #235, #234, #204, #187, #189 |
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
| `managed/test-agent-loop.py` | 10 | #301, #290, #290, #284, #245, #235, #234 |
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
| VorobiovD | 910 | 30 | 5 | 112 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #307 | 2026-08-25 | feat(pin): temporal anchor — un-poison the carry-forward ledger on rebased branches | VorobiovD | 8 | 0 | 3 |
| #306 | 2026-08-20 | fix(preflight): ground the reviewer-PAT warning in the token's own identity | VorobiovD | 5 | 0 | 2 |
| #305 | 2026-08-20 | fix(pin): credit a cross-region fix when a finding cites a dotfile path | VorobiovD | 4 | 0 | 2 |
| #304 | 2026-08-18 | docs(learn): record that AIR_LEARN_BATCH is cron-only by design | VorobiovD | 0 | 0 | 1 |
| #303 | 2026-08-13 | fix(pin): stop the banner contradicting its own carry-forward ledger | VorobiovD | 6 | 0 | 2 |
| #302 | 2026-08-12 | fix(rereview): find a prior review across rotated bot accounts | VorobiovD | 2 | 0 | 1 |
| #301 | 2026-08-12 | fix(agent-loop): retry a MID-STREAM overload, not just one at request init | VorobiovD | 7 | 0 | 5 |
| #300 | 2026-08-11 | fix(gate): stop a floored exposure reading as "No blockers" + CHANGES_REQUESTED | VorobiovD | 8 | 0 | 5 |
| #299 | 2026-08-05 | fix(learn): unfreeze author-file curation and populate the bot-login allowlist | VorobiovD | 4 | 0 | 1 |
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

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #289, #285, #282, #279, #277.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#305–#307, 3 reviewed): 0 new 0-finding PRs this window — cumulative clean-PR count holds at 5. No new blockers this window — lifetime total holds at 30. Two previously-active author-pattern counters were bumped for new occurrences, one new pattern was created, and two clean streaks were extended: `Stale documentation references and metadata drift` 125→127 (new: #305, #307), clean-streak reset to `last 0 PRs: 0 clean` (broken twice in this 3-PR window). `Aspirational comments and inaccurate-claim prose` had no new occurrence — its clean-PR streak extended 4→7 across all 3 newly-reviewed PRs, crossing the `DECLINE_AT=5` threshold after #306; now tagged `(declining)` at `last 7 PRs: 7 clean`. `Flow routing gaps and symmetric-branch drift` also had no new occurrence — its already-declining streak extended 6→9; one more clean PR triggers archive at 10. **New pattern created:** `Ledger/pin trust-widening logic under-verifies evidence before crediting FIXED` (4x: #305, #307×3) — three related-but-distinct evidence-reliability gaps in the carry-forward/pin mechanism's newer trust-widening code (basename-only crediting, forged temporal-anchor dates, ambiguous blob-absence detection), all caught pre-merge, none gating.

**Notable findings this window (all 3 reviewed PRs):**

PR #307 (feat(pin): temporal anchor — un-poison the carry-forward ledger on rebased branches): 3 rounds, 0 blockers, 8 findings round 1. Adds a v4 fallback for the carry-forward ledger when a rebase/force-push breaks SHA ancestry, using author-date evidence instead. Round 1 found the eligibility check didn't require the qualifying commit to actually introduce the surviving hunk (metadata-forgery gap) and a stale `managed/README.md` fallback claim contradicted by the PR's own headline change — both fixed round 2 with a blob-sha content check and a full doc section. Round 2's fix introduced its own new medium (HEAD-side blob lookup couldn't distinguish "confirmed absent" from "lookup failed," biasing toward false credit) — fixed round 3 with a three-state absent/changed/lookup-failed split. Round 2 is also notable for the carry-forward reconciliation mechanism (`air-pin-reconcile`) catching and re-inserting 2 findings the round's own draft had silently dropped, before the comment was finalized — the self-check that this repo's ledger hardening exists to provide worked as designed. Two low-severity items (locale-dependent git-error-text matching, duplicate `git log` invocation) remained open at round 3 as accepted low-risk carry-forward.

PR #306 (fix(preflight): ground the reviewer-PAT warning in the token's own identity): 2 rounds, 0 blockers, 5 findings round 1. Replaces an `expected_reviewer`-empty heuristic with an actual `GET /user` identity check. Round 1's sole medium — the new `curl | jq` pipeline could hard-fail the whole CI step under `bash -eo pipefail` on a transient network error, exactly contradicting the PR's own "say nothing rather than guess" design goal — fixed round 2 by splitting the pipe into independently-guarded statements mirroring the sibling `/repos` probe's existing shape.

PR #305 (fix(pin): credit a cross-region fix when a finding cites a dotfile path): 2 rounds, 0 blockers, 4 findings round 1. Fixes the prose path-extractor regex rejecting leading-dot paths (e.g. `.github/**`), which was silently losing the cross-region exemption for every CI/CD finding. Round 1 found the accompanying basename-uniqueness widening was blind to the finding's own anchor path (a coincidental same-basename touched file elsewhere could falsely credit a hallucinated FIXED) and that `CLAUDE.md:116` still documented the pre-fix "bare basenames excluded" rule — both fixed round 2 by reverting to exact full-path matching only and correcting the doc.

**Blocker count:** 0 new blockers this window (3 reviewed PRs) — the zero-blocker streak (started after #298) continues through 9 reviewed PRs. Lifetime total: 30 (unchanged).

**Observations:** This window's dominant theme is the v4 temporal-anchor feature (#307) and its immediate predecessor (#305) both extending the carry-forward/pin ledger's trust-widening logic, and both needing 2-3 rounds to close real (non-gating) evidence-reliability gaps in that widening — enough of a recurring shape across two related PRs to warrant a new tracked author pattern rather than filing each as a one-off. None of the three gaps were rated blocker: each requires either deliberate metadata forgery or a rare local failure condition, and the LLM verifier's independent source read remains the final backstop in every case — but the pattern is worth watching as more evidence classes are added to this mechanism. PR #307 round 2 is also a useful data point for the carry-forward reconciliation mechanism itself: it caught its own draft's silently-dropped findings before the comment posted, which is exactly the self-check this repo invested in after earlier carry-forward numbering collisions (PR #256). Two long-running clean streaks (`Aspirational comments`, `Flow routing gaps`) both extended through this window with no recurrence, with `Flow routing gaps` now one clean PR from its 10-PR archive threshold.
