---
name: ds-component-doc
description: Generate or update component documentation from code and design specs — description, usage guidance, props/API, do/don't examples, accessibility notes.
user-invocable: true
---

# DS Component Doc

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for guide/documentation output format.

## Purpose

Generate or update component documentation by synthesizing code implementation (via GitHub MCP) and design specs (via Figma MCP). Produces documentation that adapts to the reader's role when specified.

## Input

`$ARGUMENTS` = component name, and optionally the target audience (designer/developer/PM). If empty, ask which component to document.

## Methodology

1. **Gather component data from available sources:**
   - **DS platform MCP**: existing documentation, pattern specification, usage guidelines
   - **GitHub MCP**: component source code — props/API, variants, default values, internal logic
   - **Figma MCP**: design specs, visual variants, spacing, interaction notes
   - **Storybook MCP**: component manifest, stories, visual examples
   - If none available, note that component details could not be auto-detected; produce documentation from available data or prompt user for source code as required input

2. **Generate documentation sections:**
   - **Overview**: what this component is and when to use it (1-2 sentences)
   - **Usage guidance**: when to use this vs. alternatives, common patterns
   - **Props/API**: complete prop table with types, defaults, descriptions
   - **Variants**: visual and behavioral variants with descriptions
   - **Do/Don't examples**: concrete guidance on correct and incorrect usage
   - **Accessibility**: keyboard behavior, ARIA attributes, screen reader expectations
   - **Related components**: what else to consider, when to use something else instead

3. **Adapt to audience** if specified:
   - **Developer**: lead with API, code examples, technical implementation notes
   - **Designer**: lead with visual guidance, Figma usage, spacing and layout
   - **PM**: lead with capability description, use cases, what it enables

4. **Cross-reference Decision Memory** for any decisions about this component (why it exists, rejected alternatives, known constraints).

## Output

Follow the guide template from output-patterns.md. Include Do/Don't sections with brief explanations of *why* for each.
- Overview: 2-3 sentences max
- Each section: max 200 words
- Code examples: 1 primary example per pattern, keep under 20 lines
