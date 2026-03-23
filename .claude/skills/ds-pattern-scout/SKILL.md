---
name: ds-pattern-scout
description: Detect when multiple product teams are solving the same UI problem independently. Surface candidates for systematization with frequency evidence.
user-invocable: true
---

# DS Pattern Scout

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for the organic-growth-over-purity principle.

## Purpose

Detect when multiple product teams are building similar UI patterns outside the design system. Surface candidates for systematization — these are desire paths worth paving. The best design systems grow from what teams are already doing, not from theoretical blueprints.

## Input

`$ARGUMENTS` = optional pattern type to scout for (e.g., "data tables", "form patterns", "navigation") or broad scan. Default: broad scan for repeated patterns.

## Methodology

1. **Search product team codebases.** Launch code-scanner agent (read ../agents/code-scanner.md) to find:
   - Custom components that look like DS equivalents (hand-rolled buttons, modals, tables)
   - Repeated CSS patterns across repos (similar spacing, color, typography outside the token system)
   - Similar component names or file structures across teams
   - If GitHub MCP not available, note that cross-repo scanning is unavailable; analyze local codebase patterns only

2. **Identify candidates** by frequency and variation:
   - **Strong candidate**: 3+ teams building the same pattern, with minor variations
   - **Moderate candidate**: 2 teams, or 3+ with significant variations
   - **Weak candidate**: 1 team, but the pattern fills a clear gap

3. **For each candidate:**
   - How many teams are building it independently?
   - How do their implementations vary?
   - What's the common core that could be systematized?
   - What's team-specific and should remain as extension points?

4. **Check Decision Memory** — has this pattern been proposed and rejected before? If so, surface the prior decision and its rationale.

5. **Estimate systematization value** — how much duplication would be eliminated, how many teams would benefit.

## Output

```markdown
## Pattern Scout Report

### Strong Candidates
#### {Pattern Name}
- **Found in**: {N} teams ({list})
- **Variations**: {how implementations differ}
- **Common core**: {what could be standardized}
- **Extension points**: {what should remain flexible}
- **Prior decisions**: {from Decision Memory}
- **Estimated value**: {duplication eliminated, teams benefited}

### Moderate Candidates
...

### Suggested Next Steps
- For strong candidates: `/ds-decision-record` to decide whether to systematize
- For moderate candidates: monitor and revisit next quarter

- Keep total output under 150 lines of markdown
- Prioritize actionable items; limit to top 5 per section
```
