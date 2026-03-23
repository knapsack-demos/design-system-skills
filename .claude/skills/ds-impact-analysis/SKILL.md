---
name: ds-impact-analysis
description: Analyze the impact of changing or deprecating a component or token — who's affected, how badly, and what's the migration path.
user-invocable: true
---

# DS Impact Analysis

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Answer: "If we change/deprecate X, who's affected and how badly?" Analyzes component/token dependencies across consuming teams and generates per-team impact summaries.

## Input

`$ARGUMENTS` = the component, token, or pattern being changed/deprecated, and optionally the nature of the change.

If insufficient detail, ask:
1. **What's changing?** (component name, token, pattern)
2. **How is it changing?** (deprecation, breaking API change, value change, rename)
3. **What's the replacement?** (if any)

## Methodology

1. **Search for consumers.** Launch code-scanner agent (read ../agents/code-scanner.md) to find all usage:
   - Import statements for the component/token
   - Direct references (CSS custom properties, class names)
   - Wrapper components that extend or re-export it
   - If GitHub MCP is available, search across repos. If not, search local codebase. If no consumer data can be found, note that consumer data could not be auto-detected; report impact analysis as limited scope.

2. **Classify impact per consumer:**
   - **Direct usage** — uses the component/token directly; migration required
   - **Wrapper/extension** — wraps or extends it; may need deeper changes
   - **Transitive** — uses something that uses it; may or may not be affected
   - **Test-only** — only in test files; lower urgency

3. **Estimate effort per team** (rough t-shirt sizing):
   - Number of files affected
   - Complexity of the change (simple rename vs. API restructure)
   - Whether a codemod could automate the migration

4. **Generate per-team summaries.**

## Output

```markdown
# Impact Analysis: {component/token}
**Change**: {description of what's changing}
**Replacement**: {what to use instead, or "none — being removed"}

## Summary
- {N} teams affected, {N} total files, estimated {effort}

## By Team
### {Team/Repo Name}
- **Files affected**: {N} ({list key files})
- **Usage type**: {direct / wrapper / transitive}
- **Estimated effort**: {S/M/L}
- **Migration path**: {specific steps for this team}
- **Codemod possible**: {yes/no/partial}

## Recommended Rollout
1. {Suggested sequence — least affected teams first, or most critical first}

## Suggested Next Steps
- `/ds-deprecation-plan` to orchestrate the full deprecation lifecycle
- `/ds-migration-guide` to generate detailed per-team migration instructions
- `/ds-decision-record` to capture why this change is being made

- Executive summary: 3-5 sentences max
- Limit to top 5 metrics and top 3 recommendations
- Each recommendation: 1-2 sentences with rationale
```
