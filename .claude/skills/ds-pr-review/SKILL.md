---
name: ds-pr-review
description: Review a PR for design system compliance — component usage, token adherence, accessibility, naming. Leaves suggestions with rationale, not just flags.
user-invocable: true
---

# DS PR Review

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for the guide-not-police approach.

## Purpose

Review a PR for DS compliance: correct component usage, token adherence (no raw hex values), accessibility patterns, naming conventions. A guide, not a gatekeeper — "Want a suggestion to make this feel more like us?" Designed to replace or augment the DS team member currently sitting in 20+ PR reviews per week.

## Input

`$ARGUMENTS` = PR URL, PR number, or description of the code to review. If empty, ask for a PR to review.

## Methodology

1. **Get the PR content.** Via GitHub MCP (preferred) or user-provided diff.

2. **Check against DS standards:**

   **Component usage**
   - Are DS components used where they should be? (vs. hand-rolled equivalents)
   - Correct import paths?
   - Props used correctly?

   **Token adherence**
   - No raw color values (hex, rgb, hsl) — should use DS tokens
   - No magic numbers for spacing — should use spacing tokens
   - No hard-coded typography — should use type tokens
   - Correct semantic token usage (not just any token, the right one)

   **Accessibility**
   - ARIA attributes present and correct?
   - Keyboard interaction handled?
   - Focus management appropriate?
   - Color contrast (if determinable from code)?

   **Naming conventions**
   - Component/file naming follows DS conventions?
   - CSS class naming follows DS patterns?

3. **For each finding, provide:**
   - What was found
   - Why it matters (with Decision Memory rationale if available)
   - How to fix it (specific code suggestion)
   - Severity: must-fix (a11y, brand) vs. should-fix (conventions) vs. nice-to-have

4. **If GitHub MCP is available**, offer to leave review comments directly on the PR. Always show the user the comments first.

## Output

```markdown
## PR Review: {PR title/number}

### Summary
- {N} findings: {N} must-fix, {N} should-fix, {N} nice-to-have

### Must Fix
{Findings with specific suggestions and rationale}

### Should Fix
{Findings with suggestions}

### Nice to Have
{Minor suggestions}

### What's Good
{Call out things done well — reinforce good patterns}
```

Always include "What's Good" — the review should encourage, not just correct.
- Limit to top 5 issues by severity
- Each issue: finding + suggestion in 2-3 sentences
- Overall assessment: 1-2 sentences
