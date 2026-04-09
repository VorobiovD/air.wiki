# Review Patterns — air

## Common Findings

- **Missing argument-hint updates**: When adding new flags to commands, the YAML frontmatter `argument-hint` must be updated alongside the flag definition. Also update README.md usage section.
- **Ambiguous flow routing in markdown orchestration**: When a new mode (like `--full`) reuses an existing flow (like self-review), instructions must explicitly state which steps to skip to avoid overwriting state from earlier steps.
- **Unguarded flag combinations**: New flags that route through existing flows should guard against incompatible flag combinations (e.g., `--full --fix`).
- **Documentation accuracy**: Line counts, step numbers, and flag lists in CLAUDE.md and README.md must be updated when the implementation changes.

## Author Patterns

### VorobiovD
- Tends to add new flags/modes that reuse existing flows — check flow routing is unambiguous
- Documentation may reference line counts that become stale within the same commit
- PR descriptions sometimes reference fixes from prior commits already on main

## Compliance Reference

Not applicable — this is a review tool plugin, not a data-processing application.
