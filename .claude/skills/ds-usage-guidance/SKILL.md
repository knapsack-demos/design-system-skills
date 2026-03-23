---
name: ds-usage-guidance
description: Recommend which DS components and patterns to use for a given product use case, with rationale and code examples.
user-invocable: true
---

# DS Usage Guidance

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Given a product team's use case ("I need a data table with inline editing", "I need a multi-step form wizard"), recommend which DS components and patterns to use. Queries the component library and Decision Memory for relevant context.

## Input

`$ARGUMENTS` = description of the use case or UI need.

If empty, ask: "What are you trying to build? Describe the use case or UI pattern you need."

## Methodology

1. **Understand the use case.** Parse the description for:
   - Core UI pattern needed (table, form, modal, navigation, etc.)
   - Specific requirements (inline editing, multi-step, responsive, etc.)
   - Context (where in the product, what user journey)

2. **Search available component data:**
   - DS platform MCP: search patterns and pages for matching components
   - Figma MCP: search for relevant design patterns
   - Decision Memory: check for prior decisions about this use case or similar ones

3. **Recommend components** with:
   - **Primary recommendation**: the best-fit component(s) with rationale
   - **Configuration guidance**: which props/variants to use for this specific case
   - **Code example**: if code access is available, show a concrete implementation
   - **Alternatives**: other components that could work, and why the primary is preferred
   - **Gaps**: if the DS doesn't cover this use case, say so honestly and suggest next steps (contribution, custom implementation, or requesting it)

4. **Check Decision Memory** for relevant prior decisions — especially if this use case was discussed before or if similar requests were rejected.

## Output

```markdown
## Usage Guidance: {use case}

### Recommended
**{Component name}** — {why this is the best fit}

Configuration:
- {prop}: {value} — {why}
- {prop}: {value} — {why}

{Code example if available}

### Alternatives
- **{Component}** — {when you'd use this instead}

### Relevant Decisions
- {Any prior decisions about this use case from Decision Memory}

### Gaps
- {What the DS doesn't cover for this use case, if anything}

- Overview: 2-3 sentences max
- Each section: max 200 words
- Code examples: 1 primary example per pattern, keep under 20 lines
```
