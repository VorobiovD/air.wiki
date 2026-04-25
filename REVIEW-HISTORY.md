# Review History — Auto-generated from PR Comments

Last generated: 2026-04-25
PRs analyzed: 30 (14 with review comments)

## Finding Frequency

| Finding pattern | Count | Last seen | PRs |
|---|---|---|---|
| Stale documentation / metadata after implementation changes | 28 | PR #39 | #1, #11, #12, #14, #18, #20, #21, #22, #23, #28, #30, #33, #34, #36, #38, #39 |
| Symmetric-branch / flow-routing gap (`review.md` ↔ `review-self.md` ↔ `review-respond.md`, create vs update path) | 16 | PR #39 | #1, #11, #12, #20, #21, #22, #23, #28, #30, #33, #38, #39 |
| Aspirational / inaccurate prose (cost claims, docstring promises, TODO-style comments shipped) | 9 | PR #39 | #11, #20, #21, #23, #27, #28, #39 |
| Untrusted input not escaped / not bounded before reaching specialist prompts | 4 | PR #28 | #14, #21, #28 |
| API failure collapsed into "no data" with no operator signal (5xx / 404 / rate-limit) | 4 | PR #28 | #28 |
| Token-bearing wiki URL leaks through subprocess error paths | 3 | PR #39 | #23, #39 |
| Async lifecycle gap (gather error semantics, missing `wait_for`, signal/atexit cleanup) | 12 | PR #38 | #14, #23, #27, #38 |
| Hardcoded counts / pinned strings duplicated across files (`claude-opus-4-7`, agent count, `## Code Review` marker) | 8 | PR #39 | #20, #23, #28, #38, #39 |
| Unguarded flag combination | 4 | PR #33 | #1, #30, #33 |
| Bash precedence / quoting in shell chains | 4 | PR #39 | #21, #30, #39 |
| Two-phase API loops with redundant fetches (pagination duplication, double endpoint hit) | 3 | PR #28 | #11, #23, #28 |
| Pinning gap (floating `@v4` action tag, unpinned `npm install`, hardcoded private-key path) | 4 | PR #38 | #14, #36, #38 |
| CI workflow permissions / `persist-credentials` / concurrency | 4 | PR #39 | #36, #39 |
| Workflow input typing (`workflow_dispatch` bool vs string) | 1 | PR #30 | #30 |
| Pre-commit hook bypass coverage / cross-shell portability | 4 | PR #22 | #22 |
| Self-review author identification mismatch | 1 | PR #11 | #11 |
| Test coverage gap (race not covered, new helper without unit test) | 4 | PR #39 | #22, #28, #39 |
| Imports / module-level side effects (inline imports, atexit/signal at import time) | 4 | PR #27 | #14, #27 |
| Resource leak (orphan subprocess, unclosed client, in-progress sessions on shutdown) | 4 | PR #38 | #14, #23, #27, #38 |

## File Hot Spots

| File/directory | Findings | PRs touching |
|---|---|---|
| `managed/review.py` | 86 | #14, #21, #23, #27, #28, #38, #39 |
| `docs/architecture.md` | 16 | #14, #18, #20, #21, #22, #23, #28, #34, #36, #38 |
| `plugins/air/commands/review.md` | 16 | #1, #8, #11, #12, #18, #21, #28, #30, #33, #39 |
| `CLAUDE.md` | 15 | #1, #14, #18, #20, #22, #28, #34, #38, #39 |
| `managed/setup.py` | 13 | #20, #23 |
| `managed/README.md` | 12 | #14, #20, #23, #28, #30, #33, #38, #39 |
| `plugins/air/commands/learn.md` | 12 | #1, #11, #21, #22, #39 |
| `README.md` | 11 | #1, #12, #18, #20, #22, #28, #30, #33, #34, #38, #39 |
| `plugins/air/commands/review-self.md` | 8 | #18, #21, #33, #39 |
| `plugins/air/lib/wiki_git.py` | 7 | #39 |
| `plugins/air/README.md` | 7 | #20, #22, #23, #34, #38, #39 |
| `.github/workflows/managed-review.yml` | 7 | #14, #23, #30, #31 |
| `plugins/air/hooks/pre-commit-drift.py` | 5 | #22 |
| `managed/learn.py` | 5 | #14, #39 |
| `plugins/air/lib/meta.py` | 3 | #39 |
| `managed/api.py` | 3 | #14, #23 |
| `plugins/air/hooks/builtin-checks.sh` | 3 | #22, #36 |
| `plugins/air/agents/code-reviewer.md` | 4 | #11, #18 |
| `plugins/air/commands/review-respond.md` | 2 | #18, #21 |
| `.github/workflows/release-please.yml` | 4 | #36 |

## Author Trends

| Author | Total findings | Blockers | Clean PRs | PRs reviewed | Most common pattern |
|---|---|---|---|---|---|
| VorobiovD | 163 | 10 | 0 | 18 | Stale documentation / metadata sync |

## Timeline

| PR | Date | Title | Author | Findings | Blockers | Iterations |
|---|---|---|---|---|---|---|
| #39 | 2026-04-24 | feat: wiki-backed shared /air:learn counter | VorobiovD | 16 | 2 | 4 |
| #38 | 2026-04-24 | feat: add Codex as a 5th managed-review specialist | VorobiovD | 11 | 0 | 1 |
| #36 | 2026-04-24 | feat: automate releases with release-please | VorobiovD | 9 | 0 | 2 |
| #34 | 2026-04-24 | chore: bump to v1.8.0 | VorobiovD | 4 | 0 | 1 |
| #33 | 2026-04-24 | fix: address 9 findings from PR #30's post-merge review | VorobiovD | 4 | 0 | 2 |
| #30 | 2026-04-24 | feat: allow opt-in review of closed/merged PRs | VorobiovD | 9 | 0 | 1 |
| #28 | 2026-04-24 | feat: auto-detect re-review mode + skip-if-unchanged gating | VorobiovD | 14 | 3 | 2 |
| #27 | 2026-04-23 | fix: interrupt orphan sessions on driver shutdown | VorobiovD | 6 | 0 | 4 |
| #23 | 2026-04-23 | refactor: client-side orchestrator for managed reviews (v1.7.0) | VorobiovD | 20 | 3 | 2 |
| #22 | 2026-04-23 | feat: pre-commit drift-check hook (v1.6.0) | VorobiovD | 14 | 0 | 1 |
| #21 | 2026-04-23 | fix: session-scoped /tmp to prevent parallel-run collisions (v1.5.1) | VorobiovD | 10 | 2 | 1 |
| #20 | 2026-04-23 | perf: model tiering + prompt-cache discipline (v1.5.0) | VorobiovD | 14 | 0 | 1 |
| #18 | 2026-04-23 | feat: 10 improvements from real-world usage feedback | VorobiovD | 6 | 0 | 1 |
| #14 | 2026-04-11 | feat: Managed Agent for automated PR reviews | VorobiovD | 10 | 0 | 5 |
| #12 | 2026-04-09 | feat: expand agent checklists — reuse, quality, efficiency | VorobiovD | 5 | 0 | 1 |
| #11 | 2026-04-09 | feat: author pattern lifecycle + review pipeline fixes | VorobiovD | 6 | 0 | 1 |
| #8 | 2026-04-09 | (earlier) | VorobiovD | 2 | 0 | 1 |
| #1 | 2026-04-09 | (earlier) | VorobiovD | 7 | 0 | 1 |

PRs in the analysis window with **no review comments** (chore / version-bump / fix passes that bypassed review): #15, #16, #17, #19, #24, #26, #29, #31, #32, #35. Excluded from author totals.
