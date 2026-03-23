---
name: ds-a11y-audit
description: Run accessibility checks on a component or page. Categorize automatable findings vs. needs-human-review. Generate fix suggestions with DS-specific context.
user-invocable: true
---

# DS Accessibility Audit

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) — accessibility is a non-negotiable, but frame findings constructively.
Read [context/output-patterns.md](../context/output-patterns.md) for audit output format.

## Purpose

Run automated accessibility checks on a component or page. Automated tools catch ~57% of real-world issues by volume. Categorize findings by what's automatable vs. what needs human review. Generate fix suggestions with DS-specific context. Produce a per-component accessibility scorecard.

## Input

`$ARGUMENTS` = component name, URL to test, or code to review. If empty, ask what to audit.

## Methodology

1. **Run automated checks** using available tools:
   - **Axe MCP** (preferred): full WCAG scan against a running URL or component
   - **Playwright MCP**: navigate to component and inspect accessibility tree
   - **AccessLint MCP**: color contrast analysis
   - **Code review**: if only code is available (no running component), analyze for common a11y patterns
   - If no a11y MCP available, perform code-level review only and note the limitations

2. **Categorize findings:**

   **Automated (fixable now)**:
   - Color contrast failures
   - Missing alt text (presence)
   - Missing form labels
   - Invalid ARIA attributes
   - Heading hierarchy issues
   - Duplicate IDs
   - Empty interactive elements

   **Needs human review**:
   - Alt text quality and context
   - Focus order logic
   - Reading order
   - Error message clarity
   - Keyboard trap detection
   - Touch target adequacy
   - Dynamic content announcements

3. **Generate fix suggestions** for automated findings:
   - Specific code changes using DS tokens and patterns
   - DS-specific context (e.g., "use the DS `sr-only` utility" rather than generic CSS)
   - Estimated effort per fix

4. **Produce scorecard:**
   - Overall WCAG conformance level
   - Score by category (perceivable, operable, understandable, robust)
   - Automated issues found and fixed vs. remaining
   - Items requiring human review

## Output

Follow the audit template from output-patterns.md. Always include both the automated findings (with fix suggestions) and the human review checklist. Frame accessibility as enabling users, not checking boxes.
- Limit findings to top 5 per category, sorted by severity
- Executive summary: 3-5 sentences max
- Each finding: 1-2 sentences with specific evidence reference
