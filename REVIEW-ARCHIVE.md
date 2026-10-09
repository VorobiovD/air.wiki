# Review Pattern Archive — older PR examples

Older per-PR narrative spilled from REVIEW.md author-pattern entries per the inline-narrative cap (keep 3 most recent, archive the rest). PR-ref lists and counts remain in REVIEW.md; only example prose moves here.

---

## VorobiovD — Aspirational comments and inaccurate-claim prose (older examples)

PR #284: `_RETRYABLE_STATUS`'s 408/409 inclusion directly contradicted the same PR's own docstring, comment, and PR-body claim that only a fixed transient set retries — 4 of 5 specialists converged independently.

PR #190: inline comment in `managed/headless.py` read "hard deterministic guarantee — the gate can only get stricter, never un-gate" for the severity carry-forward / pin path; the code correctly hedges with `if ledger:` and "Empty ledger (fresh/kill-switch) ⇒ no-op" in the same block, but the comment dropped the qualification. Same shape as PR #158 ("HARD deterministic guarantee" for the same `pin_and_resurrect` function), now on the headless path.

PR #189: `CLAUDE.md` "context parity (the 'pattern-blind' gap closed)" overstates the delivered scope — only P1 precomp+patterns parity was delivered; codex findings, re-review inter-diff, `<prior-review>` block, `pattern_writer` post-review updates, and `meta.py` learn-trigger calls are all listed as follow-ups. The headline claim "closing the pattern-blind gap" does not match "P1 parity" delivered.

PR #187: inline comment in `_deny_glob_check` claimed "refs / SHAs / `--` never match a sensitive deny-glob" while `*secret*` and `*credential*` are broad substring wildcards that match ref names like `feature/credential-rotation` — false safety claim for a security-critical gate. Similarly, `glob()`'s "parity with read/grep" comment was inaccurate: glob had parity with `read` (both check full relative path), but `grep` checks only basename — the comment overstated the uniformity.

PR #204: nit #8 — `t_prev` comment in `agent_loop.py` read "start of the previous turn" but was actually the *end* of the previous turn (set after `get_final_message()` returns); each reported gap includes the current turn's full API-call duration. nit #9 — PR body stated "≥10 files or ≥80KB diff" calibration while the code defaults to 25 files / 250 KB — the PR body was the first stop for a maintainer tuning the cutoff.

PR #197: nit #4 — `find_prior_review` docstring overstated the `id` tiebreak as a backstop for missing `created_at`: `max(key=(created_at or "", id or 0))` is a tuple comparison where a missing-`created_at` still sorts to minimum regardless of `id`; the `id` only breaks same-second ties. nit #5 — closing summary in `pin_and_resurrect` said "the guard still can only make the gate stricter" after the PR added a cross-region exemption that explicitly loosens the gate for touched-file cross-region fixes.

PR #158: CLAUDE.md and the PR body claimed "HARD deterministic guarantee … closing re-review's #1 failure mode" for severity carry-forward, but `build_carry_forward_ledger` only reads `### Previous Findings Status` entries — a round-1 fresh review has no such block, so the first re-review (round 2) has empty ledger → pin_and_resurrect is a no-op. The "#1 failure mode" is entirely unguarded at the transition named most frequently.

PR #156: CLAUDE.md:114 and `review-solo.md:36` claimed "v1.31.0" / "--solo needs v1.31+" while `plugin.json` was 1.29.0 and a `feat:` bump yields 1.30.0 — wrong even after release-please fires; forward-attribution sub-form.

PR #155: `_git()` docstring claimed "Replacement chars only ever land in content lines" — factually overstated; `git blame --line-porcelain`'s `author` header lines carry freeform `user.name` values that can be non-UTF-8. Parsing is still correct (ASCII-prefixed keys), but the "only ever" claim sets a false invariant for future maintainers.

PR #147 (re-review 1 NEW-2): `_start_codex_task` docstring's "runs to first suspension point before caller proceeds" guarantee held only on Python ≥3.12 (on ≤3.11, `wait_for` wraps the coroutine in its own sub-task so one `sleep(0)` only steps the wrapper, not the body); CI ran 3.12 so CI was green while the claim was false on 3.11.

PR #147 (initial review): five inline comments in `managed/review.py` described a codex-overlap that was not yet occurring while the event loop remained synchronously blocked throughout precomp — aspirational prose shipped ahead of the implementation by a review round.

PR #147 (re-review fix commit): `_start_codex_task` docstring and the inline comment at the launch site claimed the event loop "stays free to drain codex's pipes for the whole window" — true only for the precomp leg; the subsequent sync SDK calls still run on the loop after `to_thread` returns. Form: scope-of-claim overstating what a partial fix achieves — when a change moves only one of N blocking sections off-loop, the comment must say "during the precomp leg" not "for the whole window".

PR #149: `test-ui-scope.py:236` comment claimed precomp paths are "uncapped, from git … authoritative" — they are capped at `PRECOMP_FILE_LIMIT = 40`.

PR #148: `test-multiagent.py` module docstring claimed the file tests "agent selection, and the required-agents gate" — neither path had a test; both are pure functions straightforward to cover.

PR #146: CLAUDE.md and README.md claim "lockfile-only changes (the supply-chain shape) stay whole" / "A lockfile-only change … is never stubbed" — accurate for the stub gate, inaccurate for the byte cap, which can still omit the entire lockfile segment wholesale.

PR #143: `_list_events_paged` claims to fix a missed-final-message bug by walking cursor pages, but uses SDK fields (`has_more`, `last_id`, `after_id`) that do not exist on the real `AsyncPageCursor` — which has only `data` and `next_page`; tests pass because mocks carry exactly those attributes. The fix is a silent no-op in production. Form: mock-validated API wrappers where mocks assert the design intent rather than the real SDK contract.

PR #134: `ui_scope_reason` log message overstated the scope of the docs/ exclusion guard — described the check as excluding all internal docs when it only tested a single `is_docs_dir` predicate.

PR #124: coordinator.md Part A instruction added "your message is posted to the PR comment verbatim, so any trailing prose leaks into it publicly" — false for the managed path, where `_extract_review_body` already strips content after the `Reviewed at:` footer; the behavioral rule (no trailing prose) is correct defense-in-depth, but the stated rationale contradicts the adjacent accurate sentence.

PR #104: "earlier notes said ~2000" cited with no traceable source; "dominates" used for a 60% share (plurality, not majority).

PR #86: a step comment claimed the detector "mirrors review.md Step 2" as rationale for the un-anchored form; an input description cited "~1/3 of review sessions" without the countable sample.

PR #81: a fresh comment claimed the old 2-day rule was "the dominant credit drain" in a billing exhaustion — unverifiable from logs; softened to the countable "fired on 4 of the 5 runs preceding" form.

PR #74: `parse_agent_speed`'s CLI path tolerance noted with "should ignore" — a stated verification gate that the PR body hedged instead of confirming.

PR #70 (assorted): a new instruction claiming it "mirrors the verifier's full-whitelist treatment" while the verifier actually checks two whitelist sources; a fresh glob pattern replicating the exact miss the PR was written to prevent; a hardcoded "New Section 6 —" ordinal prefix; an illustrative regex example not covering the shapes it lists.

PR #51: "Re-use _PRIOR_STATUS_RE" comment above code that defined a fresh pattern; phantom carry-forward references; workflow comment claiming "degrades to no grouping" when the actual GHA behavior is the opposite.

PR #41: promised silent-failure detection that can never trigger because the signal token never reaches the variable being checked (`AIR_WIKI_PUSH_FAILED`); aspirational "with margin" claims on a timeout cap that actually leaves only 2-4 min of headroom under 45 min; "no production credentials" comment paired with code that inherits the full secret set.

PR #217: nit #3 — CLAUDE.md bullet said the CLI "pipes its three diff saves through `diff_hygiene.py --diff-file`" and "The ledger diff MUST be hygiene'd identically," but all three review.md invocations are behind a best-effort resolvability guard; Step 4 itself labels this "Best-effort — skip if the plugin lib isn't resolvable." nit #7 — `verdict.py` comment read "falls back to the raw body... so it never false-gates" without the qualification "never worse than before".

PR #218: nit #7 — CLAUDE.md "v1 limits:" clause said "a legit late fix on a carried finding stays NOT FIXED until cleared via DISPUTED/override" in present tense, while the adjacent v2 paragraph resolves exactly that case.

PR #219: medium #2 — `fetch_related_prs` sibling-file pagination described in the docstring as "≤max_scan files-per-sibling REST calls" and in README as "BOUNDED", but the inner `_github_paginate` call passed no `max_pages`, so the actual worst-case was `max_scan × ceil(sibling_files / 100)` — up to 1,500 file-fetch calls for repos with large open PRs.

PR #241: low #4 — `dismiss_stale_air_verdicts` docstring's leading sentence, "The posting account's own prior reviews are auto-superseded by GitHub and left alone," reads as unconditional but is only true when `include_own=False`; the qualifying paragraph a few lines below does clarify the override, but a skim-reader could walk away with the stale claim.

PR #244 (round 1): low #4 — `_PIN_REWRITE_MARKER`'s "Clears automatically once the fix appears in-diff" claim didn't hold for round-3+ carried findings, which computed `file_touched` via the old single-anchor check; softened to "Clears on a later review..." in round 2.

PR #244 (round 3): medium #1 — `_referenced_file_touched`'s docstring claimed "Both sides are repo-root-relative full paths," but the prose-token extractor accepts any backtick'd path-shaped token with a `/` — the exact-match rewrite's own safety claim overstated its guarantee.

PR #248: medium #3 — the new suffix regex's own framing ("can never over-match") didn't fully hold — colon/paren/hyphen-glued lookalikes still slip through.

PR #253: low #2 — PR narrative undercounted which test suites were previously un-collected, a minor claim/reality gap in the PR's own fix-scope accounting.

PR #257: low #3 — the PR's own exec-bit rationale comment overstated what mattered for the invocation (`bash .air-checks.sh` doesn't need the script's own exec bit; only the internal `builtin-checks.sh` bit is load-bearing).

PR #269: low #1 — the agent frontmatter still said Bash is "ONLY for git log, git blame" after the same PR's new gate added `git ls-files` to the required commands — the tool-scope claim in the same file no longer matched what the file instructs.

PR #268 (round 2): the PR framing described the change as purely opt-in/env-gated while also silently altering a live, non-opt-in frontmatter-tier default in the same diff — the "opt-in" framing didn't cover the whole change.

PR #258: low #2 — the cron-stagger fix's own narrative claimed to address the fleet-wide-collision failure mode, but only added a reminder comment; the literal collision-prone default value shipped unchanged.

PR #280 (round 2): a new lock-test's own comment claimed to assert "the four motivating failure classes" but only 3 of the lens's 5 sub-bullets were actually asserted — the test's docstring overstated its own coverage.

PR #278: the PR body claimed the promote fast-path's gating `fetch_inter_diff` call was "unaffected" by the new `only_files` scoping; it in fact routes through the same re-review branch and now passes `only_files` too.

---

## VorobiovD — Flow routing gaps and symmetric-branch drift (older examples)

PR #155 (round 2): conflict-marker backstop absent from `salvage_review.py` verdict path — production `review.py` applies `has_conflict_markers` after `should_request_changes`; salvage never fetches the diff, so a PR with unresolved conflict markers but no model-flagged findings can receive APPROVE from the salvage path.

PR #268 (round 2): `setup.py`'s explicit per-model-alias handling for `fable` had no matching branch in `headless.py`'s sibling model-resolution path — asymmetric handling between the two entry points for the same alias.

PR #151: `lib/verdict.py --decide` applies only `should_request_changes()` (the shared severity-aware body gate) but not `has_conflict_markers(diff, diff_check_warnings)` — managed mode applies this additional deterministic gate; a PR with unresolved conflict markers but no blocker findings is approved by the CLI path while managed forces REQUEST_CHANGES. Same managed-only-fix shape as PR #51 carry-forward.

PR #149: UI fail-open guard added to `_diff_touches_ui` — a dead helper with no production callers; the actual inline dispatch gate in `run_review` was unaffected.

PR #148: `setup.py` step 4b checked only `AIR_MULTIAGENT` to decide whether to create `air-coordinator-ma`, skipping `AIR_REVIEW_MODE`; when `AIR_MULTIAGENT=1` and `AIR_REVIEW_MODE=solo`, the coordinator-ma agent was created unconditionally despite solo mode explicitly excluding it from the required-agents gate.

PR #146: lockfile coverage gap — `_should_stub` preserved lockfiles from stubbing (manifest-sibling guard works), but the byte-cap still truncated them wholesale; CLI parity undocumented for `CONVERSATION_MAX_ENTRIES` and `CODEX_RE_REVIEW_MIN_LINES`.

PR #143: `has_conflict_markers` gate added to the main verdict path but not mirrored to the sibling backfill path (`_backfill_verdict_if_missing`); the main COMMENTS-capture path fixed (stderr separation), the degrade-to-any-author path left open.

PR #130: 40-file cap guard applied to the standard path but not to the fast-path; ui-copy reviewer not dispatched from the respond flow; i18n locale regex matched ASCII-only locale codes.

PR #126: `_detect_promote_fastpath` called `sys.exit(1)` at a failing gate instead of returning `None`; the `except SystemExit` at the call site swallowed the signal silently rather than falling back to full review.

PR #119: `_OVERFLOW_NAME_RE = re.compile(r"-overflow-\d+$")` uses a digits-only suffix while `_overflow_paths` collects chunks with any suffix via prefix matching — asymmetric coverage.

PR #74: `sent_normalized` is always a dict for speed-enabled agents, but `existing["model"]` is a scalar string — the comparison `existing["model"] != sent_normalized` is structurally always-unequal for 4 of 5 non-fast agents, causing spurious drift logs and misfiring the retry gate.

PR #70: `review-respond.md` Step 5e instructing the category-symmetric grep to operate on "findings classified `fixed` in Step 4" when Step 5d (which runs immediately before) can downgrade `fixed` to `partially fixed` — consumer reads the wrong upstream status.

PR #51: managed-only carry-forward suppression of repeated NOT FIXED to DEFERRED while the CLI `/air:review --re-review` flow still emits perpetual NOT FIXED; `_count_gating_unfixed` and `extract_prior_statuses` re-implementing the same `_PRIOR_STATUS_RE` shape inline.

PR #40: `[ -d "$AIR_PLUGIN_ROOT" ]` guard present in `review-respond.md` but missing in `review.md`; bash `BOT_LOGIN` probe single-page + un-anchored prefix where the Python merger paginates fully + uses anchored `BOT_REVIEW_PREFIXES`; managed `fetch_issue_comments` URL lacks `sort=created&direction=desc`.

PR #39: `review.md` getting an explicit `>>> AUTO-TRIGGER DECISION <<<` block while `review-self.md`'s symmetric branch enforces the same skip via a bash comment; new `$AIR_PLUGIN_ROOT` invocation added to `learn.md` Step 7 without the matching derivation in Step 0.

PR #217: low #3 — `_build_review_chain` used `body.startswith("## Code Review")` without trailing `\n`, drifting from `pr_conversation.BOT_REVIEW_PREFIXES` already imported at module level; `extract_reviewed_at_sha` backstop reduces practical impact but the pattern recurs.

PR #218: low #3 — same unanchored `startswith("## Code Review")` miss in `_build_review_chain`, this time for the origin-anchor chain walk.

PR #219: low #3 — `[headless]` related-PRs status line wrote to `sys.stderr` while every other non-`[warn]` precompute telemetry line goes to stdout; inherited `file=sys.stderr` from the `[warn]` line directly above it.

PR #220: low #2 — Step 2.5 jq filter in `review.md` used `.body|startswith("## Code Review")` without trailing `\n`, while `BOT_REVIEW_PREFIXES` (already imported) anchors with `\n` to reject lookalikes such as `## Code Reviewers Guide`.

PR #224: low #4 — `_run_learn_sync` re-derived the review architecture by reading `os.environ.get("AIR_REVIEW_MODE", "")` directly instead of using the `review_arch` value already computed from `args.mode or os.environ...` in `run_review`; a caller passing `--mode messages-api` without also setting the env var silently mis-routed to the wrong learn path.

PR #244 (round 2): new medium — `prompts.py`'s widened cross-FILE instruction was unscoped by round, but the deterministic backstop (`build_carry_forward_ledger`) only implemented the matching cross-file check for round 2, not round 3+ — prompt promised more than the code delivered for one round-tier, later closed in round 3 of the same PR. low #5 — `extract_finding_files` accepted any blob-anchor SHA when `base_sha` was empty, unlike its sibling `extract_fresh_finding_locations` which fails closed on the same input.

PR #241: medium #2 — the terminal-state tuple checked for prior verdicts didn't include the new `"COMMENTED"` state.

PR #243: medium #1 — `AIR_LEARN_CRON_LIVE` gated the wiki-backed learn branch identically to the store-backed branch, but the cron (`find_due_repos`) only enumerates store-backed repos — setting the flag on a wiki repo silently disabled learn there with no fallback and no warning.

PR #241: blocker #1 — `AIR_NO_APPROVE` documented as a repo variable but never wired into `managed-review.yml`'s `env:` block — every other kill switch has one; this one didn't, so setup instructions silently did nothing.

PR #244: medium #2 (round 1) — the cross-FILE `FIXED` fix updated `managed/prompts.py`'s verifier instructions but not the sibling `review.md` copy, still scoped to "elsewhere in the SAME file" — the CLI/managed pair drifted apart at the exact PR meant to close a symmetric gap.

PR #256: blocker (round 2) — a carry-forward instruction reused the round-local restart-at-1 `#N` numbering for migrated findings, colliding with the persistent status-block numbering that also starts at `#1` — `pin_and_resurrect`'s `by_num` dict silently cross-wired two findings; fixed round 3 with `#M`-continues-after-`#N`.

PR #269 (round 2): the verifier's dedicated file-membership re-verification step was deleted when the new cross-file gate sentence was centralized in `review.md`, with no equivalent replacement — an existing symmetric safeguard removed instead of extended.

PR #269 (round 1): the new `git ls-files`-based gate added a 6th read-capable specialist membership list but left `ui-copy-reviewer.md` out of it — the newest specialist wasn't threaded through the newest guard.

PR #298: the author-file-seeding fix shipped only into the opt-in `messages-api` headless learn path; every store-backed repo on the default `full` architecture still runs the session-based `managed/learn.py`, whose orchestrator prompt has no create-a-missing-file step — the same "managed-only fix, other path unchanged" shape, headless-vs-full instead of managed-vs-CLI.

PR #293: `append_gate_note`'s self-explaining gate banner was wired into `headless.py` and `review.py` but never into the CLI's `--normalize-banner` dispatch branch in `verdict.py` or `review.md` Step 12 — flagged identically in two separate fresh-review rounds against evolving commits, still unwired in both.

PR #278: the identical `[diff] re-review scoped to {N} PR file(s)` log line goes to stdout in `review.py` but `sys.stderr` in `headless.py` — a symmetry drift between two call sites added in the same commit.

---

## VorobiovD — Fragile inline enumerations and hardcoded counts in prompts (older examples)

PR #12: review.md Agent N summary enumerates specific items that drift on checklist updates.

PR #23: verifier template hardcodes `**1. … **2. … **3.` per section.

PR #38: verifier prompt says "4 specialist reviewers" while 5 finding-blocks are attached.

PR #41: coordinator.md TURN 1/2 hard-pins "4 specialist findings" and lists all 4 specialists by literal name (#5, partial-fix re2 #5 left "4" at coordinator.md L3/L8/L18/L20/L34); managed/review.py `"(4 Claude specialists + codex)"` repeated across log/template sites and `setup.py` comment misnumbering callable_agents as "all 5 specialists"; verifier_task f-strings hardcoded the same phrase instead of `len(SPECIALIST_AGENTS)`; `coordinator.md:3` "Delegates 4 specialists" stale after de-hardcoding (re2).

PR #51: carry-forward emit text says "2+ consecutive rounds" coupling user-visible text to logic — extract to `CARRY_FORWARD_THRESHOLD = 2`.

PR #187: `MODEL_ALIASES` dict defined byte-for-byte in `headless.py` independent of `managed/setup.py`; `SPECIALISTS` list an independent copy of `SPECIALIST_AGENTS`; blocker-lens gate hardcodes safety-critical subset as a string literal.

PR #204: `_HAIKU_LABELS = {"git-history-reviewer"}` in `analyze_cache_ttl.py` hardcodes a tier snapshot — all other labels priced as Sonnet even though `code-reviewer`/`security-auditor` are temporarily on Sonnet and will revert to Opus when rate-limiting lifts, silently mispricing by 40–70% with no warning.

PR #221: low #3 — `RESPOND_HINT` was defined once in `managed/review.py` as `_RESPOND_HINT` and duplicated inline in `plugins/air/lib/solo_prompt.py`; fixed by single-sourcing in `plugins/air/lib/verdict.py` and importing from both call sites.

PR #241: nit #5 — the "No blockers found. Advisory mode (AIR_NO_APPROVE)..." verdict body text was hand-duplicated with minor wording drift across three call sites (`managed/headless.py`, `managed/review.py` ×2) even though the underlying decision is already single-sourced in `verdict.py`.

PR #247: medium #4 — duplicated version-pin bounds across two files (`.air-checks.sh` and `builtin-checks.sh`), kept in sync only by comment discipline rather than a shared constant.

PR #268: `_OVERRIDE_ALIASES` in `agent_md.py` duplicates `MODEL_ALIASES` from `setup.py` with no compile-time link between the two tables — a new alias added to one silently doesn't apply to the other.

PR #264 (round 1): the cross-account dismissal-reason debug log still hardcoded the literal string "cross-account gate-orphan" even on same-account dismissals, only fixed after `same_account` was computed once and threaded into both the GitHub-facing reason and the log label.

PR #264 (round 1): the dismissal-reason wording baked in an assumption of exactly two possible dismissal sources, coupling prose to a fixed count that a third source would silently misdescribe.

**Pattern archived** (10 consecutive clean reviews since #268, as of PR #298) — no recurrence found across the full window from #268 through #298 (9 intervening reviewed PRs, plus the streak already in progress at the prior pass).

---

## VorobiovD — Stale documentation references and metadata drift (older examples)

PR #298: the new author-file-seeding mechanism (`seed_missing_author_files`, `AIR_LEARN_SEED_*` knobs) was documented in `CLAUDE.md` and `managed/README.md` but `docs/architecture.md`'s lib/env-var inventory — explicitly named in this pattern's own highest-blast-radius list — was left untouched.

PR #297: a new "Output budget for the GATING lenses" comment was left directly above `_VERIFIER_MAX_TOKENS` instead of `_BLOCKER_LENS_MAX_TOKENS`, the constant it actually describes — inserted between two existing comment blocks without moving either to match.

PR #296: the new `AIR_VERIFIER_MAX_TOKENS` knob was registered in `KNOWN_AIR_VARS` (code correct) but never added to `managed/README.md`'s or `CLAUDE.md`'s headless-knobs enumeration alongside its siblings — the identical class flagged for `AIR_EMPTY_COMPLETION_RETRIES` in PR #281.

PR #214: `agent_md.py` absent from both `CLAUDE.md` and `docs/architecture.md` lib/ inventories despite both files being touched in this PR for version/changelog reasons; the module docstring already uses the same "THE …" framing as listed sibling modules.

PR #209: PR changed `AIR_HEADLESS_TTL_FILES`/`AIR_HEADLESS_TTL_BYTES` defaults to `0` (opt-in disabled) and made `auto` always resolve to `5m`, but `managed/README.md:200` still documented the old defaults (25 files / 250 KB / "5m unless heavy, then 1h"), and `CLAUDE.md:41` and `:123` still described the auto-1h behavior as the default — wrong TTL model propagates to every contributor and reviewer.

PR #204: Three new env vars (`AIR_HEADLESS_CACHE_TTL`, `AIR_HEADLESS_TTL_FILES`, `AIR_HEADLESS_TTL_BYTES`) absent from `managed/README.md`'s headless knobs block; `CLAUDE.md:41` still described `agent_loop.py` as `(1h cache, thinking round-trip)` and `CLAUDE.md:123` still said "unlocks the 1h cache" / "Cost is COMPARABLE to managed (not cheaper)" — both inaccurate after auto-selection and the measured 17% write-cost reduction.

PR #200: `managed/README.md:201` still listed "Still follow-ups: Codex, promote-fastpath, cross-repo re-review, both-mode, and the UI/copy lens" after all but promote-fastpath were completed; `docs/architecture.md:70` test-headless entry incomplete.

PR #197: CLI `review.md` Step 4 comment still said "GitHub's default sort is ASC, so without it a chatty PR's `--paginate` walks oldest-to-newest" while the managed docstring (updated by this PR) explicitly states "this per-issue endpoint IGNORES sort/direction … always returns ASCENDING by id — the params are kept only for URL symmetry." After this PR both sides made contradictory claims.

PR #190: `managed/README.md`, `.github/workflows/managed-review.yml`, and `docs/architecture.md` all still described headless as "fresh full reviews only" after P2 (re-review mode + learning write-back) merged; CLAUDE.md was updated in the diff, these three were not.

PR #187: `managed/headless.py`, `plugins/air/lib/agent_loop.py`, and `plugins/air/lib/tool_exec.py` absent from CLAUDE.md's project structure tree and "Key Design Decisions" section; also absent from PROJECT-PROFILE.md's structure table, Services/Components table, and Test Locations. The workflow's description was updated but the canonical documentation files remained stale.

PR #156: `docs/architecture.md` missed `review-solo.md` in the commands/ tree, `solo_prompt.py` in the lib/ tree, the `--solo`/`--gate` Modes table entry; version strings in CLAUDE.md:114 and `review-solo.md:36` claimed "v1.31.0" while `plugin.json` was 1.29.0; root `README.md` usage block not updated with `--solo`.

PR #154: `docs/improvement-roadmap.md:90` still referenced "the other 3 repos" without naming them after the generalization removed individual PAT names.

PR #150: workflow comment claimed "2026-06-11 A/B completed" while `CLAUDE.md:111` and `managed/README.md:235` both described the A/B as still-pending; `managed/README.md` multiagent section omitted the `vars.AIR_MULTIAGENT` enablement path (the two sibling flags each have an explicit Settings → Variables paragraph).

PR #155: `review.py` module docstring still said "runs sequentially BEFORE the coordinator session" after codex launch moved to overlap precomp; `managed/README.md:260-261` retained "sequential before the coordinator" wording.

PR #152: `CLAUDE.md` managed structure block and wiki `PROJECT-PROFILE.md` managed-structure table not updated for new `migrate_workspace_stores.py`; `PROJECT-PROFILE.md` CI test bullet missing `test-multiagent.py`.

PR #149: `managed/review.py` module-level comment named `_diff_touches_ui` as the production dispatcher after the dispatch gate moved inline to `run_review`; `managed/README.md:221` omitted the new "diff byte-capped — overlap ratio unreliable" promote-fast-path fallback condition.

PR #148: `docs/architecture.md` managed pipeline diagram not updated for `WORKSPACE-HANDOFF`, `air-coordinator-ma`, or TURN 0 (README.md was updated; architecture.md was not).

PR #147: `review.py` module docstring still said "runs sequentially BEFORE the coordinator session" after codex launch moved; `managed/README.md:260-261` retained "sequential before the coordinator" wording.

PR #146: operator knobs `AIR_DIFF_MAX_BYTES` and `CONVERSATION_MAX_ENTRIES` introduced but not documented in `managed/README.md` or `CLAUDE.md`.

PR #142: module-level docstrings in the four extracted submodules retained descriptions of the old monolithic `review.py` shape; `_AIR_LIB_DIR` recomputed per-module instead of imported from one location.

PR #136: `README.md` and `docs/architecture.md` not updated when ui-copy reviewer was restricted from internal `docs/*.md` paths.

PR #130: operator knobs `AIR_DIFF_MAX_BYTES` and `CONVERSATION_MAX_ENTRIES` introduced but not documented.

PR #126: same as above.

PR #117: docs did not mention that legacy-wiki repos skip per-review REVIEW.md reinforcement (only store-backed repos do it via `pattern_writer`).

PR #81: the `(5/PR)` cadence shorthand stale in the same `docs/improvement-roadmap.md` line; the first sweep missed the `reviews_since >= 5` / `days_since_cleanup >= 2` Threshold-rules bullet blocks.

PR #74: CLAUDE.md agent-tiering paragraph had no mention of fast mode despite `parse_agent_speed` being added in the same PR.

PR #70: all three agent-description docs (`README.md`, `plugins/air/README.md`, `docs/architecture.md`) missed new `code-reviewer.md` capabilities; `review-verifier.md` frontmatter still declared `model: sonnet` while description docs state Opus; single-star vs double-star glob notation divergence.

PR #51: `docs/improvement-roadmap.md` "next PR" placeholder shipping in merged doc; off-by-one between table summary ("12/13") and body ("13/14").

PR #41: missed 6+ sites in `managed/README.md` (still claiming asyncio.gather), `docs/architecture.md` (still claiming callable_agents is gated behind Research Preview), `CLAUDE.md` (no coordinator entry), wiki `PROJECT-PROFILE.md`, plus an inverted version label ("v1.9.0" architecture doc while `plugin.json` was 1.8.0).

PR #40: missed `CLAUDE.md` and `docs/architecture.md` `lib/` listings for new `pr_conversation.py`, `managed/README.md` for new conversation-fetch shape, `review-verifier.md` for `<pr-conversation>` / `[already raised by @<author>]` annotations, Step 4 mirror docs for `PR_CONVERSATION`.

PR #39: missed `CLAUDE.md:68`, `README.md:239`, `plugins/air/README.md:218` for the wiki-counter relocation.

PR #34: missed 4 mirror sites for "What's New".

PR #20: left 5 mirror docs stale.

PR #218: low #6 — `managed/README.md:231` still described round-3+ re-reviews as "pure number-identity (INDETERMINATE)"; README:242 said "cross-round anchor tracking for carried findings is v2" as if v2 were future; `AIR_ORIGIN_ANCHOR` kill switch undocumented; `docs/architecture.md:51` listed `verdict.py`'s public API without `find_origin`.

PR #219: medium #1 — `AIR_RELATED_PRS` kill switch called out by name in the PR body as the zero-deploy opt-out, documented in CLAUDE.md, but absent from `managed/README.md`'s headless-knobs reference block. Every other default-ON kill switch has a dedicated section; this one had none.

PR #220: low #3 — CLAUDE.md v2 origin-anchor bullet ended "17 new tests"; this PR added 3 more tests bringing the total to at least 20 (the count was not bumped).

PR #224: medium #1 — `docs/architecture.md` file listing not updated with `learn_headless.py` or `test-learn-headless.py`. medium #2 — `managed/README.md` missing four new env-var knobs (`AIR_LEARN_MODEL`, `AIR_LEARN_PARALLELISM`, `AIR_LEARN_MAX_TOKENS`, `AIR_LEARN_MIN_KEEP`) and the headless-learn routing condition — parallel to PR #219 medium #1.

PR #229: low #2 — `managed/README.md` and CLAUDE.md missing the new `[cost]`/`[learn] complete` log-line contract that air-stats parses.

PR #234: low #1 — `managed/README.md`'s headless-knobs sentence listed every opt-in env var except the two new stream-retry ones (`AIR_STREAM_RETRY_ATTEMPTS`, `AIR_STREAM_RETRY_BACKOFF`), documented in CLAUDE.md but not the README operators check first.

PR #238: low #1 — new `AIR_SONNET_INTRO_PRICING` kill switch folded into existing prose instead of getting its own dedicated `###` section like every sibling kill switch — lighter recurrence of the PR #219 medium #1 shape.

PR #243: low #2/#3 — `managed/air-learn-cron.caller.yml.example` and `managed/README.md` not updated for the new single-variable, no-code-edit go-live behavior; both fixed in re-review.

PR #244: medium #3 — `managed/README.md`'s cross-region-exemption section described only the pre-v3 anchor-only behavior, silent on the new referenced-files union and the `_PIN_REWRITE_MARKER` annotation. New medium (round 3) — `CLAUDE.md`'s v3 bullet claimed round-3+ cross-file was still "a possible follow-up" after this PR shipped exactly that, made stale by the PR's own diff not touching CLAUDE.md.

PR #247: medium #1 — trust-gate behavior (custom-script trust marker + secret-free env) not reflected in the pre-commit hook's own docstring, README's "Controls" section, or CLAUDE.md — all three still described the pre-PR unconditional-run model. low #8 — `managed/session_runner.py` comment referenced the old, now-superseded `anthropic>=0.93.0` pin.

PR #248: low #2 — the same "no suffix on Blockers" pre-fix rationale left stale in the frozen-contract docs this PR's own regex change made factually false.

PR #249: low #1 — `plugins/air/agents/review-verifier.md:102` still carried the pre-fix "gate matches `Blockers` exactly" rationale after three sibling copies were corrected by PR #248 — a fourth, functionally-identical copy missed by the sweep.

PR #253: medium #3 — `docs/architecture.md`'s test-suite inventory omitted `test-gate-orphan.py` and mischaracterized `test-learn.py`/`test-parallel.py` as "pure, no API" — the exact PR fixing the CI collection gap left the doc describing it stale.

PR #257: medium #1 — new `drift-checks.yml` workflow not added to `CLAUDE.md`/`docs/architecture.md`'s workflow-tree inventories, which were already stale (missing 3 other workflows) — this PR added a fourth undocumented workflow rather than closing the gap.

PR #269: two misses in one PR — a new cross-file gate sentence shipped with no drift-lock anchor (unlike this repo's own established `.air-checks.sh` convention for exactly this class of sentence), and a "If either command fails" comment left stale after the same PR expanded the guard to a 3-command block.

PR #268: `_persona_model`'s docstring wasn't updated to describe the new env-override precedence it now participates in.

PR #266: `managed/README.md`'s "Diff hygiene & cost caps" section (the section `CLAUDE.md` explicitly points readers to) didn't mention the new local-`git diff` fallback path, and `docs/architecture.md`'s test-suite inventory didn't list the new `test-diff-fallback.py` — both misses in the same PR that added the fallback.

PR #284: CLAUDE.md's "Headless mid-stream retry" section still described the pre-PR transport-only retry scope after this PR added 429/5xx/529 status-error retry and the new verifier visible-failure comment — persisted unfixed across all 4 review rounds.

PR #281: the new `AIR_EMPTY_COMPLETION_RETRIES` knob wasn't added to CLAUDE.md's or `managed/README.md`'s headless-knobs enumeration alongside its sibling `AIR_STREAM_RETRY_*` vars.

PR #280: the new §7 behavioral-diff lens in `code-reviewer.md` wasn't reflected in `docs/architecture.md`'s per-agent check inventory, nor was the new test file added to `docs/architecture.md`/wiki `PROJECT-PROFILE.md`'s test-suite listings.

## Common Findings — Untrusted input escaping (older examples)

Cap conversation entries (default 100, newest kept) and emit a `<conv-truncated total="N" shown="K"/>` marker when capped (PR #28, PR #40). Codex output gets the same shape on the managed path — escape + length cap before the `<codex-findings>` interpolation (PR #41). (Superseded detail: the `_WRAPPER_TAG_RE` regex is tolerant of whitespace after `<`; the PR #187 `.replace()` version cited in an earlier pass was never shipped — PR #245 is the actual fix.)

## Common Findings — API-failure surfacing (older examples)

**Signal-token channels**: when a signal token (e.g. `AIR_WIKI_PUSH_FAILED`) is emitted inside a bash tool call, verify the channel the orchestrator reads actually captures bash `tool_result` events — `coordinator_out` built only from `agent.message` text blocks left the detection as dead code while wiki failures silently swallowed (PR #41).

## Common Findings — Async lifecycle / SSE-REST (older examples)

`return_exceptions=True` outside of `gather` is a no-op. `fetch_bot_login` must join the existing three-way `asyncio.gather` rather than block the event loop on a synchronous `requests.get`. SSE-only error handling shipped on a fresh REST-lag wave will silently leak orphan sessions.

## Service-Specific — managed/ coordinator (older examples)

`tools:` frontmatter currently declares `bash, read, grep, glob`; `read`/`grep`/`glob` support workspace-handoff file operations and the runtime-guard validation added in PR #168 ("fail loud when run outside the managed runtime"); the coordinator regurgitation fix (PR #59) is now enforced by the strict 3-turn protocol + RUNTIME GUARD instruction rather than tool denial alone — adding broad-scope tools back has the same regurgitation risk if the instruction boundary is breached.

## VorobiovD — Ledger/pin trust-widening logic under-verifies evidence before crediting FIXED (older examples)

PR #305: `_referenced_file_touched`'s bare-basename uniqueness check asked only "is exactly one *touched* file named X", with no check that X is the finding's own anchor — a same-named file elsewhere could falsely credit a hallucinated FIXED — reverted to exact full-path matching only.

---
