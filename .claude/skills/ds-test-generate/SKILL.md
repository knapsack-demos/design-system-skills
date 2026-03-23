---
name: ds-test-generate
description: Generate unit and interaction tests for a DS component based on its props, variants, and documented behavior.
user-invocable: true
---

# DS Test Generate

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Generate unit and interaction tests for a design system component based on its props, variants, and documented behavior. Covers rendering, accessibility, keyboard interaction, and state changes. Output uses the team's testing framework.

## Input

`$ARGUMENTS` = component name or path to the component file. If empty, ask which component to generate tests for.

## Methodology

1. **Get component details:**
   - GitHub MCP: read the component source code, existing tests, prop types
   - DS platform MCP: pattern specification, documented behavior
   - Storybook MCP: component manifest, existing stories
   - If none available, prompt user for component code, as no automated source is available

2. **Identify the testing framework.** Check for:
   - Existing test files in the repo (Jest, Vitest, Testing Library, Playwright, Cypress)
   - Package.json test dependencies
   - If unclear, ask the user

3. **Generate tests for each category:**

   **Rendering tests**
   - Default render (no props)
   - Each variant renders correctly
   - Required props produce expected output
   - Edge cases (empty, overflow, undefined)

   **Accessibility tests**
   - Correct ARIA roles and attributes
   - Label associations
   - Contrast (if applicable via testing tools)
   - Focus indicator visible

   **Keyboard interaction tests**
   - Tab navigation reaches the component
   - Expected keyboard shortcuts work (Enter, Space, Escape, Arrow keys as applicable)
   - Focus management after interactions

   **State change tests**
   - User interactions produce correct state changes
   - Controlled vs. uncontrolled behavior
   - Disabled state behavior
   - Loading/error states if applicable

4. **Follow existing test patterns.** If existing tests are available, match their style, utilities, and conventions.

## Output

Present the test file with a summary of what's covered:

```markdown
## Test Coverage: {Component}
- Rendering: {N} tests
- Accessibility: {N} tests
- Keyboard: {N} tests
- State: {N} tests

## Notes
- {Anything that couldn't be tested automatically and needs manual verification}
- {Assumptions made about component behavior}
```

Then the full test file.
- Generate only the requested artifact; no supplementary explanation unless asked
- Keep generated code/config under 100 lines per file
