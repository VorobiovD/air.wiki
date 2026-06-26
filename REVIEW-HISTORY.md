# Review History — Auto-generated from PR Comments

Last generated: 2026-06-26
Most recent scan: 30 PRs (#191–#220); 10 had `## Code Review` comments (#197, #200, #204, #209, #214, #215, #217, #218, #219, #220).
Cumulative analysis window: ~163 merged PRs (57 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 112 | PR #220 | #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim, glob that replicates the miss, illustrative regex not covering listed shapes, untraceable quantitative claims, undocumented scope expansion, implementation gap vs. claimed scenario closure, imprecise inline comment misleading future maintainers) | 81 | PR #219 | #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 76 | PR #220 | #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #126, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp) | 52 | PR #219 | #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`, unanchored startswith selector, magic-number threshold literals, status-enum duplication across regex variants, duplicated module-level enumerations not imported from canonical source) | 49 | PR #220 | #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file) | 25 | PR #218 | #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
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

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 165 | #218, #158, #156, #155, #151, #150, #149, #148, #147, #146, #143, #142, #130, #126, #117, #51, #41, #40, #39, #38, #33, #30, #28, #27, #23, #20, #14 |
| `managed/headless.py` | 63 | #219, #209, #204, #200, #190, #189, #187 |
| `plugins/air/lib/verdict.py` | 21 | #220, #218, #217, #197 |
| `plugins/air/lib/tool_exec.py` | 18 | #187, #189 |
| `plugins/air/lib/agent_loop.py` | 9 | #204, #187, #189 |
| `managed/salvage_review.py` | 8 | #155 |
| `managed/session_runner.py` | 15 | #155, #154, #153, #152, #148, #143 |
| `managed/github_client.py` | 27 | #219, #217, #152, #146, #143, #130 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 5 | #189, #142 |
| `managed/render_store_to_wiki.py` | 11 | #119 |
| `managed/analyze_cache_ttl.py` | 4 | #204 |
| `plugins/air/commands/review.md` | 53 | #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
| `plugins/air/commands/review-solo.md` | 6 | #156 |
| `plugins/air/lib/solo_prompt.py` | 3 | #156 |
| `plugins/air/lib/verdict.py` | 5 | #158, #156 |
| `plugins/air/agents/ui-copy-reviewer.md` | 8 | #136, #134, #130 |
| `plugins/air/agents/code-reviewer.md` | 8 | #70 |
| `plugins/air/agents/review-verifier.md` | 8 | #70, #40 |
| `managed/setup.py` | 33 | #156, #152, #151, #148, #130, #74, #41, #23, #20, #14 |
| `managed/migrate_workspace_stores.py` | 5 | #152 |
| `managed/test-multiagent.py` | 6 | #152, #148 |
| `managed/test-headless.py` | 14 | #220, #218, #200, #190, #189, #187 |
| `plugins/air/lib/diff_hygiene.py` | 3 | #217 |
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #215, #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 26 | #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 38 | #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `CLAUDE.md` | 32 | #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
| `README.md` | 20 | #156, #150, #149, #148, #147, #146, #130, #70, #39, #34, #33, #30, #23, #22, #21, #20, #12 |
| `plugins/air/README.md` | 14 | #130, #70, #39, #34, #33, #30, #23, #21, #20, #12 |
| `managed/README.md` | 33 | #219, #209, #204, #200, #190, #155, #154, #150, #149, #148, #147, #146, #130, #41, #40, #38, #30, #28, #27, #21, #20, #14 |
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

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 609 | 24 | 0 | 57 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #220 | 2026-06-26 | feat(cli): wire #198 origin-anchor into the CLI re-review pin | VorobiovD | 8 | 0 | 2 |
| #219 | 2026-06-26 | feat(context): surface concurrent open PRs in managed/headless reviews | VorobiovD | 6 | 0 | 2 |
| #218 | 2026-06-26 | feat(verdict): #198 origin-anchor — un-poison round-3+ re-review chains | VorobiovD | 7 | 1 | 2 |
| #217 | 2026-06-26 | feat: share diff-hygiene with the CLI + SHA-validate the CLI gate | VorobiovD | 7 | 0 | 1 |
| #215 | 2026-06-25 | feat: remove experimental GitLab support (GitHub-only) | VorobiovD | 3 | 0 | 1 |
| #214 | 2026-06-25 | refactor: single-source the agents/*.md frontmatter parser | VorobiovD | 5 | 0 | 1 |
| #209 | 2026-06-25 | perf(headless): 5m cache TTL everywhere — fix default + retire the heavy→1h over-charge | VorobiovD | 8 | 0 | 1 |
| #204 | 2026-06-24 | perf(headless): auto cache-TTL by PR weight (5m default, 1h heavy) — ~17% cheaper writes | VorobiovD | 9 | 0 | 1 |
| #200 | 2026-06-23 | feat(headless): backfill a missing verdict on the already-reviewed-at-head skip | VorobiovD | 4 | 0 | 1 |
| #197 | 2026-06-23 | fix(verdict): stop re-review false-blocking already-fixed PRs | VorobiovD | 5 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #216, #213, #212, #211, #210, #208, #207, #206, #205, #203, #202, #201, #199, #198, #196, #195, #194, #193, #192, #191.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#191–#220): Ten PRs reviewed — all had at least one finding; no clean PRs in the window. One blocker in #218 (resolved before merge). PR #192 appears in the REVIEW.md stale-doc pattern from a prior session not captured in this history.

**Notable findings in current window's reviewed PRs:**

PR #218 (feat(verdict): origin-anchor — un-poison round-3+ re-review chains):
- Blocker #1: `_build_review_chain` applied `reversed()` based on a false docstring claim ("API returns newest-first, so reverse to oldest-first") while the per-issue endpoint always returns oldest-first (ascending by id). In production this inverted the chain: `find_origin` returned the newest anchor for a given finding number instead of the oldest, silently delivering wrong file-origin in multi-round PRs. Tests accidentally passed because the `_OA_COMMENTS` fixture ordered comments `[r2, r1]` with the same wrong assumption, and `reversed([r2, r1])` = `[r1, r2]` — accidentally correct. Real production input `[r1, r2]` would produce `[r2, r1]` — wrong.
- Medium #2: `_build_review_chain` failed open when bot identity unresolvable (`bots = frozenset()`): the `if bots and login not in bots: continue` guard short-circuits on an empty frozenset, admitting all comments regardless of author — opposite of `find_prior_review`'s fail-closed posture when `bot_login is None`.
- Low #3/#6: `startswith("## Code Review")` missing trailing `\n` (parity miss with `BOT_REVIEW_PREFIXES`); README and docs not updated for v2 origin-anchor.
- All 7 findings fixed in re-review; 1 new nit introduced.

PR #219 (feat(context): surface concurrent open PRs):
- Medium #1: `AIR_RELATED_PRS` kill switch absent from `managed/README.md` while every other default-ON kill switch has a dedicated operator section.
- Medium #2: sibling file `_github_paginate` call passed no `max_pages`, making the docstring's "BOUNDED" and README's "≤max_scan REST calls" claims inaccurate — actual worst-case is `max_scan × ceil(sibling_files / 100)` calls.
- Low #4: `fetch_related_prs` awaited sequentially after the 5-way gather despite having no dependency on any gather result.
- Finding #1 was NOT FIXED in re-review (section added but with wrong content — documented in the NOT FIXED annotation).

PR #220 (feat(cli): wire origin-anchor into CLI re-review pin):
- Low #1: `gh api --paginate --jq '[…]'` emits one array per page; `json.loads` on the concatenated output raised `JSONDecodeError` for paginated threads — the feature targeted long-lived PRs (exactly the ones that paginate), silently falling back to number-identity for the primary use case.
- All 7 actionable findings fixed in re-review; 1 new nit introduced.

PR #204 (perf(headless): auto cache-TTL):
- Medium #1 (stale docs): 3 new env vars absent from README; CLAUDE.md described retired 1h-default behavior.
- Medium #2 (fragile enumeration): `_HAIKU_LABELS` hardcodes tier snapshot — will silently misprice when Opus returns.
- Low #4: `_HEAVY_TTL_BYTES = 250 KB` unreachable after `_DIFF_CAP = 120 KB` truncation — byte arm of heavy predicate can never fire in practice.
- 9 total findings; 0 blockers.

PR #217 (feat: share diff-hygiene with the CLI):
- Low #1: `open("w")` truncates the diff file before the write succeeds — no atomic rename; a disk-full OSError leaves the file permanently empty.
- Nit #3: CLAUDE.md overstated CLI diff-hygiene as unconditional while all three review.md invocations are behind a best-effort guard.

PR #209 (perf(headless): 5m cache TTL everywhere):
- Medium #1/#2: README and CLAUDE.md still described the retired auto-1h behavior as the default after this PR changed defaults to 0 (opt-in disabled). Both files not in the diff.

PR #197 (fix(verdict): stop re-review false-blocking):
- Low #1: metadata-only diff segment (mode/permission change) sets `file_touched=True` with no code change, potentially triggering the cross-region exemption incorrectly.
- Low #3: CLI `review.md` Step 4 comment made the opposite claim from the managed docstring updated by this same PR (contradictory claims about GitHub's sort/direction behavior on the per-issue endpoint).

**Blocker count:** 1 new blocker in window (#218, resolved). Lifetime total: 24.

**Clean-PR counter status (current window):**
- All four active patterns (Aspirational, Flow routing, Stale doc, Fragile enumerations): findings present in multiple PRs across the window → clean counters remain 0.
- `Self-review author mismatch` (archived): no finding in window → remains at **51 clean** (unchanged from prior scan).

**Observations:** The 10 reviewed PRs in this window (#191–#220) span three main focus areas: (1) **headless build-out continuity** — performance tuning (cache-TTL, diff-hygiene sharing), correctness fixes (backfill verdict, false-blocking), and new features (UI/copy in P3, Codex in P3, related-PRs context); (2) **origin-anchor correctness** — PR #218 introduced the feature with a blocker (reversed chain order) and PR #220 wired it into the CLI; (3) **codebase hygiene** — GitLab removal (#215), frontmatter parser single-sourcing (#214).

The stale-documentation pattern continued at its highest-ever rate (16 new occurrences, 112 cumulative), driven by the headless build-out's rapid pace: each performance PR (cache-TTL: #204, #209) introduced new env vars without documentation and left older README/CLAUDE.md claims about defaults stale within the same merge. The aspirational-prose pattern also continued (8 new occurrences): the `_build_review_chain` docstring blocker in #218 is a new form — a false factual claim about API behavior that directly caused a correctness bug rather than merely misleading future maintainers.
