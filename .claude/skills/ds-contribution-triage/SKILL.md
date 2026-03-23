---
name: ds-contribution-triage
description: Classify an incoming design system contribution by type and scope, check for duplicates, assess contributor context, and route to the right workflow.
user-invocable: true
---

# DS Contribution Triage

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for governance principles, especially graduated trust.

## Purpose

When a contribution arrives (PR, proposal, Slack request), classify it, check whether it duplicates something that already exists, and route it to the appropriate workflow. Different contribution types need fundamentally different processes — a typo fix should not go through the same workflow as a new component proposal.

## Input

`$ARGUMENTS` = description of the contribution, a GitHub PR URL, a Linear issue URL, or a Slack message. If empty, ask the user to describe the contribution.

## Methodology

1. **Understand the contribution.** If a URL was provided, fetch details via the appropriate MCP. Otherwise, work from the description.

2. **Classify by type** (Curtis taxonomy):
   - **Fix** — bug fix, typo, small correction. Fast-track, low ceremony.
   - **Small enhancement** — new variant, prop addition, minor improvement. Light review.
   - **Large enhancement** — significant component change, new variant set. Full review, steward assigned.
   - **New feature** — entirely new component or pattern. Full proposal process.

3. **Check for duplicates.** Search for existing components/patterns that might already solve this:
   - Query DS platform MCP for similar components (if available)
   - Query Decision Memory for prior rejections of similar proposals
   - If GitHub MCP available, search for open PRs/issues addressing the same thing

4. **Assess contributor context** (if data available):
   - Is this team a high-adoption consumer of the DS?
   - Have they contributed successfully before?
   - What's their familiarity level? (first-time vs. repeat contributor)
   - Graduated trust: high-trust contributors get lighter review

5. **Route to workflow:**
   - **Fix**: suggest fast-track merge process
   - **Small enhancement**: suggest light review checklist
   - **Large enhancement**: suggest full review with steward assignment, point to `/ds-governance-review`
   - **New feature**: suggest proposal process, point to `/ds-governance-review` and `/ds-decision-record`
   - **Duplicate**: surface the existing solution with links, suggest the contributor use what exists (framed as "yes, and" — not rejection)

## Output

```markdown
## Contribution Triage

**Contribution**: {title/summary}
**Type**: {Fix | Small Enhancement | Large Enhancement | New Feature}
**Contributor**: {team/person if known}
**Contributor trust level**: {New | Returning | High-trust}

### Duplicate Check
{No duplicates found / Similar existing: {component} — {how it overlaps}}

### Recommended Workflow
{Specific next steps for this contribution type, adapted to contributor trust level}

### Suggested Next Steps
- {e.g., "Run `/ds-governance-review` for full evaluation"}
- {e.g., "Assign steward from core team for large enhancement"}
- {e.g., "Fast-track: this fix can go through with standard PR review"}

- Limit to top 5 issues by severity
- Each issue: finding + suggestion in 2-3 sentences
- Overall assessment: 1-2 sentences
```
