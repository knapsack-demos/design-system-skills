---
name: ds-component-scaffold
description: Generate a component skeleton from a Figma design and target framework, following the DS's conventions, tokens, and coding standards. Always requires human review.
user-invocable: true
---

# DS Component Scaffold

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Given a Figma design (via Figma MCP) and target framework, generate a component skeleton following the DS's conventions, token usage, and coding standards. Output includes component code, Storybook story, and basic test file. This is "junior developer" output — always requires human review and refinement.

## Input

`$ARGUMENTS` = component description, Figma URL, or design spec. If insufficient, ask:
1. **What component?** (name, purpose, brief description)
2. **Figma design?** (URL or description of the design spec)
3. **Target framework?** (React, Vue, Angular, Web Components, etc.)
4. **Any specific conventions?** (or "use DS defaults")

## Methodology

1. **Gather design spec:**
   - Figma MCP: get design context, screenshot, component structure, Code Connect mappings
   - DS platform MCP: existing patterns for reference, coding conventions
   - If neither available, work from user's description

2. **Gather DS conventions:**
   - Token system: what tokens are available and how they're referenced
   - Naming conventions: file naming, component naming, prop naming patterns
   - Code patterns: how existing components are structured (imports, exports, prop types)
   - Testing patterns: what test framework, what's tested, file naming
   - If no MCP access, infer conventions from available codebase context, or use sensible defaults; note assumptions in output

3. **Generate the component:**
   - **Component file**: full implementation skeleton using DS tokens, following conventions
   - **Story file**: Storybook story with key variants and states
   - **Test file**: basic tests for rendering, props, variants, and keyboard interaction
   - **Types** (if TypeScript): prop types with descriptions

4. **Flag what needs human attention:**
   - Interaction logic that's been stubbed
   - Accessibility patterns that need verification
   - Edge cases not covered in the design
   - Design decisions the scaffold made that the team should validate

## Output

Present each file with clear headers. Always include a "Review Checklist" section:

```markdown
## Review Checklist
Before shipping, a human should verify:
- [ ] Interaction logic is complete and correct
- [ ] Accessibility: keyboard navigation, screen reader, focus management
- [ ] Token usage matches design intent (not just closest available token)
- [ ] Edge cases: empty state, overflow, loading, error
- [ ] Tests cover the critical paths
- [ ] Naming aligns with DS conventions
```

- Generate only the requested artifact; no supplementary explanation unless asked
- Keep generated code/config under 100 lines per file
