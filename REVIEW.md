# Review Patterns — air

## Common Findings

- **Missing argument-hint updates**: When adding new flags to commands, the YAML frontmatter argument-hint must be updated alongside the flag definition. Also update README.md usage section.
- **Ambiguous flow routing in markdown orchestration**: When a new mode reuses an existing flow, instructions must explicitly state which steps to skip to avoid overwriting state from earlier steps.
- **Unguarded flag combinations**: New flags that route through existing flows should guard against incompatible flag combinations.
- **Documentation accuracy**: Line counts, step numbers, and flag lists in CLAUDE.md and README.md must be updated when the implementation changes.
- **Platform-neutral wording**: After GitLab support, avoid "GitHub" in instructions that apply to both platforms. Use "PR/MR", "posts online" not "posts to GitHub".
- **Guard placement matters**: Instructions that apply across multiple conditional paths must be placed BEFORE the first conditional, not inside one path with "applies to all" prose.
- **Orchestrator must not fix code during review**: The review pipeline (Steps 7-12) must report findings, not repair them. Fixing code and posting "0 findings" defeats the review cycle.

## Author Patterns

### VorobiovD
- Tends to add new flags/modes that reuse existing flows — check flow routing is unambiguous
- Documentation may reference line counts that become stale within the same commit
- PR descriptions sometimes reference fixes from prior commits already on main
- GitLab inline comments may use flags that don't exist on glab CLI (--jq, --json on repo view) — cross-check with platform-gitlab.md
