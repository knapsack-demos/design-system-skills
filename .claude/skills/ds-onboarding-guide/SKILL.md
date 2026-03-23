---
name: ds-onboarding-guide
description: Generate a personalized onboarding guide for a new team or engineer adopting the design system, tailored to their stack and context.
user-invocable: true
---

# DS Onboarding Guide

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for guide output format.

## Purpose

Generate a personalized onboarding guide for a new team or engineer adopting the design system. Tailored to their tech stack, the components they'll likely need, common pitfalls for their context, and links to relevant documentation — so the DS team doesn't have to walk each new consumer through manually.

## Input

`$ARGUMENTS` = context about who's onboarding (e.g., "new React engineer on the payments team", "design team starting on mobile app"). If empty, ask:
1. **Who's onboarding?** (individual engineer, designer, or full team)
2. **Their role**: engineer, designer, PM, or mixed team
3. **Tech stack**: React, Vue, Angular, native, etc.
4. **Product area**: which part of the product they work on
5. **Experience level**: new to design systems, or experienced with others?

## Methodology

1. **Gather DS information from available sources:**
   - DS platform MCP: component catalog, getting started docs, token system
   - Figma MCP: library structure, how to enable
   - GitHub MCP: package installation, repo structure
   - If none available, infer DS setup from available codebase and documentation; note assumptions in output

2. **Tailor the guide** based on the onboarding context:
   - **For engineers**: installation, package setup, import patterns, key components they'll use first, token usage, testing expectations
   - **For designers**: Figma library enablement, component usage in Figma, token/variable usage, handoff expectations
   - **For teams**: both of the above plus contribution model, how to request new components, office hours schedule, who to contact

3. **Identify likely first-use components** based on their product area. A payments team will need forms, tables, and modals. A marketing team will need layout, typography, and media components.

4. **Surface common pitfalls** for their context (e.g., "React teams often import from the wrong package path", "designers sometimes override component styles instead of using variants").

5. **Link to Decision Memory** for key architectural decisions they should understand.

## Output

Follow the guide template from output-patterns.md. Keep it actionable — numbered steps they can follow, not reference documentation to study.
- Overview: 2-3 sentences max
- Each section: max 200 words
- Code examples: 1 primary example per pattern, keep under 20 lines
