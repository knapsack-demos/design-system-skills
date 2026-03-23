---
name: ds-deprecation-plan
description: Orchestrate the full deprecation lifecycle for a component or token — identify consumers, generate migration guides, create tickets, draft announcements.
user-invocable: true
---

# DS Deprecation Plan

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

When a component or token needs to be retired, this skill orchestrates the full lifecycle: identify all consumers, generate per-team migration guides, create tracking tickets, and draft announcements. Replaces the manual process of a changelog entry and hoping teams notice.

## Input

`$ARGUMENTS` = what's being deprecated and why. If insufficient, ask:
1. **What's being deprecated?** (component, token, pattern)
2. **Why?** (replaced by something better, no longer maintained, accessibility issues, etc.)
3. **What's the replacement?** (if any)
4. **Timeline?** (immediate, next release, gradual over N months)

## Methodology

1. **Run impact analysis.** Use the `/ds-impact-analysis` methodology to identify all consumers. Launch code-scanner agent (read ../agents/code-scanner.md) if GitHub MCP is available.

2. **Generate per-team migration guides.** For each affected team:
   - Specific files and lines that need changes
   - Step-by-step migration instructions
   - Code examples showing before/after
   - Estimated effort

3. **Draft artifacts** (create only what the user approves):
   - **Linear tickets** (if Linear MCP available): one per affected team with migration guide attached
   - **Slack announcements** (if Slack MCP available): draft message for DS channel and affected team channels
   - **Notion page** (if Notion MCP available): deprecation tracking page with status per team
   - **Release notes entry**: deprecation notice for the next release

4. **Propose a rollout sequence** — which teams to migrate first (least affected, most critical, or volunteer-first).

5. **Suggest recording the decision** via `/ds-decision-record`.

## Output

```markdown
# Deprecation Plan: {component/token}
**Reason**: {why}
**Replacement**: {what to use instead}
**Timeline**: {when}

## Impact Summary
- {N} teams affected, {N} total files
- Estimated total effort: {S/M/L}

## Per-Team Migration
### {Team Name}
{Migration guide — files, steps, code examples, effort estimate}

## Rollout Sequence
1. {Team} — {rationale for order}
2. ...

## Draft Artifacts
{Show drafts for each artifact type, ask user which to create}

## Tracking
{Propose tracking mechanism — Linear project, Notion board, etc.}
```

Always ask before creating tickets, posting messages, or writing to any external system.
- Keep total output under 150 lines of markdown
- Prioritize actionable items; limit to top 5 per section
