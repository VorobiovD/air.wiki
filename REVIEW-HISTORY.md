# Review History — Auto-generated from PR Comments

Last generated: 2026-06-21
Most recent scan: 30 PRs (#157–#186); 1 had `## Code Review` comments (#158).
Cumulative analysis window: ~130 merged PRs (44 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 93 | PR #156 | #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 69 | PR #158 | #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #126, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, dead signal-token detection, "no production credentials" + full secret inheritance, prompt-instruction "mirrors" claim, glob that replicates the miss, illustrative regex not covering listed shapes, untraceable quantitative claims, undocumented scope expansion, implementation gap vs. claimed scenario closure, imprecise inline comment misleading future maintainers) | 69 | PR #158 | #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp) | 48 | PR #155 | #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` / `BOT_REVIEW_PREFIXES`, `_PRIOR_STATUS_RE`, `CARRY_FORWARD_THRESHOLD`, unanchored startswith selector, magic-number threshold literals, status-enum duplication across regex variants) | 42 | PR #158 | #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file) | 17 | PR #156 | #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style) | 20 | PR #155 | #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Two-phase API loops with redundant fetches / re-implemented shared function | 12 | PR #152 | #152, #148, #146, #134, #126, #51, #40, #28, #23, #11 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector | 15 | PR #158 | #158, #148, #126, #41, #40, #28, #23 |
| Single-call-site wrappers / one-line passthroughs / single-use aliases / dead `try/except` / dead `continue` | 12 | PR #154 | #154, #152, #147, #134, #119, #74, #51, #40, #39, #14 |
| Pre-commit hook bypass coverage / cross-shell portability / generic `.air-checks.sh` anchors | 7 | PR #40 | #40, #39, #22 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 5 | PR #39 | #39, #38, #36, #14 |
| Missing HTTP status / response validation before parsing | 5 | PR #23 | #23, #14, #11 |
| Token-bearing wiki URL leaks through subprocess error paths | 4 | PR #39 | #39, #23 |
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
| `managed/salvage_review.py` | 8 | #155 |
| `managed/session_runner.py` | 15 | #155, #154, #153, #152, #148, #143 |
| `managed/github_client.py` | 24 | #152, #146, #143, #130 |
| `managed/verdict.py` | 18 | #158, #155, #143 |
| `managed/prompts.py` | 3 | #142 |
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
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 25 | #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 34 | #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `CLAUDE.md` | 22 | #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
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
| VorobiovD | 499 | 15 | 0 | 44 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #158 | 2026-06-14 | feat: deterministic re-review severity-pin + deferred-findings ledger | VorobiovD | 9 | 1 | 1 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #186, #185, #184, #183, #182, #181, #180, #179, #178, #177, #176, #175, #174, #173, #172, #171, #170, #169, #168, #167, #166, #165, #164, #163, #162, #161, #160, #159, #157.

**PRs reviewed since last scan (entered timeline this pass):**

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #156 | 2026-06-13 | feat: CLI solo mode — one Fable agent, six lenses, advisory-first | VorobiovD | 9 | 0 | 1 |
| #155 | 2026-06-12 | fix(managed): incident fixes — non-UTF-8 crash, interrupt-on-cancel, orphan salvage | VorobiovD | 13 | 0 | 2 |
| #154 | 2026-06-12 | fix(managed): real-time decision logs + session attribution; generic multi-reviewer docs | VorobiovD | 6 | 0 | 1 |
| #152 | 2026-06-11 | fix(managed): keep coordinator delegation alive on enforcing runtimes | VorobiovD | 12 | 0 | 2 |
| #151 | 2026-06-11 | feat: one verdict-gating contract for CLI and managed | VorobiovD | 2 | 0 | 1 |
| #150 | 2026-06-11 | feat(ci): pass AIR_MULTIAGENT caller variable through to the driver | VorobiovD | 3 | 0 | 1 |
| #149 | 2026-06-11 | fix(managed): A/B-surfaced fixes — watchdog attribution, capped-overlap guard, UI fail-open | VorobiovD | 3 | 0 | 1 |
| #148 | 2026-06-11 | feat(managed): multiagent workspace-handoff behind AIR_MULTIAGENT | VorobiovD | 9 | 1 | 2 |

Note: #153 ("fix(managed): ops hardening — real-time logs, session attribution, fleet PAT rotation") was reviewed (9 findings, 0 blockers) but not merged — excluded from lifetime totals.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

**New PRs since last scan (#147), now entering cumulative tables:**

- **#148** — 9 findings, 1 blocker. Findings: heredoc-delimiter injection blocker (base64-encode context blobs fix); WORKSPACE-HANDOFF TURN 0 idle races terminal condition (async lifecycle); solo+MA creates air-coordinator-ma ignoring AIR_REVIEW_MODE (flow routing); docs/architecture.md not updated (stale doc); test docstring claims coverage it doesn't provide (aspirational + test coverage); unattributed thread event silently drops (API failure); redundant coordinator_file parse in step 4b (two-phase redundant); PEP 8 nit; constant vs string literal in test. Iterations: 2 (blocker resolved via `_mint_heredoc_sentinel`).

- **#149** — 3 findings, 0 blockers. Findings: UI fail-open guard applied to dead `_diff_touches_ui` helper — production inline dispatch in `run_review` unaffected (flow routing); residual cap gap + inaccurate test comment overstating precomp reliability (aspirational + stale doc); stale dispatch comment + README omission (stale doc). Iterations: 1.

- **#150** — 3 findings, 0 blockers. Findings: workflow comment claims completed A/B while CLAUDE.md/README say pending (aspirational + stale doc); README multiagent section omits Settings → Variables enablement path (stale doc); redundant `|| ''` fallback (nit). Iterations: 1.

- **#151** — 2 findings, 0 blockers. Findings: AIR_PLUGIN_ROOT guard placed after the command it protects — silent skip without `set -e` (flow routing / guard placement); Check E drift loop omits FIXED from status enumeration (symmetric branch / single source of truth). Iterations: 1.

- **#152** — 12 findings (3 round 1 + 9 round 2 fresh review), 0 blockers. Round 1 (commit 122ff2a): wrong cursor style in `_paginate` (API / two-phase); redundant `_stores()` calls in migration loop (efficiency); stale `(MA)` qualifier. Round 2 (commit ccf5e06): `_read()` called before sha skip-check (efficiency / two-phase); missing beta header on Anthropic clients (API correctness); CLAUDE.md/wiki not updated (stale doc); org name in public repo (disclosure); named-tool vocabulary hardcoded without test (single source of truth + test coverage); default_config security-check not updated (stale doc); plus improvements and pre-existing. Iterations: 2.

- **#154** — 6 findings, 0 blockers. Findings: `build_session_metadata` silently drops `repo=""` (API failure edge case); `[promote]` listed as stdout beneficiary but all prints go to stderr (aspirational — reproduced verbatim from #153); setup.py comment misidentifies IPC mechanism (aspirational — reproduced verbatim from #153); docstring asserts unverified external-product behaviour (aspirational); `create_kwargs` side-dict for one kwarg (single-call-site); docs reference "other 3 repos" (stale doc). Iterations: 1.

- **#155** — 13 findings (3 round 1 + 10 round 2 new), 0 blockers. Round 1 (commit 1d2ecf7): docstring overstates "only content lines" (aspirational); symmetric `compute_diff_check_warnings` fix no regression test (flow routing / test coverage); churn assertion proves only "didn't raise" (test coverage). Round 2 (commit a860367) new findings: empty body causes 422 on REQUEST_CHANGES in salvage (API failure); active-session guard uses literal "running" vs TERMINAL_SESSION_STATUSES (single source of truth); conflict-marker backstop absent from salvage verdict path (flow routing); `_shutdown_started` never reset (async lifecycle); plus 6 more low/nit. Iterations: 2.

- **#156** — 9 findings, 0 blockers. Findings: docs/architecture.md not updated (stale doc, 3 instances: commands tree, lib tree, assemble_solo_prompt move); version strings claim v1.31.0 while manifest 1.29.0 (stale doc + aspirational); root README not updated (stale doc); solo_prompt.py has no test file (test coverage); _split_frontmatter duplicated (single source of truth); else branch no exit (flow routing); --gate without --solo no guard (flow routing / unguarded combo); --solo auto-degrades silently (flow routing); CLI solo agent without restricted toolset (tool minimality). Iterations: 1.

- **#158** — 9 findings, 1 blocker. Findings: spoofable prior body via un-scoped `## Code Review` selector with no `user.login` filter (blocker — control-plane); resurrected findings appended after `Reviewed at:` footer (low); CLI severity-pin fails open on exception (low — flow routing); `_PRIOR_STATUS_LINE_RE` duplicates status enum without cross-file test (low — single source of truth); no guard for malformed prior bodies (low — test coverage); plus 4 more low/nit covering strength/pre-existing matters. Iterations: 1.

**Blocker count:** 2 new blockers (#148 heredoc injection, #158 spoofable control-plane). Lifetime total: 15.

**Clean-PR counter corrections (this pass):**
- `Aspirational comments and inaccurate-claim prose`: findings in #148, #149, #150, #154, #155, #156, #158 → clean counter remains 0.
- `Flow routing gaps and symmetric-branch drift`: findings in #148, #149, #151, #155, #156, #158 → clean counter remains 0.
- `Stale documentation references and metadata drift`: findings in #148, #149, #150, #152, #154, #155, #156 → clean counter remains 0.
- `Fragile inline enumerations and hardcoded counts in prompts` (archived): no hardcoded-count-in-prompt finding in PRs #148–#158 → counter advances from 18 to **27 clean**. REVIEW.md updated.
- `Self-review author mismatch` (archived): no finding in PRs #148–#158 → counter advances from 40 to **49 clean**. REVIEW.md updated.

**Observations:** The new PRs (#148–#158) continue the established pattern of every reviewed PR triggering all three active author patterns simultaneously. The blocker rate held at ~2 blockers per 9 reviewed PRs (comparable to the ~13/35 = 37% rate historically; both new blockers were in different PRs). `managed/salvage_review.py` is a new high-finding file (8 findings in its first review), consistent with new orchestrator modules entering the hot-spot list on debut. The flow-routing pattern now includes the salvage verdict path as a recurring miss point: conflict-marker backstop absent (#155), active-session guard using a literal string instead of the shared constant (#155), and CLI severity-pin failing open on exception (#158) all follow the "managed fix lands, CLI path unaddressed" shape first seen in PR #51.
