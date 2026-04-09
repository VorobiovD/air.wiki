# Review Patterns — air

## Common Findings

- **Missing argument-hint updates**: When adding new flags to commands, the YAML frontmatter argument-hint must be updated alongside the flag definition. Also update README.md usage section.
- **Ambiguous flow routing in markdown orchestration**: When a new mode reuses an existing flow, instructions must explicitly state which steps to skip to avoid overwriting state from earlier steps.
- **Unguarded flag combinations**: New flags that route through existing flows should guard against incompatible flag combinations.
- **Documentation accuracy**: Line counts, step numbers, and flag lists in CLAUDE.md and README.md must be updated when the implementation changes.
- **Platform-neutral wording**: After GitLab support, avoid "GitHub" in instructions that apply to both platforms. Use "PR/MR", "posts online" not "posts to GitHub".
- **Guard placement matters**: Instructions that apply across multiple conditional paths must be placed BEFORE the first conditional, not inside one path with "applies to all" prose.
- **Orchestrator must not fix code during review**: The review pipeline (Steps 7-12) must report findings, not repair them. Fixing code and posting "0 findings" defeats the review cycle.
- **Two-phase API loops must avoid redundant fetches**: When Phase 1 identifies a subset and Phase 2 fetches details for that subset, Phase 2 should not re-call the same endpoint Phase 1 already called. Cache Phase 1 results or combine phases.
- **Aspirational comments must match implementation**: If a comment says "can reconcile" or "helps validate," the corresponding logic must actually exist. Aspirational capability descriptions mislead maintainers.

## Author Patterns

### VorobiovD
- **Flow routing gaps** (4x: #1, #8, #11, #12 | last 0 PRs: 0 clean): Adds new features that route through existing flows but misses updating all guards — Agent 3 summary not updated when checklist expanded, fallback count not updated in same file
- **Stale documentation references** (3x: #1, #11, #12 | last 0 PRs: 0 clean): Counts, descriptions, and scope summaries in docs become stale within the same commit that changes the implementation — "28-item" not updated to 31, README simplify description not updated after restructure
- **Aspirational comments** (1x: #11 | last 1 PRs: 1 clean): Describes capability without implementing the logic
- **Self-review author mismatch** (1x: #11 | last 1 PRs: 1 clean): Uses git config user.name where author.login is needed
