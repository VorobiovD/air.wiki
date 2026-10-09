# Project Profile — air

Last updated: 2026-10-09, HEAD d923817

## Overview

**air** is a Claude Code plugin for automated PR code review with two distribution paths:

1. **CLI Plugin** (`plugins/air/`) — runs locally in Claude Code, triggered manually with `/air:review` and `/air:learn`. Markdown agent prompts + JSON metadata + thin Python helpers in `lib/`.
2. **Managed Agent** (`managed/`) — Python orchestrator that runs in Anthropic's cloud. Since v1.9.0, the Python driver does upstream prep and then hands off to a **single `air-coordinator` session** that dispatches the 4 specialists in parallel and the verifier as `callable_agents` sub-agents within one multi-agent runtime session (beta header `managed-agents-2026-04-01-research-preview`). Codex (optional) overlaps with precomp via `asyncio.to_thread` (Pattern B). Optional `AIR_REVIEW_MODE=solo|both` runs a single merged-lens `air-solo-reviewer` agent instead of (or alongside) the full coordinator pipeline. Optional `AIR_MA_COORDINATOR_MODEL=haiku` routes the MA coordinator to a cheaper model. Optional `AIR_MODEL_<AGENT>` env vars override a specific agent's model per session/client, resolved by `agent_md.parse_agent_model` (falls back to the agent's frontmatter `model:`, then Sonnet). `AIR_POST_VERIFIER_BODY=1` posts the verifier's body directly, bypassing coordinator relay. **`AIR_REVIEW_MODE=messages-api`** (headless) runs a self-hosted agent loop (`managed/headless.py` + `plugins/air/lib/agent_loop.py`) with a sandboxed tool executor (`plugins/air/lib/tool_exec.py`) instead of the Anthropic Managed Agents API — EXPERIMENTAL, opt-in/default-off, gated on `AIR_TARGET_REPO`; covers precomp + pattern staging, re-review mode + learning write-back, UI/copy reviewer + Codex second-opinion, `AIR_EXPECTED_REVIEWER` assertion + backfill verdict on at-head skip, origin-anchor cross-round severity-pin, related-PRs context, and `AIR_NO_APPROVE` advisory (COMMENT instead of APPROVE on clean reviews). **Out-of-band learn** (`managed/learn_cron.py` + reusable `.github/workflows/air-learn-cron.yml`) moves a threshold-fired learn off the PR critical path onto a daily schedule for store-backed repos; `AIR_LEARN_CRON_LIVE=true` makes the cron the sole learn executor (review job then only bumps the counter). Store-backed repos on the headless path curate learn client-side via `managed/learn_headless.py` (map/reduce `messages.create` calls, no managed session) instead of the session-based `managed/learn.py`. `managed/salvage_review.py` recovers finished reviews from orphaned sessions. Triggered by GitHub Actions on every PR.

Both paths use the same agent prompts, push to the same wiki (or memory store, for store-backed repos), and read from the same `.air-meta.json` counter. Distributed via the Claude Code marketplace (`/plugin marketplace add VorobiovD/air` then `/plugin install air@air`); CI consumers reference the reusable workflow `VorobiovD/air/.github/workflows/managed-review.yml@main`.

- **Version:** 1.51.0
- **Author:** Dmytro Vorobiov
- **Commands:** `/air:review` (PR review, self-review, re-review, respond, solo), `/air:learn` (wiki cleanup + KAIROS history regeneration)
- **Platform:** GitHub only (GitLab experimental support removed)

## Languages

| Language | Usage | Files |
|---|---|---|
| Markdown | Agent prompts, command orchestration, documentation | `plugins/air/agents/*.md`, `plugins/air/commands/*.md`, `managed/prompts/*.md`, `*.md` at root, `docs/*.md` |
| Python | Managed orchestrator, wiki/meta helpers, drift hook, tests | `managed/*.py`, `plugins/air/lib/*.py`, `plugins/air/lib/tests/*.py`, `plugins/air/hooks/pre-commit-drift.py` |
| JSON | Plugin/marketplace metadata, hook registration, release-please config | `plugin.json`, `marketplace.json`, `hooks.json`, `.release-please-config.json`, `.release-please-manifest.json` |
| YAML | GitHub Actions workflows | `.github/workflows/*.yml` |
| Bash (embedded) | Shell commands embedded in markdown prompts; pre-commit hook drift checks | `commands/*.md`, `hooks/builtin-checks.sh`, `.air-checks.sh` |

No Go, TypeScript, Terraform, SAM, Docker, or compiled code. The Python in `plugins/air/lib/` is **stdlib-only** (no `requirements.txt`); only `managed/` has third-party deps (`anthropic>=0.93.0`, `requests>=2.28.0`).

## Frameworks / Runtime

- **Claude Code plugin system** — markdown-based agent definitions with YAML frontmatter; subagents launched via `Task` tool; hooks registered through `hooks.json` (PreToolUse on Bash for `pre-commit-drift.py`)
- **Anthropic Managed Agents API** (`anthropic` Python SDK) — `managed/review.py` creates/lists/calls agents and streams sessions for the cloud reviewer; the multi-agent coordinator uses the `callable_agents` runtime under beta header `managed-agents-2026-04-01-research-preview`
- **Experimental self-hosted agent loop** (`plugins/air/lib/agent_loop.py`, `tool_exec.py`) — messages-API-based review loop that runs specialist and verifier agents directly against the Anthropic messages API without the Managed Agents runtime. Includes a sandboxed tool executor with `DENY_GLOBS` for secrets and a realpath jail. Opt-in via `AIR_REVIEW_MODE=messages-api`.
- **GitHub CLI (`gh`)** — all VCS API interactions (GitLab experimental support removed)
- **GitHub Wiki** — pattern storage (REVIEW.md, REVIEW-HISTORY.md, PROJECT-PROFILE.md, GLOSSARY.md, ACCEPTED-PATTERNS.md, SEVERITY-CALIBRATION.md, plus `.air-meta.json` for the shared trigger counter)
- **GitHub Actions** — `managed-review.yml` (reusable, consumed by other repos), `air-review.yml` (dogfood, gated on `review_requested` + `requested_reviewer.login == 'air-machine'`), `air-lib-tests.yml` (pytest CI for `plugins/air/lib/`), `release-please.yml` (automated tag + release on version bumps)
- **release-please** — `googleapis/release-please-action` for automated version bumps and changelog generation; `extra-files` list defines the version-mirror set
- **Codex plugin** (optional, opt-in `--no-codex` to disable) — GPT-5.4 second-opinion reviewer; called via `codex-companion.mjs` for CLI; for managed, launched via `_start_codex_task` as a background task that overlaps with precomp and store I/O using `asyncio.to_thread`, with a narrow `env={PATH, HOME, USER, TERM, LANG}` and output that is `html.escape`-d + length-capped before being threaded into the coordinator user message inside `<codex-findings>`
- **Salvage reviewer** (`managed/salvage_review.py`) — standalone script that drains a finished coordinator session from an orphaned CI run (job cancel / runner kill) and posts the review retrospectively
- **Deterministic wiki bloat-cap** (`plugins/air/lib/wiki_cap.py`) — code-enforced per-file byte ceiling on wiki artifacts, replacing reliance on advisory learn-prompt caps; safe class-aware trim ladder (never drops a rule/term/count, never byte-slices), fail-open with a `[cap][warn]` log line; wired into all three write paths (store render, managed learn tail, CLI learn). Kill switch `AIR_WIKI_CAP=0`.
- **Out-of-band / headless learn** (`managed/learn_cron.py`, `managed/learn_headless.py`) — scheduled, MA-independent learn for store-backed repos: `learn_cron.py` enumerates due repos with zero/dry-run/live modes off the PR critical path; `learn_headless.py` curates the pattern store client-side via a map/reduce of single-shot `messages.create` calls (optionally batched 50%-off via `AIR_LEARN_BATCH=1`) instead of a stateful managed session.

## Project Structure

```
air/
├── CLAUDE.md                              # Project conventions and architecture
├── README.md                              # User docs (CLI + CI setup guides)
├── CHANGELOG.md                           # Auto-maintained by release-please
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── .air-checks.sh                         # Opt-in per-repo drift checks (consumed by hook)
├── pyproject.toml                         # Pytest-only config: collects both test_*.py and test-*.py
├── .release-please-config.json            # release-please config (extra-files list)
├── .release-please-manifest.json
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/{bug_report,feature_request}.md
│   └── workflows/
│       ├── managed-review.yml             # Reusable Action consumed by team repos
│       ├── air-review.yml                 # Dogfood caller for this repo (review_requested + air-machine)
│       ├── air-lib-tests.yml              # pytest CI for plugins/air/lib/
│       ├── managed-tests.yml              # pytest CI for managed/ (network-free suites)
│       ├── air-learn-cron.yml             # Reusable out-of-band learn (list/dry-run/live), single-repo-scoped
│       ├── drift-checks.yml               # Runs .air-checks.sh (Checks A-I) in CI — closes the pre-commit-hook-bypass gap
│       └── release-please.yml             # Automated version bump + tag + release
├── .claude-plugin/
│   └── marketplace.json                   # Marketplace distribution
├── docs/
│   ├── architecture.md                    # Architecture, decisions, roadmap
│   ├── improvement-roadmap.md             # Master roadmap (single source of truth, post-PR #73 consolidation)
│   ├── post-merge-smoke.md                # Post-merge deploy-verification runbook (no staging tier — every main merge deploys fleet-wide)
│   └── legacy/                            # Superseded planning docs preserved with banners pointing to master roadmap
│       ├── air-expansion-plan.md          # Three-phase team-rollout + original Cowork plan
│       ├── architecture-review.md         # Early architecture concerns (most addressed in v1.7+)
│       └── cost-optimization-plan.md      # 14-variant cost matrix (Phase 1 shipped v1.11.0; Phase 2/3 deferred)
├── managed/                               # MANAGED AGENT (Anthropic cloud)
│   ├── api.py                             # Shared helpers: get_headers, list_agents, find_environment, _paginate
│   ├── setup.py                           # Creates/updates 5 specialist agents + air-coordinator
│   ├── review.py                          # Driver: prep + codex (Pattern B) + single air-coordinator session (or headless), signal-handled cleanup, SSE/REST event-stream race recovery; re-exports from submodules for backward compat
│   ├── headless.py                        # `messages-api` driver (experimental, opt-in): self-hosted specialist + verifier loop, sandboxed tool executor wired to agent_loop; opt-in via AIR_REVIEW_MODE=messages-api
│   ├── github_client.py                   # GitHub API helpers: _gh_request, _github_paginate, fetch_pr_diff, fetch_inter_diff, apply_diff_hygiene, submit_review_verdict, build_conversation_block
│   ├── verdict.py                         # Verdict parsing: extract_review_body, should_request_changes, count_blockers, extract_reviewed_at_sha, _backfill_verdict_if_missing, no_approve_enabled/resolve_verdict_event (AIR_NO_APPROVE)
│   ├── session_runner.py                  # Anthropic session lifecycle: run_session, _list_events_paged, SSE/REST race recovery, LIVE_SESSIONS, TERMINAL_SUCCESS, TERMINAL_SESSION_STATUSES
│   ├── prompts.py                         # Prompt assembly: build_pr_context, verifier_task template, format_prior_statuses_block, _mint_heredoc_sentinel
│   ├── learn.py                           # Session-based learn (managed + legacy-wiki repos); triggers wiki maintenance sessions; calls meta.py reset
│   ├── learn_cron.py                      # Out-of-band scheduled learn driver: enumerates due store-backed repos (list/dry-run/live), reuses meta.should_trigger_learn
│   ├── learn_headless.py                  # MA-independent learn for store-backed repos: client-side map/reduce store curation via messages.create (no managed session); routed from review.py:_run_learn_sync on messages-api + store-backed
│   ├── memory_store.py                    # Per-repo memory-store helpers (list/read/write memories); source-of-truth for store-backed repos
│   ├── migrate_wiki_to_store.py           # One-shot idempotent migration: git wiki → memory store
│   ├── migrate_workspace_stores.py        # One-shot store→store copy across workspaces (sha256-verified)
│   ├── salvage_review.py                  # Post review from an orphaned session; drain REST events.list and submit verdict
│   ├── pattern_writer.py                  # Deterministic per-review pattern updates to memory store (replaces coordinator TURN 3 wiki bash on store-backed repos)
│   ├── render_store_to_wiki.py            # Deterministic store→wiki mirror render (inverse of migrate); produces REVIEW.md, GLOSSARY.md, etc. from the store; calls wiki_cap.py
│   ├── analyze_cache_ttl.py               # Analysis tool: re-prices CI/dry-run logs to measure cache-TTL cost savings
│   ├── harvest_headless_cache.sh          # Read-only: pulls recent air-review CI logs with per-turn telemetry and reprices via analyze_cache_ttl.py
│   ├── air-learn-cron.caller.yml.example  # Per-repo stub for private fleet repos to copy in as their own scheduled learn caller
│   ├── test-session.py                    # 9-test verification (repo, auth, blame, comment, wiki)
│   ├── test-learn.py                      # Wiki clone/push verification
│   ├── test-learn-cron.py                 # Tests for learn_cron.py due-detection and list/dry-run/live modes
│   ├── test-learn-headless.py             # Tests for learn_headless.py map/reduce curation, size-floor/fidelity/truncation guards, race-yield
│   ├── test-parallel.py                   # Smoke test for parallel sub-agent execution
│   ├── test-render.py                     # Smoke test for render_store_to_wiki
│   ├── test-extract.py                    # Smoke test for migrate_wiki_to_store extraction
│   ├── test-promote-fastpath.py           # Unit tests for _detect_promote_fastpath, overlap gate, build_pr_context provenance
│   ├── test-ui-scope.py                   # Unit tests for _diff_touches_ui, _path_is_ui, _user_facing_copy_globs, _parse_copy_paths_section
│   ├── test-reliability.py                # Tests for _backfill_verdict_if_missing, _list_events_paged, PartialPageError paths
│   ├── test-verdict.py                    # Tests for verdict extraction, footer regex, should_request_changes
│   ├── test-cost-wins.py                  # Tests for apply_diff_hygiene, _should_stub, _stub_decision, byte-cap invariants
│   ├── test-precomp.py                    # Tests for parallel blame/churn (S2) and codex-overlap orchestration (S1); 9 S2 + 3 S1 cases
│   ├── test-multiagent.py                 # Tests for ThreadTracker dual-runtime, TURN-0 gate, sentinel injection-proofing, required-agents gate
│   ├── test-gate-orphan.py                # Tests for cross-account gate-orphan dismissal logic
│   ├── test-diff-fallback.py              # Tests for the local git-diff rescue fallback on oversized (>300 files) PRs
│   ├── test-headless.py                   # Tests for headless path: post-path signatures, exit-code propagation, frontmatter robustness, token non-leak; precomp/patterns feeding; re-review orchestration, ledger-pin, kill-switch; backfill verdict, at-head skip; origin-anchor chain, anti-spoof, compare-API error; related-PRs fetch
│   ├── test-agent-loop.py                 # Tests for agent_loop.py turn cycle, cache-breakpoint rotation, max_turns cap
│   ├── test-agent-md.py                   # Tests for agent_md frontmatter parser: delegation identity, parse behavior
│   ├── test-memory-store-api.py           # Tests for memory_store.py: Memories-API SDK-signature conformance, order_by/depth-removal + directory-shaped path_prefix regression
│   ├── test-pattern-writer.py             # Tests for pattern_writer.apply_review_to_store: case-tolerant author-path resolution, fidelity checks
│   ├── prompts/
│   │   └── learn-orchestrator.md          # Learn pipeline for cloud (single-agent flow)
│   ├── README.md                          # Per-org setup, secrets, optional Codex
│   └── requirements.txt                   # anthropic>=0.93.0, requests>=2.28.0
└── plugins/air/                           # CLI PLUGIN (Claude Code marketplace)
    ├── .claude-plugin/
    │   └── plugin.json                    # Manifest (version source of truth — 1.51.0)
    ├── README.md                          # Mirrors root README — drift-checked
    ├── agents/                            # 7 prompts (5 specialists + verifier + coordinator); solo prompt assembled programmatically in setup.py
    │   ├── code-reviewer.md               # Bugs, logic, design, comment compliance (model: sonnet — temporarily, PR #169; revert to opus+speed:fast when Opus tier un-rate-limited)
    │   ├── security-auditor.md            # 31-item checklist + resource exhaustion (model: sonnet — temporarily, PR #169; revert to opus+speed:fast when Opus tier un-rate-limited)
    │   ├── simplify.md                    # Code Reuse, Code Quality, Efficiency — read-only (model: sonnet)
    │   ├── git-history-reviewer.md        # Blame, churn, previous PR feedback (model: haiku)
    │   ├── ui-copy-reviewer.md            # UI/copy/a11y reviewer; conditional dispatch on user-facing diffs (model: sonnet)
    │   ├── review-verifier.md             # False positive filter, confidence scoring, 6 verdicts (model: sonnet)
    │   └── coordinator.md                 # Managed-only: 3-turn callable_agents protocol (model: sonnet, tools: bash, read, grep, glob)
    ├── commands/                          # CLI orchestration
    │   ├── review.md                      # Main 13-step pipeline (~1077 lines)
    │   ├── review-self.md                 # Self-review flow (--self / --full / --fix), extracted in v1.4
    │   ├── review-respond.md              # Respond flow (--respond), extracted in v1.4
    │   ├── review-solo.md                 # Solo review flow (--solo / --gate), v1.30.0; runs Codex as a background cross-check by default since v1.49 (--no-codex opts out)
    │   └── learn.md                       # Wiki maintenance + KAIROS history (~477 lines)
    ├── hooks/                             # Pre-commit drift-check hook (v1.6.0+)
    │   ├── hooks.json                     # PreToolUse registration on Bash
    │   ├── pre-commit-drift.py            # Narrows to `git commit`, routes custom/built-in
    │   └── builtin-checks.sh              # Zero-config: manifest version vs README badge, doc-mirror grep
    └── lib/                               # Shared Python helpers (stdlib-only, called by CLI + managed)
        ├── meta.py                        # `.air-meta.json` read/write + /air:learn trigger threshold (15 reviews / 14 days)
        ├── wiki_git.py                    # Clone + commit-meta-with-retry; _redact() for token URLs in error logs
        ├── pr_conversation.py             # Merge GitHub PR conversation API responses → chronological <pr-conversation> XML block
        ├── pattern_lifecycle.py           # Deterministic author-pattern lifecycle ops (counter mechanics without LLM judgment)
        ├── solo_prompt.py                 # Solo-reviewer prompt assembly — shared by CLI and managed
        ├── verdict.py                     # Stdlib-only verdict gating: parse body + APPROVE/REQUEST_CHANGES decision; shared by CLI --decide and managed (PR #156, PR #158)
        ├── agent_md.py                    # THE agents/*.md frontmatter parser — single source for solo_prompt / setup / headless
        ├── agent_loop.py                  # Self-hosted agent loop for messages-api mode: manages turn cycle, tool dispatch, cache-breakpoint rotation, max_turns cap
        ├── diff_hygiene.py                # Shared diff preprocessing: stub generated/vendored files, byte-cap, lockfile preservation; CLI entry point via --diff-file
        ├── tool_exec.py                   # Sandboxed tool executor for messages-api mode: Read, Grep, Glob, Bash (git-only); DENY_GLOBS for secrets, realpath jail, path-arg + pathspec screen
        ├── wiki_cap.py                    # Deterministic wiki bloat-cap: cap_files/cap_dir, per-file byte ceilings, safe class-aware trims, fail-open; called by render_store_to_wiki, learn.py, and CLI learn.md Step 6
        ├── env.py                         # Tolerant AIR_* env parsing (env_int/env_float/env_bool) + report_env() unknown-key drift warning; stdlib-only, no intra-package imports
        └── tests/
            ├── test_meta.py               # Pytest cases: trigger branches, JSON evolution, boundary values
            ├── test_meta_store.py         # Pytest: memory-store-backed meta operations
            ├── test_pattern_lifecycle.py  # Pytest: lifecycle counter mechanics (strengthen, decline, archive)
            ├── test_wiki_git.py           # Pytest: clone, commit_meta retry, configure_identity
            ├── test_pr_conversation.py    # Pytest cases: bot-self filter, prefix anchoring, prompt-injection regression
            ├── test_diff_hygiene.py       # Pytest cases: stub decisions, byte-cap, lockfile preservation, _main() CLI entry
            ├── test_tool_exec.py          # Pytest adversarial cases (30+): realpath jail, DENY_GLOBS, deny-glob direction, pathspec bypass forms
            ├── test_agent_md.py           # Pytest: frontmatter parsing, model/speed parsing, lru_cache behavior
            ├── test_wiki_cap.py           # Pytest: byte-ceiling enforcement, safe trim ladder, fail-open + [cap][warn], idempotence, kill switch
            ├── test_env.py                # Pytest: env_int/env_float/env_bool byte-identical fallback + warn-once, report_env unknown-key detection
            ├── test_pre_commit_hook.py    # Pytest: hook security posture — secret-free script env, out-of-band trust gate, end-to-end untrusted-script-not-run proof
            ├── test_port_refactor_lens.py # Pytest: locks the code-reviewer §7 behavioral-diff lens text + its reach into the assembled solo prompt
            └── test_self_referential_guard.py # Pytest: locks the #273 self-referential-PR guard in review-verifier.md into managed/headless/CLI/solo prompts (single-source reach)
```

## Services / Components

| Component | File | Role |
|---|---|---|
| CLI Orchestrator | `plugins/air/commands/review.md` | 13-step pipeline: parse, fetch, review, verify, post, learn |
| CLI Self-Review | `plugins/air/commands/review-self.md` | `--self` / `--full` / `--fix` modes — local diff or full-codebase audit, output to console |
| CLI Respond | `plugins/air/commands/review-respond.md` | `--respond` mode — auto-classify findings as fixed/disputed/acknowledged from local commits |
| CLI Solo Review | `plugins/air/commands/review-solo.md` | `--solo` / `--gate` modes — single Fable agent with six lenses, advisory-first; `--gate` enables blocking verdict |
| CLI Learn | `plugins/air/commands/learn.md` | Wiki cleanup + KAIROS history + counter reset |
| Managed Driver | `managed/review.py` (re-exports from submodules) | Upstream prep (PR fetch, state gates, build context, codex Pattern B) + single coordinator session (or solo/headless session if `AIR_REVIEW_MODE` set) + post comment + verdict; signal/atexit cleanup; SSE/REST event-stream race recovery; billing-aware structured fallback |
| Headless Driver | `managed/headless.py` | Experimental `messages-api` mode: self-hosted specialist + verifier loop without Managed Agents API. Runs specialists in parallel via `asyncio.gather`, then verifier via `asyncio.to_thread`. Fail-closed gates: missing blocker-lens, diff-truncated, anti-decoy raw-output. Dispatched from `review.py` when `AIR_REVIEW_MODE=messages-api`. P1: precomp + pattern staging. P2: same-PR re-review mode + learning write-back. Conversation-only re-review (default ON): a re-request at an already-reviewed head with new developer comments and no code delta runs a verifier-only re-adjudication of prior findings against the comments (`AIR_REREVIEW_ON_COMMENTS=0` to disable). Kill-switches: `AIR_HEADLESS_PATTERNS`, `AIR_LEDGER_PIN`. (PR #187+, PR #308) |
| Agent Loop | `plugins/air/lib/agent_loop.py` | Self-hosted messages-API agent loop: manages turn cycle, tool dispatch via `tool_exec.py`, cache-breakpoint rotation, max_turns cap. Shared by `headless.py` for both specialist and verifier calls. |
| Tool Executor | `plugins/air/lib/tool_exec.py` | Sandboxed tool executor for messages-api mode: Read, Grep, Glob (DENY_GLOBS + realpath jail), Bash (git-only: allowlisted verbs, `_GIT_DENY_FLAG_RE`, path-arg screen, pathspec magic/wildcard guard, `--no-index` blocked). Tool output wrapped in `<untrusted-tool-output>` with tag-escape via `agent_loop._defang_control_tags` (regex-based, PR #245). |
| GitHub Client | `managed/github_client.py` | All GitHub API I/O: `_gh_request` (retry + timeout), `_github_paginate`, `fetch_pr_diff`, `fetch_inter_diff`, `apply_diff_hygiene`, `submit_review_verdict`, `build_conversation_block`. Extracted from `review.py` in PR #142. Oversized PRs (>300 files) that hit GitHub's per-page file-list truncation fall back to a local `git diff` rescue fetch. |
| Verdict Parser | `managed/verdict.py` | Verdict extraction and classification: `extract_review_body`, `should_request_changes`, `count_blockers`, `extract_reviewed_at_sha`, `_backfill_verdict_if_missing`. Footer regex anchored on literal phrase (not `\b`). |
| Session Runner | `managed/session_runner.py` | Anthropic session lifecycle: `run_session`, `_list_events_paged`, SSE quiet→REST drain, `StopAsyncIteration`→REST polling fallback, `LIVE_SESSIONS`, terminal-state constants. |
| Prompts | `managed/prompts.py` | Prompt assembly: `build_pr_context`, verifier_task template, `format_prior_statuses_block`, `_mint_heredoc_sentinel`. |
| Managed Learn | `managed/learn.py` | Cloud-side wiki maintenance trigger (managed + legacy-wiki repos); resets `.air-meta.json` post-run |
| Learn Cron Driver | `managed/learn_cron.py` | Out-of-band scheduled learn: enumerates due store-backed repos (list/dry-run/live), reuses `meta.should_trigger_learn` + `meta._learn_lock_live`; single-repo-scoped, never enumerates a fleet |
| Headless Learn | `managed/learn_headless.py` | MA-independent learn for store-backed repos: map/reduce of single-shot `messages.create` calls per curatable file, concurrent, deterministic sha256-preconditioned writes; size-floor, fidelity, and truncation guards protect the store |
| Wiki Cap Enforcer | `plugins/air/lib/wiki_cap.py` | Deterministic per-file byte ceiling on wiki artifacts; safe class-aware trim ladder, fail-open with `[cap][warn]`; called by `render_store_to_wiki.py`, `learn.py`, and CLI `learn.md` |
| Managed Setup | `managed/setup.py` | Creates/updates 5 specialist agents + air-coordinator + (conditional) air-solo-reviewer from the same prompts |
| Memory Store | `managed/memory_store.py` | Per-repo Anthropic memory-store helpers (list/read/write memories); source of truth for store-backed repos. `read_memory`/`write_memory` list the file's directory (`_dir_prefix`, directory-shaped `path_prefix`) and filter client-side — the Memories API dropped `order_by` and bounded `depth` server-side |
| Pattern Writer | `managed/pattern_writer.py` | Deterministic per-review pattern updates to the memory store; replaces coordinator TURN 3 wiki bash on store-backed repos |
| Store→Wiki Render | `managed/render_store_to_wiki.py` | Renders memory store → git wiki pages (REVIEW.md, GLOSSARY.md, etc.) deterministically; inverse of migrate |
| Wiki→Store Migrate | `managed/migrate_wiki_to_store.py` | One-shot idempotent migration from git wiki to memory store; used when onboarding a repo to store-backed mode |
| Workspace Store Migrate | `managed/migrate_workspace_stores.py` | One-shot store→store copy across org workspaces (sha256-verified, idempotent); used when API keys move workspaces |
| Salvage Reviewer | `managed/salvage_review.py` | Drains a finished coordinator session from an orphaned CI run and posts the review retrospectively; CLI script with dry-run default |
| Coordinator (Managed) | `plugins/air/agents/coordinator.md` | Strict 3-turn `callable_agents` protocol: TURN 1 dispatch 4 specialists in parallel; TURN 2 dispatch verifier with all specialist findings + verifier_task template; TURN 3 emit verdict verbatim + bash wiki update with rebase-retry |
| Code Reviewer | `plugins/air/agents/code-reviewer.md` | Bugs, error handling, design, comment rot (Sonnet — temporarily, PR #169) |
| Security Auditor | `plugins/air/agents/security-auditor.md` | 31-item security checklist + resource exhaustion (Sonnet — temporarily, PR #169) |
| Simplify | `plugins/air/agents/simplify.md` | Code Reuse, Code Quality, Efficiency — 3 dimensions, read-only (Sonnet) |
| Git History Reviewer | `plugins/air/agents/git-history-reviewer.md` | Blame, churn, recurring issues (Haiku since PR #46) |
| UI Copy Reviewer | `plugins/air/agents/ui-copy-reviewer.md` | UI/copy/a11y review for user-facing diffs; conditional dispatch via `_diff_touches_ui` (Sonnet); CLI/TUI opt-in via PROJECT-PROFILE `## User-Facing Copy Paths` section (PR #130, PR #134) |
| Review Verifier | `plugins/air/agents/review-verifier.md` | False-positive filter, confidence score, 6-verdict classification (Sonnet since PR #46) |
| Codex (optional) | external (`codex-companion.mjs` / `codex review --base <sha>`) | GPT-5.4 second-opinion specialist; managed launches via `_start_codex_task` overlapping with precomp/store I/O via `asyncio.to_thread`; narrow env + html.escape on output |
| Drift Hook | `plugins/air/hooks/pre-commit-drift.py` + `builtin-checks.sh` | Pre-commit guard against doc/version drift; runs `.air-checks.sh` only if both executable AND trusted (`AIR_TRUSTED_CHECKS` env var or a `<git-dir>/air-checks.trusted` marker, PR #247 — secret-free `_ENV_ALLOWLIST` env, trust scoped to repo path not script content), else falls back to built-in version-mirror checks with a nudge |
| Wiki/Meta Helpers | `plugins/air/lib/meta.py`, `plugins/air/lib/wiki_git.py` | Counter logic (threshold: 15 reviews / 14 days, changed from 5/2 in PR #81), wiki clone/push with `pull --rebase` retry, token redaction in error logs |
| Pattern Lifecycle | `plugins/air/lib/pattern_lifecycle.py` | Deterministic author-pattern counter mechanics (strengthen, clean-counter advance, decline, archive) without LLM judgment; shared by `pattern_writer.py` and future CLI path |
| PR Conversation Merger | `plugins/air/lib/pr_conversation.py` | Merges issue / review / inline-review-comment fetches into a chronological `<pr-conversation>` block; filters bot's own findings via `BOT_REVIEW_PREFIXES` + login double-check; truncates bodies to 1500 chars, caps at 100 entries |
| Solo Prompt Assembler | `plugins/air/lib/solo_prompt.py` | Assembles the `air-solo-reviewer` system prompt by merging the 5 specialist agent prompts; shared by CLI (`review-solo.md` Step 1) and managed (`setup.py`); replaces inline `assemble_solo_prompt` previously in `setup.py` |
| CLI Verdict Gate | `plugins/air/lib/verdict.py` | Stdlib-only verdict parsing and APPROVE/REQUEST_CHANGES decision (`--decide`); shared by CLI `review.md` Step 12 and managed `verdict.py` (via shim import); contains `_BLOCKER_CATEGORIES` for `AIR_CATEGORY_FLOOR` gate and `build_carry_forward_ledger` / `pin_and_resurrect` for severity-pin |

## Test Locations

- **Pytest (CI-run)**: `plugins/air/lib/tests/test_meta.py`, `test_meta_store.py`, `test_pattern_lifecycle.py`, `test_wiki_git.py`, `test_pr_conversation.py` (bot-self filtering, prompt-injection regression), `test_tool_exec.py` (30+ adversarial sandbox cases), `test_diff_hygiene.py` (stub decisions, byte-cap, lockfile, `_main()` CLI entry), `test_agent_md.py`, `test_wiki_cap.py` (byte-ceiling enforcement, safe trim ladder, fail-open, idempotence), `test_env.py` (tolerant parsing fallback/warn-once, unknown-key drift), `test_pre_commit_hook.py` (secret-free script env, trust gate, untrusted-script-not-run), `test_port_refactor_lens.py` (locks the code-reviewer §7 behavioral-diff lens text + its reach into the assembled solo prompt), `test_self_referential_guard.py` (locks the #273 self-referential-PR guard into every prompt assembly path). Wired through `.github/workflows/air-lib-tests.yml`.
- **Pytest (CI-run, `managed/`)**: `managed-tests.yml` runs network-free managed suites on PRs touching `managed/**` or `plugins/air/lib/**`: `test-extract.py`, `test-ui-scope.py`, `test-promote-fastpath.py`, `test-render.py`, `test-reliability.py`, `test-verdict.py`, `test-cost-wins.py`, `test-precomp.py`, `test-multiagent.py`, `test-gate-orphan.py`, `test-diff-fallback.py`, `test-headless.py` (also covers origin-anchor, related-PRs, `AIR_NO_APPROVE`), `test-agent-md.py`, `test-agent-loop.py`, `test-learn-cron.py`, `test-learn-headless.py`, `test-memory-store-api.py` (Memories-API SDK-signature conformance + `order_by`/`depth`-removal regression), `test-pattern-writer.py` (case-tolerant author-path resolution, fidelity checks). Requires `managed/requirements.txt` installed; Python 3.12. No live API calls. Collection driven by root `pyproject.toml` (`python_files = ["test_*.py", "test-*.py"]`) so a new hyphenated suite can't silently drop off CI.
- **Manual smoke tests** (`managed/`): `test-session.py` (9-test API verification), `test-learn.py` (wiki round-trip), `test-parallel.py` (parallel sub-agent execution — also doubles as readiness probe for the `callable_agents` runtime). These make live API calls and require `AIR_BOT_TOKEN` / a live Anthropic endpoint — manual-run only.
- **Dogfooding**: `air-review.yml` runs the managed reviewer on this repo's own PRs (gated on `review_requested` + `requested_reviewer.login == 'air-machine'` to keep cost predictable).
- **CI drift checks**: `drift-checks.yml` runs `.air-checks.sh` (Checks A-I) on every PR/push to main, independent of the local pre-commit hook — closes the bypass gap for `--no-verify`, non-Claude commits, and GitHub-web edits.

No live `/air:review` integration tests — testing is dogfood-driven (run on PRs, observe).

## CI/CD Setup

| Workflow | Purpose |
|---|---|
| `managed-review.yml` | Reusable workflow consumed by other repos via `uses:` — runs `managed/review.py` against an open PR; concurrency group falls through to `github.run_id` for empty `pr_number` inputs; `cancel-in-progress: true` (verdict-mid-flight window documented inline) |
| `air-review.yml` | Dogfood caller (PR + workflow_dispatch with `pr_number` / `closed` string inputs); review-requested gate filters to the `air-machine` reviewer |
| `air-lib-tests.yml` | Pytest CI for `plugins/air/lib/` on PRs touching `lib/**` |
| `managed-tests.yml` | Pytest CI for network-free `managed/test-*.py` suites on PRs touching `managed/**`; Python 3.12, no secrets needed |
| `air-learn-cron.yml` | Reusable `workflow_call` for out-of-band learn (list/dry-run/live), single-repo-scoped; private fleet repos call it via their own `air-learn-cron.caller.yml` on their own schedule with their own secrets — never enumerates the fleet or carries a fleet-wide token |
| `drift-checks.yml` | Runs `.air-checks.sh` (Checks A-I: version mirrors, gate-anchor lockstep, frozen-contract locks) on every PR/push to main — catches drift from commits that bypass the local pre-commit hook |
| `release-please.yml` | release-please-action: opens release PR on every push to main; merging that PR tags + creates a GitHub Release |

Plugin distribution: push to `main`. Marketplace consumers receive updates automatically. Managed-agent consumers reference `@main` (or pin to a release SHA) in their workflow `uses:`.

## Deploy Mechanism

- **CLI Plugin**: `git push origin main` → users on `/plugin marketplace add VorobiovD/air` + `/plugin install air@air` get updates automatically through Claude Code's plugin system.
- **Managed Agent**: consumers add `.github/workflows/air-review.yml` referencing `VorobiovD/air/.github/workflows/managed-review.yml@main` plus `ANTHROPIC_API_KEY` and `AIR_BOT_TOKEN` org secrets. First PR auto-bootstraps the 5 specialist agents + coordinator via `setup.py`; subsequent PRs reuse them.
- **Releases**: release-please opens a release PR with version bump + CHANGELOG; merging tags `v1.x.y` and creates a GitHub Release. `extra-files` in `.release-please-config.json` lists the files that carry version markers (`plugins/air/.claude-plugin/plugin.json`, `README.md`, `plugins/air/README.md`, `CLAUDE.md`, `docs/architecture.md`).

## Manifest Files

Present:
- `plugins/air/.claude-plugin/plugin.json` — version source of truth (1.51.0)
- `.claude-plugin/marketplace.json` — marketplace listing
- `plugins/air/hooks/hooks.json` — Claude Code hook registration
- `.release-please-config.json`, `.release-please-manifest.json` — release-please state
- `managed/requirements.txt` — managed-only Python deps (anthropic, requests)
- `pyproject.toml` — pytest-only config (`python_files = ["test_*.py", "test-*.py"]`); no build system or packaging, exists solely so `pytest` auto-collects the hyphenated `managed/test-*.py` suites alongside the underscored `plugins/air/lib/tests/test_*.py` ones (PR #253 — a hand-listed CI suite silently dropped a file before this)
- `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/*.md`

Absent: `go.mod`, `package.json`, `Cargo.toml`, `composer.json`, `Makefile`, `Dockerfile`, `*.tf`, `template.yaml`, `samconfig.toml`, `buildspec.yml`. Top-level `requirements.txt` deliberately absent — `plugins/air/lib/` is stdlib-only by design so it can be invoked from CLI markdown without an install step.

---

## Review Focus Rules

File-pattern-specific checks for review agents:

### `plugins/air/agents/*.md` (Agent Definitions)

- **Prompt injection resistance:** All user-controlled inputs (PR title, body, commit messages, developer comments, blame output, **prior review bodies in re-review mode**, **`<pr-conversation>` / `<conv-comment>` blocks**, **`<codex-findings>` block (managed)**, **`<untrusted-tool-output>` block (messages-api headless)**) must be wrapped in XML tags with untrusted-input warnings AND `html.escape`-d before interpolation. Raw user content flowing into agent instructions is a finding. Conversation merger must escape attributes with `quote=True` and bodies with `quote=False`, cap at 100 entries (newest kept) with a `<conv-truncated total="N" shown="K"/>` marker, and truncate body content to 1500 chars. Codex output gets the same shape on the managed path — escape + length cap before the `<codex-findings>` interpolation; an unsanitized echo of `</codex-findings>` in codex stdout closes the wrapper and exposes the remainder as untagged prompt text. **Tool-loop output** (messages-api path, PR #245): `agent_loop._defang_control_tags` (regex, not string-replace) before wrapping — PR-author-controlled file content can contain the closing tag literal. `managed/headless.py`'s two verifier-facing wraps (specialist/codex findings) do NOT call this and remain unescaped (open pre-existing gap).
- **Untrusted control plane:** When agent behavior is gated on PR comments (e.g., re-review mode looking for prior `## Code Review` comments), filter by bot identity (`user.login`, `performed_via_github_app`) before treating a comment as authoritative. Any-author selection is spoofable. The `<pr-conversation>` merger uses `_is_bot_self` (login + anchored `BOT_REVIEW_PREFIXES` double-check) to exclude the bot's own findings from the conversation context — when `bot_login` is unresolvable, prefer rendering an empty block (`pr_conv_block = "none"`) over leaking the bot's own numbered findings as untrusted-but-unfiltered context.
- **Coordinator protocol contract (managed, v1.9.0+):** `coordinator.md` is load-bearing — its strict 3-turn protocol (TURN 1 parallel-dispatch 4 specialists, TURN 2 dispatch verifier, TURN 3 verbatim verdict + bash wiki update) currently declares `bash, read, grep, glob` tools; `read`/`grep`/`glob` support workspace-handoff file operations and the PR #168 runtime-guard (fails loud when invoked outside the managed runtime). The original PR #59 "bash-only" fix against coordinator regurgitation is now enforced by the strict protocol + RUNTIME GUARD instruction rather than by tool denial alone — adding broad tools back has the same regurgitation risk if the instruction boundary is ever breached; watch for coordinator freelancing. Every placeholder in commit-message templates (`<pr_number>`) must be explicitly instructed for substitution, or threaded through from the orchestrator-built user message (PR #41 #3). Hardcoded specialist counts and literal name lists in the prompt drift on fan-out changes — express counts as `len(SPECIALIST_AGENTS)` upstream or pass them in the user-message PR Context block.
- **Instruction clarity:** Each agent should have clear, unambiguous instructions. Vague directives like "check for issues" without specifics are a finding.
- **Severity definitions:** Confirm agents use the standard 4-level severity (blocker/medium/low/nit) consistently. No ad-hoc severity scales. Re-review status set: FIXED, NOT FIXED, PARTIALLY FIXED, DEFERRED, DISPUTED. DEFERRED on a blocker gates by defense-in-depth (verifier prompt forbids it; code gate enforces; see `_GATING_SEVERITIES = {"blocker"}`).
- **Tool scope:** Verify the `tools:` frontmatter only grants what the agent actually needs. `Bash` should be permitted only for `git blame` / `git log` (documented in a frontmatter comment). Read-only agents (simplify) must not have `Bash`. Coordinator should declare only `bash`.
- **Wiki file reads:** Each agent should read PROJECT-PROFILE.md, GLOSSARY.md, ACCEPTED-PATTERNS.md, and SEVERITY-CALIBRATION.md from the orchestrator's session temp directory (`Wiki files directory:` field in PR Context) when available. Missing reads mean the agent ignores learned patterns.
- **Confidence thresholds:** The verifier must use 60 as the default cutoff. Check that SEVERITY-CALIBRATION.md per-agent overrides are respected when present.
- **Model tiering (v1.5.0+:** Agents are no longer all-Opus. Standard tiering: `code-reviewer` and `security-auditor` on Opus (speed:fast); `simplify`, `review-verifier`, and `coordinator` on Sonnet; `git-history-reviewer` on Haiku. **Current temporary state:** `code-reviewer` and `security-auditor` downgraded to Sonnet due to workspace Opus rate-limiting — revert to Opus+speed:fast when the tier is re-enabled. Cost-claim documentation must reflect the per-model boundary; prompt-cache claims must say "within each model family", not aggregate across the fan-out.

### `plugins/air/commands/*.md` (CLI Orchestration)

- **Shell command correctness:** All embedded bash must handle failures gracefully (`2>/dev/null`, `|| true`, explicit error checks). `&&`/`||` are equal-precedence and left-associative — guard `cd` separately rather than chaining `cd && a && b || true` (PR #39 blocker). Commands must not silently corrupt state on failure.
- **Symmetric branches:** When `review.md` and `review-self.md` (and `review-respond.md`) share a flow shape, gate logic must be mirrored. New flags / new sub-steps added to one must propagate to the others. Bash-comment-only directives in one branch where the sibling has an explicit `>>> AUTO-TRIGGER DECISION <<<` block are a flow-routing gap. When a managed-only fix lands (carry-forward suppression in PR #51), document the CLI gap explicitly or close it.
- **Flag combination guards:** New flags that route through existing flows must reject incompatible combos (e.g., `--closed` + `--self` / `--full` / `--respond`, `--respond` + `--fresh` / `--rewrite` / `--re-review`). The guard must run BEFORE the flow-diverters that would short-circuit past it.
- **API call efficiency:** Step 4 batches `gh pr view` into a single multi-field call. Re-review mode (Step 6) deduplicates `find_prior_review` and `fetch_comments_since` against the same endpoint. New steps that re-fetch what an earlier step already got are a finding.
- **Temp file cleanup:** All `/tmp/` writes use the session-scoped `$AIR_TMP=$(mktemp -d "/tmp/air-XXXXXX")` so parallel runs don't collide. Hard-coded `/tmp/air-…` paths bypass the GC; new bare-`/tmp/` writes are findings (PR #21 found 5 such regressions).
- **Race conditions in parallel agents:** All 5 reviewers (4 agents + Codex) must launch in a single parallel batch. Sequential launches are a performance bug.
- **Wiki push safety:** `git diff --quiet --cached || git commit && git push` to avoid empty commits. Wiki push for `.air-meta.json` should go through `wiki_git.commit_meta` so it inherits the `pull --rebase` retry; hand-rolled push chains in new code race with concurrent CI (PR #41 coordinator wiki push lacks the retry).
- **Counter/meta file handling:** Reads/writes go through `lib/meta.py` (`bump`, `check`, `reset`). New auto-trigger sites must use `meta.py`, not write `~/.claude/review-learn-meta.json` directly (legacy file, removed in v1.8.0). The wiki-backed `.air-meta.json` is the single source of truth.
- **Cross-repo guards:** When `CROSS_REPO=true`, verify wiki, blame, churn, and learn operations are all skipped.
- **`AIR_PLUGIN_ROOT` derivation:** Step 0 of every command that calls `python3 "$AIR_PLUGIN_ROOT/lib/…"` must include the canonical glob-and-fallback derivation block, plus a guard that empties the var when unresolvable (so downstream invocations skip cleanly instead of expanding to `/lib/…`). New commands missing this block are a finding.

### `plugins/air/lib/*.py` (Python Helpers)

- **Stdlib-only:** No third-party imports. Anything that needs `requests` belongs in `managed/`.
- **Token redaction:** Any subprocess error path that may surface the wiki URL (which embeds `x-access-token:<token>@github.com`) must route through `_redact()` from `wiki_git.py`. The full `CalledProcessError.__str__` echoes the `cmd` list; `TimeoutExpired.__str__` similarly expands the command with the token-bearing URL — redact both. Redact the entire message, not just `e.stderr`.
- **Pytest coverage:** Each new public function in `meta.py` / `wiki_git.py` / `pr_conversation.py` should ship with at least one happy-path test and one boundary/error test. Tests in `lib/tests/` are auto-run by `air-lib-tests.yml`. Prompt-injection regression tests (smuggled `</conv-comment>`, `</prior-review>`, `</codex-findings>`) belong with the merger that consumes those tags. New `tool_exec.py` sandbox requires adversarial test coverage for EACH bypass class (plain path arg, magic pathspec, wildcard pathspec, `--no-index`, tag injection) before shipping.
- **Constants:** Filenames like `.air-meta.json` and marker tuples like `BOT_REVIEW_PREFIXES = ("## Code Review\n", "## Code Review (Re-review)\n")` should have one canonical definition. Duplicating the literal across `meta.py` and `wiki_git.py`, or unanchored `startswith("## Code Review")` checks scattered across `commands/*.md`, is drift waiting to happen. Same shape for parser regexes (`_PRIOR_STATUS_RE` in `managed/review.py` — PR #51 had a re-implemented inline `pat`).
- **No single-call-site wrappers:** One-line passthroughs (`build_conversation_block(s) → s`), single-use aliases (`REVIEW_COMMENT_PREFIXES = BOT_REVIEW_PREFIXES`), redundant `str(s)` casts on values already known to be strings, and dead `try/except` around expressions that can't raise (`int(m.group(1))` over `\d+` — PR #51) add cognitive load without abstraction. Inline the call; drop the guard.

### `managed/*.py` (Managed Orchestrator)

- **Coordinator session contract (v1.9.0+):** The driver builds a coordinator user message containing the PR Context block, the optional `<codex-findings>` block, and the `<verifier-task>` template, then runs ONE `air-coordinator` session. `SPECIALIST_AGENTS` is the single source for the specialist count — every log/template/comment that cites the count must derive from `len(SPECIALIST_AGENTS)`, not a hardcoded literal. Coordinator wiki push from TURN 3 needs a `pull --rebase` retry (PR #41 #4); a bare `git push` races with `_update_learn_counter`'s concurrent push.
- **Sub-agent fan-out:** Inside the coordinator session, all 4 specialists launch in TURN 1 as parallel `callable_agents` `tool_use` blocks. The `open_threads` counter increments on `session.thread_created` and must decrement on every terminal sub-agent event (`thread_idle`, `thread_terminated`, `thread_error`) — a single missed event leaves the loop consuming "intermediate idle" until the outer 28-min `wait_for` fires.
- **Per-session timeout:** Every `run_session` call has an outer `asyncio.wait_for`. `COORDINATOR_TIMEOUT_SECS` (currently 2700s) + `SESSION_TIMEOUT_SECS` (codex, 600s) must fit under the workflow `timeout-minutes` (currently 60). Bumping one requires re-checking the other and the learn epilogue budget (~5 min).
- **SSE/REST event-stream race:** `run_session` consumes events from BOTH the SSE stream and the REST `events.list` endpoint. SSE quiet beyond `SSE_QUIET_S = 90s` → REST drain with `REST_RETRY_DELAYS` backoff. SSE closing mid-session via `StopAsyncIteration` → REST polling fallback with bounded total budget. Handlers must converge for both lag directions.
- **Billing-aware fallback comments:** `BetaManagedAgentsBillingError` (matched by the exact stable token, not bare "billing") and other terminated_reason paths emit a structured fallback comment with partial findings. The same constant feeds both branches.
- **Severity-aware verdict gates:** `_GATING_SEVERITIES = {"blocker"}`. The missing-severity default in `_count_gating_unfixed` / `extract_prior_statuses` is `"blocker"` so pre-v1.12 prior bodies retain conservative gating. `_PRIOR_STATUS_RE` is the single regex — both helpers share it via group indices.
- **Carry-forward suppression:** `CARRY_FORWARD_THRESHOLD = 2` module-level constant; the verifier_task emit text interpolates `{CARRY_FORWARD_THRESHOLD}+ consecutive rounds` so the user-visible text tracks the threshold.
- **Signal/atexit cleanup:** Live sessions tracked in `LIVE_SESSIONS` and interrupted on SIGINT/SIGTERM/SIGHUP. Module-import-time `signal.signal(...)` registration is fine; module-import-time `atexit.register(...)` is also fine — but the cleanup function itself must not call blocking HTTP on the main thread while the event loop is alive.
- **Untrusted input escaping:** `build_pr_context` must `html.escape` every user-influenced string interpolated into XML-tagged blocks (PR title, body, comments, **prior review body**, **codex findings**). Truncation must happen BEFORE escape, otherwise the escape can push the string back over the budget.
- **API failure surfacing:** GitHub helpers must distinguish "fetch failed" from "no data" — a 502 / 5xx / rate-limit must not collapse into the same return as "nothing found", or the orchestrator silently runs in the wrong mode.
- **Pagination:** Use a single `_github_paginate` helper rather than duplicating `Link: rel="next"` extraction across helpers.
- **Subprocess env:** Don't pass full `os.environ` to subprocesses (`setup.py`, `learn.py`); pass only the variables the child needs. For sandbox-bypass subprocesses (Codex `--dangerously-bypass-approvals-and-sandbox`), pass a narrow `env={PATH, HOME, USER, TERM, LANG}` so a prompt-injection payload can't read `AIR_BOT_TOKEN` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` from `/proc/<pid>/environ`. Don't run `learn.py` as a detached `Popen` from a CI job — the runner tears down before it finishes; either run synchronously or dispatch a separate workflow.
- **422 retry on review post:** GitHub PATCH/POST returning 422 on a verdict can be transient (closed-state race, mid-merge); retry with a short backoff before falling through to a structured run-failed comment.
- **Reviewed-at footer regex:** No word boundary on the trailing colon. Anchor on the literal phrase or use lookahead.
- **`AIR_NO_APPROVE` GitHub-semantics wrinkle:** A `COMMENT` verdict does NOT supersede the same account's prior `CHANGES_REQUESTED` (only APPROVE/REQUEST_CHANGES does) — a clean re-review under `AIR_NO_APPROVE` must call `dismiss_stale_air_verdicts(..., include_own=True)` to clear air's own prior block, or a fixed PR stays stuck. All three verdict-submission sites (`review.py` main + backfill, `headless.py`) must route through the single `resolve_verdict_event` helper, not a local approve/request-changes branch.
- **Marker constants:** `## Code Review` is referenced in 3+ sites. One module-level constant. PR #40 introduced `BOT_REVIEW_PREFIXES = ("## Code Review\n", "## Code Review (Re-review)\n")` as the canonical anchored tuple, but pre-existing `startswith("## Code Review")` sites in `commands/*.md` were not converged — converge them.
- **Producer/consumer ordering:** When a fetch URL uses `direction=desc` and a downstream consumer walks the list returning first-match assuming DESC, the contract lives in two docstrings. Prefer `max(..., key=lambda c: c["id"])` (or explicit boundary sort) over docstring-as-contract.
- **Bash↔Python path parity:** `pr_conversation.py` runs in both the bash CLI path (via `python3 lib/pr_conversation.py …` invocation in `commands/review.md`) and the managed Python path (via direct import in `managed/review.py`). Pagination behavior, sort/direction, anchored prefix matching, bot-identity scoping, and `--repo` flag application must match across both call sites.
- **Headless flow-gate consistency (messages-api mode):** Every execution path through `run_headless_review` that can fail MUST propagate failure via `sys.exit(1)` (or an `{"ok": False}` return that the caller immediately converts to `sys.exit(1)`). The pattern `if not result.get("ok"): sys.exit(1)` must be present at every headless dispatch site in `run_review`. New fail-closed gates (missing-blocker-lens, diff-truncated, anti-decoy) must each have an integration test that confirms the gate wiring, not just the detection logic.
- **Public/corporate boundary (`learn_cron.py`, `air-learn-cron.yml`):** The public air repo's reusable cron workflow must never enumerate a multi-repo fleet or carry a fleet-wide credential — every invocation is scoped to a single `owner/repo`, with each private fleet repo supplying its own secrets via its own caller stub. A change that makes `learn_cron.py` accept multiple repos from a single credential, or that has the public workflow read a fleet registry, breaks this boundary — flag it as a blocker-class finding.
- **Wiki-cap fail-open contract (`wiki_cap.py`):** `cap_files` must never blind byte-slice (`content[:N]`) and must never drop a rule body, glossary term, lifetime count, or active author pattern — only provably-redundant content (accumulated narrative, over-long ref-lists, over-long glossary tails). A file still over ceiling after the safe trim ladder ships whole with a `[cap][warn]` log line rather than being force-truncated. New callers of `cap_files`/`cap_dir` must preserve this fail-open behavior; a caller that treats the ceiling as a hard truncation point is a finding.
- **Learn write-back guards (`learn_headless.py`, store-backed repos):** Curation writes to the memory store must pass the size-floor (`AIR_LEARN_MIN_KEEP`), fidelity check (no dropped pattern/count/lifecycle-tag), and truncation guard (skip on `max_tokens` stop) before being committed. A new curation path that writes without these guards risks silently corrupting the pattern store — the guards are the store's only defense since curation is LLM-proposed.

### `plugins/air/hooks/*.{py,sh}` (Pre-commit Drift Hook)

- **Subprocess safety:** The hook is registered on PreToolUse for Bash, so it runs in the developer's shell. Any auto-execution of repo-checked-in scripts (`.air-checks.sh`) is a supply-chain escalation; requires BOTH executable-bit AND an explicit trust marker (`AIR_TRUSTED_CHECKS` / `<git-dir>/air-checks.trusted`, PR #247); the custom script then runs with a secret-free minimal env, same as built-ins. Trust is scoped to the repo path, not script content — a later swap of the trusted script auto-runs with no re-prompt (known open gap).
- **Bypass coverage:** Drift detection must catch `git commit -m`, `git -C <path> commit`, `git --git-dir=X commit`, and reject `--no-verify` only when present as a flag (not when the commit message contains the substring).
- **Cross-shell portability:** Glob patterns must work in macOS bash 3.2 (no `globstar`); use `find` over `**` when recursion is required.
- **Blocker-count gate integrity (`_BLOCKERS_SECTION_RE`, CHK-I):** The re-review gate must count blockers correctly whether the section heading is fresh (`### Blockers`) or decorated (`#### Blockers` on a re-review) — a heading-shape mismatch silently counts 0 blockers and un-gates ("H5 fail-open", hardened PR #248/#249). `.air-checks.sh`'s positive lock guarding the fresh heading stays unrenamed must anchor on the actual emitted template line, not a substring that also matches decorated/prose variants.

### `.github/workflows/*.yml` (CI Workflows)

- **Pinning:** Pin third-party actions to a SHA (or at minimum a major); floating `@v4` tags can be retagged. `googleapis/release-please-action@v4` should be pinned.
- **Permissions:** Every workflow needs an explicit top-level `permissions:` block with the minimum needed (`contents: read` for test-only jobs, `contents: write` + `pull-requests: write` for release-please).
- **Checkout credential persistence:** `actions/checkout@v4` defaults to `persist-credentials: true`, leaving `GITHUB_TOKEN` in `.git/config`. Set `with: persist-credentials: false` for jobs that don't push.
- **Concurrency:** Release / version-bump workflows need a `concurrency:` group to prevent parallel runs from racing. The expression should end with a `github.run_id` fallback so empty `pr_number` inputs degrade to per-run groups rather than bucketing all empty-input runs together. `cancel-in-progress: true` plus a post-comment verdict POST creates a verdict-mid-flight inconsistency window — document it inline or split the verdict POST out of the cancel scope.
- **Workflow input types:** `workflow_dispatch` boolean inputs come through as the literal strings `"true"` / `"false"`. Reusable callers must pass strings (not bools) to typed `workflow_call` inputs.
- **Timeout-minutes budget:** Must accommodate `COORDINATOR_TIMEOUT_SECS + SESSION_TIMEOUT_SECS + learn epilogue`. Bumps on either side require re-checking the cap (PR #41 #8, PR #43 bumped to 45 min, later 60).

### `*.json` (Metadata)

- **Schema validity:** `plugin.json` must have `name`, `description`, `version`, `author` fields. `marketplace.json` must conform to the marketplace schema. Trailing newline is conventional.
- **Version consistency:** `plugin.json` is the single source of truth. release-please's `extra-files` list must enumerate every file that carries the version (root README badge, plugin README badge, `docs/architecture.md`, `CLAUDE.md`). Files added since `extra-files` was last edited are silent drift.

### `README.md` / `CLAUDE.md` / `docs/architecture.md` (Documentation)

- **Mirror parity:** Root README and `plugins/air/README.md` are mirrors. Major sections (badges, "What's New", architecture diagram) added to one must be added to the other in the same PR.
- **Accuracy vs implementation:** Documented behavior must match command files. Stale step counts, outdated flag descriptions, agent-count mismatches (architecture says "4 specialists" while code wires 5), stale architecture names (`asyncio.gather` / `client-side fan-out` after moving to `callable_agents`), and forward-attributing changes to unreleased versions (PR #41 architecture doc claimed "v1.9.0" while `plugin.json` was at 1.8.0) are findings.
- **Fixed-cost figures drift:** Inline cost figures (`~$2.30`, `~$1.69`) calcify on the next pricing/tiering bump. Either compute from a constants table or note them as illustrative.
- **No secrets or internal URLs:** No API keys, internal endpoints, or infrastructure identifiers.

---

## Applicable Security Checks

From the 31-item security checklist in `plugins/air/agents/security-auditor.md`:

### Applicable Checks

**Checks: 8, 9, 13, 17, 20, 21, 22, 23, 29**

| # | Check | Why it applies |
|---|---|---|
| 8 | Command injection | Embedded bash in markdown prompts and `subprocess.run`/`subprocess.Popen` calls in `managed/*.py` and `lib/*.py` build shell commands from PR data (numbers, SHAs, repo names, paths). Malformed input could inject. The `python3 -c "$INTERPOLATED"` heredoc pattern in `learn.md` Step 7 is a fresh interpolation vector — use env vars + `os.environ['…']` for paths. **Headless sandbox:** `tool_exec.py` passes git commands to `subprocess.run(argv, shell=False)` — git pathspec arguments that look like plain tokens can still expand to secrets via `:(glob)`, `:(icase)`, `--no-index`, or wildcard patterns (fnmatch direction reversal). Every new pathspec class must be explicitly guarded. |
| 9 | Template / prompt injection | PR title, body, commit messages, developer comments, **prior review body**, **inter-diff**, **`<pr-conversation>` / `<conv-comment>` blocks**, **`<codex-findings>` block (managed)**, **`<untrusted-tool-output>` block (messages-api headless)** are interpolated into agent prompts. Without `html.escape` + bounded length + tag-anchored sanitization, adversarial content alters agent behavior. The re-review prior-body channel, the conversation-block channel, and the codex output channel form control planes that must be filtered by bot identity. The conversation merger must escape attributes with `quote=True` and bodies with `quote=False`, cap at 100 entries (newest kept) with a `<conv-truncated>` marker, and truncate body content to 1500 chars. Codex output gets the same shape (escape + cap, PR #41). Tool output: `agent_loop._defang_control_tags` (regex) before interpolation, `agent_loop.py` call site only — `managed/headless.py`'s verifier-facing wraps are unescaped. The comment-based "prior SHA" lookup must compare against full 40-char SHAs (not prefix-match). |
| 13 | Secrets management | Plugin handles `GH_TOKEN` / `AIR_BOT_TOKEN` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`. Wiki clone URLs embed the token. `_redact()` in `wiki_git.py` strips token-bearing URLs from error logs; new error paths must route through it. CI logs are masked by the secret redactor; local terminal output is **not** — bare `e.stderr` prints leak tokens to developers. `TimeoutExpired.__str__` also expands the command list including token-bearing URLs; route through `_redact()` or re-raise with a clean message. Codex subprocess gets `env={PATH, HOME, USER, TERM, LANG}` so a sandbox-bypassed payload can't read `/proc/<pid>/environ` for the other secrets. |
| 17 | No infrastructure secrets in code | Markdown files and Python source must not contain real endpoints, ARNs, account IDs, or API keys. Hardcoded private-key paths are a finding. |
| 20 | Temp file hygiene | All `/tmp/` writes go through `$AIR_TMP=$(mktemp -d ...)`; `find /tmp -maxdepth 1 -name 'air-*' -mtime +1 -exec rm -rf {} + 2>/dev/null` sweeps stale dirs at the start of each run. New bare `/tmp/air-…` paths bypass GC. KAIROS cache lives at `$HOME/.cache/air/kairos/` with TTL bounded by Step 0's `find -mtime +30 -delete`. Headless mode stages patterns to a tmpdir (`.air-patterns/`) under the target repo checkout; cleaned in `finally` block wrapping the verifier call. |
| 21 | Tool/permission minimality | Agent frontmatter grants `Read`, `Grep`, `Glob`, `Bash`. Each agent should only have what it uses. `Bash` is restricted to `git blame` and `git log`. Read-only agents (`simplify`) must not have `Bash`. Coordinator currently declares `bash, read, grep, glob`; `read`/`grep`/`glob` were restored for workspace-handoff file operations and the PR #168 runtime guard — the regurgitation safeguard is now enforced by protocol + RUNTIME GUARD rather than tool denial. EXCEPTION: coordinator toolsets set `default_config: enabled` because sub-agent delegation is an UNNAMED capability that rides the default — default-deny disables it on enforcing runtimes (silent solo-improvisation). The named-tool surface is unchanged (explicit enable/disable matrix over `NAMED_TOOL_VOCABULARY` in setup.py); the acknowledged trade-off is that future unnamed runtime capabilities are auto-granted — watch managed-agents release notes and extend the vocabulary when new named tools appear. Do not re-flag. CI workflows need explicit `permissions:` blocks (least-privilege). |
| 22 | External API exposure | Calls go to GitHub/GitLab via the platform CLIs and to Anthropic via the SDK. Codex (OpenAI) is **opt-in** and gated on `OPENAI_API_KEY`. `npm install -g @openai/codex` is unpinned — a fresh supply-chain surface; pin to a known version when feasible. Codex on managed runs with sandbox+approvals bypassed — the narrow `env=` on the subprocess is the primary defense. |
| 23 | Hardcoded paths/versions | Codex integration uses `find` + `sort -V \| tail -1` to locate the plugin and pick the latest version. The `~/.claude/plugins/cache/air/air/*/` glob silently no-ops on alternative install layouts. Floating `@v4` tags on third-party Actions are pinning drift. Hardcoded specialist counts inside coordinator prompts and verifier templates drift on fan-out changes — derive from `len(SPECIALIST_AGENTS)`. |
| 29 | Resource exhaustion | `managed/review.py` runs long-lived async sessions; SIGTERM cleanup must interrupt them or billing leaks. Codex `npx` subprocess can hang; `asyncio.wait_for` is required. Atexit/signal handlers must not deadlock or block. Coordinator `open_threads` counter must decrement on every terminal sub-agent event (PR #41 #9). SSE/REST race recovery (PR #61, PR #62) bounds the orphan-session window when one side lags. Headless specialists gather: `asyncio.wait_for` required; without it a stalled API stream hangs indefinitely with no backstop except the GHA SIGKILL. |

### Skipped Checks

| # | Check | Reason |
|---|---|---|
| 1-6 | Sensitive data / compliance (all 6) | No regulated or personal data handling. air reviews other people's code; it does not process PII/PHI in its own pipeline. |
| 7 | SQL injection | No database. |
| 10 | Path traversal | User-controlled paths are bounded to `/tmp/air-XXXXXX` (mktemp) and `~/.cache/air/kairos/<repo-hash>`; PR data flows through `gh` CLI, not raw filesystem. Headless tool executor uses a realpath jail to the target repo checkout. |
| 11 | API key validation | No HTTP server. |
| 12 | IAM scope | No AWS resources. |
| 14 | Handler boundaries | No HTTP handlers. |
| 15 | Pattern validation | Inputs are PR numbers / URLs parsed by `gh`/`glab`. Re-review SHA regex (`{7,40}` hex prefix) is intentional but must be anchored against full-SHA equality at compare time. |
| 16 | YAML loading | No YAML parsing in plugin code. Frontmatter is handled by Claude Code runtime; workflow YAML is parsed by GitHub Actions. |
| 18 | Error detail leakage | GitHub error bodies are bounded (`:200` / `:500` slices in `managed/review.py`). Local-terminal stderr was a token-leak vector; covered by check 13. |
| 19 | CORS | No web server. |
| 24-28 | Silent failures | Silent failures ARE in scope where they affect orchestrator semantics (e.g., `fetch_inter_diff` collapsing 5xx into "no diff", or the dead `AIR_WIKI_PUSH_FAILED` detection in PR #41 that never fired), but covered by check 9 (control-plane integrity) rather than item-by-item under 24-28. |
| 30-31 | Resource exhaustion (event listeners, connection pools) | Subset of 29; coverage above. |
