---
name: ds-decision-record
description: Capture a design system decision with rationale, alternatives, and context. Foundation layer that all other DS skills query.
user-invocable: true
---

# DS Decision Record

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for governance principles.

## Purpose

Capture a design system decision as a structured record. This transforms the system from a collection of assets into a contract — an authoritative agreement about what is true, what is intentional, and why.

## Input

`$ARGUMENTS` = description of the decision, or empty for interactive mode.

If empty, ask the user:
1. **What was decided?** (component added/rejected, token naming, pattern choice, governance change, etc.)
2. **Why?** (rationale — the most important part)
3. **What alternatives were considered?**
4. **What constraints shaped this?** (accessibility, brand, technical, regulatory, etc.)
5. **Who was involved?** (optional)

## Configuration

On first use, ask the user where to store decision records. Options:
- **Notion** (if Notion MCP available) — specify a page or database
- **Linear** (if Linear MCP available) — as a document or issue
- **Conversation only** — output here, user handles persistence
- **Other** — user specifies

Remember their choice for subsequent invocations in this session.

## Output Format

```markdown
# Decision: {title}
**Date**: {YYYY-MM-DD}
**Status**: Accepted
**Category**: {component | token | pattern | governance | tooling | process}

## Decision
{What was decided, in one clear sentence.}

## Context
{What prompted this decision? What problem were we solving?}

## Rationale
{Why this choice over alternatives. This is the most valuable part — it's what future skills and team members will query.}

## Alternatives Considered
- **{Alternative A}** — {why not: tradeoffs, constraints}
- **{Alternative B}** — {why not}

## Constraints
- {Accessibility, brand, technical, regulatory, or other constraints that shaped this}

## Consequences
- {What follows from this decision — what it enables, what it prevents, what needs to happen next}
```

## After Recording

- Confirm the record was stored in the configured destination
- Note that this decision is now queryable by other DS skills (e.g., `/ds-support-answer`, `/ds-governance-review`)
- If the decision relates to a component or token, suggest running `/ds-impact-analysis` if it affects existing consumers
- Limit results to top 5 most relevant matches
- Each result: 2-3 sentences with source reference
