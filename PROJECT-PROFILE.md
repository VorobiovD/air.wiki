# Project Profile — air

Last updated: 2026-04-11

## Overview

**air** is a Claude Code plugin for automated PR code review. It is not a compiled application. There is no build system, no test suite, no dependencies to install. The entire codebase is markdown files and JSON metadata.

- **Version:** 1.2.0
- **Author:** Dmytro Vorobiov
- **Install:** `/plugin marketplace add VorobiovD/air` then `/plugin install air@air`
- **Commands:** `/air:review` (13-step review pipeline), `/air:learn` (wiki cleanup/regeneration)

## Languages

| Language | Usage | Files |
|---|---|---|
| Markdown | Agent prompts, command orchestration, documentation | `agents/*.md`, `commands/*.md`, `README.md`, `CLAUDE.md` |
| JSON | Plugin metadata, marketplace definition | `plugin.json`, `marketplace.json` |
| Bash (embedded) | Shell commands embedded in markdown prompts | `commands/review.md`, `commands/learn.md` |

No Go, Python, TypeScript, Terraform, SAM, Docker, or compiled code.

## Frameworks / Runtime

- **Claude Code plugin system** — markdown-based agent definitions with YAML frontmatter
- **GitHub CLI (`gh`)** — all GitHub API interactions use `gh api` and `gh pr` commands
- **GitHub Wiki** — pattern storage (REVIEW.md, REVIEW-HISTORY.md, PROJECT-PROFILE.md, GLOSSARY.md, ACCEPTED-PATTERNS.md, SEVERITY-CALIBRATION.md)
- **Codex plugin** (optional external) — GPT-5.4 second-opinion reviewer via `codex-companion.mjs`

## Project Structure

```
air/
├── CLAUDE.md                           # Project conventions and architecture
├── README.md                           # User-facing documentation
├── CHANGELOG.md                        # Version history
├── CONTRIBUTING.md                     # Contribution guidelines
├── SECURITY.md                         # Security policy
├── LICENSE
├── .gitignore
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md        # PR template
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md               # Bug report template
│       └── feature_request.md          # Feature request template
├── .claude-plugin/
│   └── marketplace.json                # Marketplace distribution
└── plugins/air/
    ├── .claude-plugin/
    │   └── plugin.json                 # Plugin metadata (name, version, author)
    ├── README.md                       # Duplicates root README
    ├── agents/                         # 5 review agent definitions
    │   ├── code-reviewer.md            # Bugs, logic, design, comment compliance
    │   ├── security-auditor.md         # 31-item security checklist
    │   ├── simplify.md                 # Code Reuse, Code Quality, Efficiency (3 dimensions)
    │   ├── git-history-reviewer.md     # Blame, churn, previous PR feedback
    │   └── review-verifier.md          # Post-review verification and filtering
    └── commands/                       # CLI command orchestration
        ├── review.md                   # Main pipeline (~1276 lines, 13 steps)
        ├── learn.md                    # Wiki maintenance (~324 lines)
        └── platform-gitlab.md          # GitLab CLI/API/field mappings (reference)
```

## Services / Components

| Component | File | Role |
|---|---|---|
| Orchestrator | `commands/review.md` | 13-step pipeline: parse, fetch, review, verify, post, learn |
| Code Reviewer | `agents/code-reviewer.md` | Bugs, error handling, design, comment rot |
| Security Auditor | `agents/security-auditor.md` | 31-item security checklist (sensitive data, injection, auth, resource exhaustion, etc.) |
| Simplify | `agents/simplify.md` | Code Reuse, Code Quality, Efficiency — 3 dimensions, 16 items (read-only) |
| Git History Reviewer | `agents/git-history-reviewer.md` | Blame analysis, churn, recurring issues |
| Review Verifier | `agents/review-verifier.md` | False positive filter, confidence scoring |
| Learn | `commands/learn.md` | Wiki cleanup, history regeneration, calibration |

## Test Locations

None. There is no test suite. Testing is manual: run `/air:review <pr-number>` on a repo with PRs or use `--dry-run`.

## CI/CD Setup

None. No `.github/workflows/`, no `Makefile`, no `Dockerfile`, no `buildspec.yml`. The plugin is distributed via the Claude Code marketplace (`/plugin marketplace add VorobiovD/air` then `/plugin install air@air`). Updates are automatic.

## Deploy Mechanism

Push to `main` branch on GitHub. Users install via `/plugin marketplace add VorobiovD/air` then `/plugin install air@air` and receive updates automatically through the Claude Code plugin system.

## Manifest Files

None of these exist: `go.mod`, `package.json`, `requirements.txt`, `composer.json`, `Makefile`, `Dockerfile`, `*.tf`, `template.yaml`, `samconfig.toml`, `buildspec.yml`, `.github/workflows/`.

Present: `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/feature_request.md`.

---

## Review Focus Rules

File-pattern-specific checks for review agents:

### `agents/*.md` (Agent Definitions)

- **Prompt injection resistance:** Check that all user-controlled inputs (PR title, body, commit messages, developer comments, blame output) are wrapped in XML tags with untrusted-input warnings. No raw user content should flow into agent instructions without sanitization.
- **Instruction clarity:** Each agent should have clear, unambiguous instructions. Vague directives like "check for issues" without specifics are a finding.
- **Severity definitions:** Confirm agents use the standard 4-level severity (blocker/medium/low/nit) consistently. No ad-hoc severity scales.
- **Tool scope:** Verify the `tools:` frontmatter only grants tools the agent actually needs. `Bash` should only be permitted for `git blame` and `git log` (documented in comments). Read-only agents (simplify) should not have `Bash`.
- **Wiki file reads:** Each agent should read PROJECT-PROFILE.md, GLOSSARY.md, ACCEPTED-PATTERNS.md, and SEVERITY-CALIBRATION.md from /tmp/ when available. Missing reads mean the agent ignores learned patterns.
- **Confidence thresholds:** The verifier must use 60 as the default cutoff. Check that SEVERITY-CALIBRATION.md overrides are respected when present.

### `commands/*.md` (Orchestration)

- **Shell command correctness:** All embedded bash must handle failures gracefully (e.g., `2>/dev/null`, `|| true`, explicit error checks). Commands should not silently corrupt state on failure.
- **API call efficiency:** The pipeline batches GitHub API calls (3 calls in Step 4 instead of per-field). Check that no new steps introduce redundant API calls.
- **Temp file cleanup:** Every `/tmp/` file created must be cleaned up in the Cleanup section. Leaked temp files are a finding.
- **Race conditions in parallel agents:** All 5 reviewers (4 agents + Codex) must launch in a single parallel batch. Sequential launches are a performance bug.
- **Wiki push safety:** Wiki pushes should use `git diff --quiet --cached ||` before committing to avoid empty commits. Push failures should warn but not fail the pipeline.
- **Counter/meta file handling:** `~/.claude/review-learn-meta.json` must be updated atomically. Check for edge cases (file missing, malformed JSON, concurrent access).
- **Cross-repo guards:** When `CROSS_REPO=true`, verify that wiki, blame, churn, and learn operations are all skipped.

### `*.json` (Metadata)

- **Schema validity:** `plugin.json` must have `name`, `description`, `version`, `author` fields. `marketplace.json` must conform to the marketplace schema.
- **Version consistency:** The version in `plugin.json` should be the single source of truth. Check that README or CLAUDE.md references match.

### `README.md` / `CLAUDE.md` (Documentation)

- **Accuracy vs implementation:** Check that documented behavior matches the actual command files. Stale documentation (e.g., wrong step numbers, outdated flag descriptions) is a finding.
- **No secrets or internal URLs:** Documentation should not contain API keys, internal endpoints, or infrastructure identifiers.

---

## Applicable Security Checks

From the 31-item security checklist in `agents/security-auditor.md`:

### Applicable Checks

**Checks: 8, 9, 13, 17, 20, 21, 23**

| # | Check | Why it applies |
|---|---|---|
| 8 | Command injection | Embedded bash commands in markdown prompts construct shell commands from PR data (numbers, SHAs, repo names). Malformed input could inject commands. |
| 9 | Template injection | PR title, body, commit messages, and developer comments are interpolated into agent prompts. Without proper tagging/escaping, adversarial content could alter agent behavior. |
| 13 | Secrets management | Plugin handles GitHub tokens (via `gh auth`), wiki clone URLs, and temp files with PR diffs. No credentials should appear in committed files. |
| 17 | No infrastructure secrets in code | Markdown files should not contain real endpoints, ARNs, account IDs, or API keys. |
| 20 | Temp file hygiene | PR diffs, review comments, and wiki content are written to `/tmp/`. All must be cleaned up after use. |
| 21 | Tool/permission minimality | Agent frontmatter grants tools (`Read`, `Grep`, `Glob`, `Bash`). Each agent should only have tools it actually uses. Bash is restricted to `git blame` and `git log`. |
| 23 | Hardcoded paths/versions | The Codex integration uses `find` to locate `codex-companion.mjs`. Hardcoded `/tmp/` paths and `sort -V | tail -1` version selection could break silently. |

### Skipped Checks

| # | Check | Reason |
|---|---|---|
| 1-6 | Sensitive data / compliance (all 6) | No regulated or personal data handling. This is a review tool plugin, not a data-processing application. The security-auditor agent checks for sensitive data in *reviewed* code, but air itself does not process PII/PHI. |
| 7 | SQL injection | No database. No SQL queries anywhere. |
| 10 | Path traversal | No user-controlled file path interpolation beyond `/tmp/` temp files with predictable names. |
| 11 | API key validation | No endpoints. Not a web service. |
| 12 | IAM scope | No AWS resources. No IAM policies. |
| 14 | Handler boundaries | No HTTP handlers or request processing. |
| 15 | Pattern validation | Input is PR numbers and URLs parsed by `gh` CLI, not validated in-plugin. |
| 16 | YAML loading | No YAML parsing. Frontmatter is handled by Claude Code runtime, not by this plugin. |
| 18 | Error detail leakage | No API responses. Console output only (except GitHub comments, which contain review findings, not internal errors). |
| 19 | CORS | No web server. |
| 22 | External API data exposure | API calls go through `gh` CLI to GitHub only. Codex integration is optional and external. The plugin does not send data to arbitrary third parties. |
| 24-28 | Silent failures (all 5) | No compiled code with try/catch or error returns. Bash commands use `2>/dev/null` and `|| true` by design for graceful degradation. |
| 29-31 | Resource exhaustion (all 3) | No long-running processes, event listeners, connection pools, or unbounded data structures. This is a prompt-driven CLI plugin, not a server. |
