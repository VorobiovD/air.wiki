# Review History — Auto-generated from PR Comments

Last generated: 2026-07-07, HEAD 69fcec0
Most recent scan: 29 PRs (#221–#253); 15 had `## Code Review` comments (#221, #222, #224, #229, #234, #235, #238, #241, #243, #244, #245, #247, #248, #249, #253).
Cumulative analysis window: ~191 merged PRs (72 with review comments) — tables aggregate across history.

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 127 | PR #253 | #253, #249, #248, #247, #247, #244, #244, #243, #243, #238, #234, #229, #224, #224, #220, #219, #218, #217, #215, #214, #214, #214, #209, #209, #209, #204, #204, #200, #200, #197, #190, #187, #156, #155, #154, #152, #150, #149, #148, #147, #146, #142, #136, #130, #126, #122, #117, #74, #70, #51, #41, #40, #39, #38, #36, #34, #33, #30, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Aspirational / inaccurate prose (cost claims, docstring promises, comments overstating guarantees, stale rationale, "never over-match"/"only ever" claims that still leave a gap, undocumented scope expansion, implementation gap vs. claimed scenario closure) | 86 | PR #253 | #253, #248, #244, #244, #241, #219, #218, #217, #217, #204, #204, #197, #197, #190, #189, #187, #158, #156, #155, #154, #153, #150, #149, #148, #147, #146, #143, #142, #136, #134, #130, #126, #124, #122, #117, #104, #74, #70, #51, #41, #40, #39, #38, #34, #30, #28, #22, #21, #20, #14 |
| Symmetric-branch / flow-routing / bash↔Python path-parity / managed↔CLI parity gap | 83 | PR #244 | #244, #244, #244, #243, #241, #241, #224, #220, #219, #218, #217, #187, #158, #156, #155, #151, #149, #148, #146, #143, #136, #130, #119, #117, #74, #70, #51, #40, #39, #38, #33, #28, #23, #22, #21, #20, #18, #14, #12, #11 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup, blocking call on event loop, `open_threads` decrement missing terminal events, non-idempotent POST retried on timeout, `create_task` lazy-start and loop never yielded during precomp, synchronous SDK client with no per-call timeout under a thread pool) | 53 | PR #224 | #224, #219, #190, #189, #187, #155, #152, #148, #147, #143, #117, #41, #40, #38, #27, #23, #14 |
| Hardcoded counts / pinned strings / shared regex, string constant, or version-pin bound duplicated across files | 52 | PR #247 | #247, #241, #221, #220, #218, #204, #187, #158, #156, #155, #152, #151, #148, #146, #142, #130, #51, #41, #40, #39, #38, #36, #28, #27, #23, #22, #21, #20, #14, #12 |
| Test coverage gap (race not covered, new helper without unit test, looser-than-necessary assertion, store-read branch untested, integration paths untested, new lib module without dedicated test file, log/telemetry line exercised but never asserted, new trust-boundary widening untested) | 34 | PR #253 | #253, #248, #247, #245, #244, #244, #243, #235, #234, #218, #217, #214, #209, #204, #190, #187, #156, #155, #152, #148, #147, #143, #136, #134, #130, #126, #119, #117, #40, #39 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit / mid-pagination errors / truncation-silenced, fail-open debug path, wrong cursor style, headless exits 0 on failure) | 22 | PR #218 | #218, #187, #155, #154, #152, #148, #143, #126, #119, #40, #39, #38, #30, #28, #20, #14 |
| Untrusted input not escaped / not bounded / spoofable control-plane comment / new injection vector (PR diff / tool output in XML wrapper tag; regex-completeness gaps in a tag-defang mechanism) | 23 | PR #245 | #245, #245, #245, #245, #245, #218, #187, #158, #148, #126, #41, #40, #28, #23 |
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
| CI workflow permissions / `persist-credentials` / concurrency / `cancel-in-progress` verdict-mid-flight | 3 | PR #51 | #51, #36 |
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
| `plugins/air/commands/review.md` | 55 | #248, #244, #220, #217, #215, #158, #156, #151, #130, #51, #40, #39, #33, #30, #22, #21, #20, #18, #12, #11, #8 |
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
| `plugins/air/commands/learn.md` | 18 | #39, #22, #21, #11 |
| `plugins/air/commands/review-self.md` | 20 | #40, #39, #21, #18 |
| `plugins/air/commands/review-respond.md` | 19 | #215, #136, #130, #70, #40, #33, #21, #18 |
| `.github/workflows/managed-review.yml` | 28 | #247, #241, #190, #150, #148, #143, #122, #51, #41, #38, #36, #33, #30, #23, #14 |
| `.github/workflows/air-review.yml` | 3 | #41 |
| `docs/architecture.md` | 40 | #253, #224, #218, #214, #190, #156, #152, #148, #130, #70, #41, #40, #38, #36, #34, #33, #30, #23, #22, #21, #20 |
| `docs/improvement-roadmap.md` | 11 | #154, #153, #104, #51 |
| `CLAUDE.md` | 35 | #248, #247, #244, #220, #218, #217, #214, #209, #209, #204, #189, #187, #156, #152, #150, #146, #41, #40, #39, #36, #34, #22, #21, #20, #18, #14 |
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

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 691 | 25 | 1 | 72 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #253 | 2026-07-07 | chore(ci): auto-collect all managed test suites (test-gate-orphan was never run) | VorobiovD | 3 | 0 | 2 |
| #249 | 2026-07-07 | fix(gate-safety): tighten Blockers-suffix regex + close the CHK-I substring hole | VorobiovD | 2 | 0 | 1 |
| #248 | 2026-07-07 | fix(gate-safety): count blockers under a decorated heading; lock gate anchors both ways | VorobiovD | 5 | 0 | 1 |
| #247 | 2026-07-07 | fix(security): trust-gate + de-secret the pre-commit hook; pin CI deps | VorobiovD | 8 | 0 | 2 |
| #245 | 2026-07-03 | fix(headless,security): defang the untrusted-tool-output wrapper tag | VorobiovD | 5 | 0 | 3 |
| #244 | 2026-07-03 | fix(rereview): honor cross-FILE fixes + annotate FIXED->NOT FIXED rewrites | VorobiovD | 11 | 0 | 3 |
| #243 | 2026-07-02 | feat(learn): AIR_LEARN_CRON_LIVE — cron as sole learn executor | VorobiovD | 5 | 0 | 2 |
| #241 | 2026-07-02 | feat(review): AIR_NO_APPROVE advisory mode + AGENTS.md fallback | VorobiovD | 9 | 1 | 3 |
| #238 | 2026-07-01 | feat(cost): intro-aware Sonnet 5 pricing in cost telemetry | VorobiovD | 4 | 0 | 2 |
| #235 | 2026-06-30 | fix(headless): address review nits on the stream-retry | VorobiovD | 3 | 0 | 1 |
| #234 | 2026-06-30 | fix(headless): retry transient mid-stream disconnects instead of dying | VorobiovD | 7 | 0 | 1 |
| #229 | 2026-06-28 | feat(learn): cost/cache/token telemetry for headless learn | VorobiovD | 6 | 0 | 1 |
| #224 | 2026-06-28 | feat(learn): MA-independent headless learn + CLI store-awareness | VorobiovD | 8 | 0 | 1 |
| #222 | 2026-06-27 | fix(billing): preflight fail-fast on the "specified API usage limits" cap | VorobiovD | 0 | 0 | 1 |
| #221 | 2026-06-26 | fix(review): restore the --respond footer on managed/headless/solo reviews | VorobiovD | 6 | 0 | 2 |

PRs in the analysis window with **no review comments** (chore / release / ci / docs passes that bypassed review, or fix PRs that merged without a review round): #242, #240, #239, #237, #236, #233, #232, #231, #230, #228, #227, #226, #223, #216.

## Reconciliation

Cross-checked Author Trends "Clean PRs" against REVIEW.md author-pattern counters.

Current window (#221–#253): 15 PRs reviewed; PR #222 remains the only fully clean PR in the window (carried from the prior scan, itself unchanged). No new blockers this window's newest 6 PRs (#244, #245, #247, #248, #249, #253) — all 0 blockers across every round. All four active author patterns (Aspirational, Flow routing, Stale doc, Fragile enumerations) had at least one new occurrence in the newest 6 PRs, so their clean-PR counters correctly stay at 0. `Self-review author mismatch` (archived): no finding in window → counter advanced from 60 to 66 clean (6 more PRs reviewed since the last scan with no recurrence — REVIEW.md updated to match).

**Notable findings in the newest 6 PRs:**

PR #244 (fix(rereview): honor cross-FILE fixes): 11 findings across 3 rounds, 0 blockers. The round-1/round-2 cycle repeatedly found the same shape at a smaller radius each time — suffix-match too loose (round 1) → tightened to exact-match (round 3), and prompts.py's cross-FILE instruction landing unscoped by round while the deterministic backstop only covered round 2 (round 2) → backstop extended to round-3+ (round 3). A genuine multi-round convergence to a correct, well-tested fix, but a strong instance of "the fix's own claim about itself doesn't fully hold" recurring three times in one PR.

PR #245 (fix(headless,security): defang wrapper tag): 5 findings across 3 review passes (initial, re-review, and a third fresh pass at the same commit), 0 blockers. Confirmed and corrected: the wiki/pattern-store's own description of the PR #187 tool-output escaping mechanism was inaccurate — no `.replace()`-based fix ever shipped in `tool_exec.py`; the real fix is this PR's regex-based `_defang_control_tags` in `agent_loop.py`. Also surfaced a real, still-open gap: `managed/headless.py`'s two verifier-facing `<untrusted-tool-output>` wraps remain completely unescaped — flagged pre-existing/high-severity impact since it sits upstream of the gate-driving verifier. (REVIEW.md, PROJECT-PROFILE.md, and GLOSSARY.md corrected this session per the finding.)

PR #247 (fix(security): trust-gate the pre-commit hook): 8 findings across 2 rounds, 0 blockers. Ships a genuine security feature (script trust marker + secret-free custom-script env) but repeats the project's highest-volume pattern immediately: the new trust-gate behavior wasn't reflected in the hook's own docstring, README, or CLAUDE.md at the same commit. Also flagged: trust is scoped to the repo path, not script content, so a later swap of a trusted `.air-checks.sh` auto-runs with no re-prompt (open design gap, not fixed this PR).

PR #248 / #249 (fix(gate-safety): decorated-heading + suffix-regex hardening): Two same-day PRs hardening the blocker-counting gate against heading-decoration fail-open ("H5"). Together found and fixed a substring-collision hole in the new CHK-I positive lock, a suffix-regex gap letting colon/paren/hyphen-glued lookalikes through, and (still open after both PRs) `review-verifier.md`'s stale "matches `Blockers` exactly" rationale — a fourth copy missed after three siblings were swept in #248.

PR #253 (chore(ci): auto-collect all managed test suites): 3 findings across 2 rounds, 0 blockers — meta-fix for a test suite (`test-gate-orphan.py`) that was silently never running in CI. Findings: a residual path-filter gap (`pyproject.toml` not in `managed-tests.yml`'s triggers) and a `docs/architecture.md` test-suite inventory left stale by the very PR documenting test collection.

**Blocker count:** 0 new blockers in the newest 6 PRs. Lifetime total unchanged: 25.

**Observations:** The newest 6 PRs (#244, #245, #247, #248, #249, #253) form a tight security/correctness-hardening cluster following the #241 advisory-mode and #243 learn-cron features: re-review cross-file fix trust (#244), tool-output escaping (#245), pre-commit hook trust-gating (#247), and blocker-gate heading robustness (#248/#249) — all zero-blocker, multi-round convergent fixes where nearly every finding was the PR's own claim about itself not fully holding on the first pass (suffix-match looseness, unscoped prompt instructions, undocumented trust scoping, substring-collision locks). This is a different flavor from the doc-drift-dominated windows: Stale documentation is still the single highest-volume pattern (+8 this window, 127 lifetime) but Aspirational/inaccurate-prose and Symmetric-branch/flow-routing each grew disproportionately (+4 and +3) driven almost entirely by PR #244's three-round cross-file-fix convergence. PR #245's finding #5 is notable for a different reason: it caught the review pattern store itself (REVIEW.md/PROJECT-PROFILE.md/GLOSSARY.md) describing a security mechanism that was never actually shipped as described — corrected this session.
