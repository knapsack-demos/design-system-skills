---
name: ds-decision-query
description: Query the design system's decision memory — find rationale behind past decisions, stances on patterns, and governance history.
user-invocable: true
---

# DS Decision Query

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Answer questions about past design system decisions: "Why did we reject a carousel?" / "What's our stance on inline editing?" / "When did we change the token naming convention?" Returns relevant decisions with full rationale from the decision store.

## Input

`$ARGUMENTS` = the question or topic to search for.

If empty, ask: "What decision or topic are you looking for?"

## Methodology

1. **Locate the decision store.** Check if the user has previously configured a storage location. If not, ask where their decision records live (Notion database, Linear project, local files, etc.). If no store exists yet, inform the user and suggest starting with `/ds-decision-record`.

2. **Search for relevant decisions.** Use the available MCP tools to search the configured store:
   - Notion: search pages/database entries matching the query
   - Linear: search documents/issues matching the query
   - If no MCP is available for the store, note that decision store is unavailable; report that query cannot be completed without decision records

3. **Return matches with full context.** For each relevant decision found, show:
   - Decision title and date
   - The rationale (the *why*)
   - Constraints that shaped it
   - Whether it's still current or has been superseded

4. **If no decisions found**, say so clearly and suggest:
   - The topic may not have a recorded decision yet
   - Consider running `/ds-decision-record` to capture one
   - Offer to check other sources (Slack history, GitHub issues) if those MCPs are available

## Output Format

```markdown
## Decision Query: "{question}"

### Relevant Decisions

#### {Decision Title} ({date})
**Status**: {Active | Superseded by {link}}
**Category**: {component | token | pattern | governance}

**Decision**: {one-line summary}

**Rationale**: {why — the key value}

**Constraints**: {what shaped this}

---

{Repeat for additional matches}

### No Recorded Decision
{If nothing found: state that clearly, suggest recording one}
```

## Notes

- This skill is also called internally by other skills (`/ds-support-answer`, `/ds-governance-review`, `/ds-contribution-triage`) to check for relevant prior decisions. When called internally, return raw decision data without the formatted header.
- Prioritize the *why* over the *what* in results — the rationale is what makes decisions useful.
- Limit results to top 5 most relevant matches
- Each result: 2-3 sentences with source reference
