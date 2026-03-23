---
name: ds-framework-translate
description: Translate a component implementation from one framework to another while preserving tokens, stories, and documentation structure.
user-invocable: true
---

# DS Framework Translate

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Translate a component implementation from one framework to another (React to Vue, Web Components to Angular, etc.) while preserving shared assets (tokens, stories, documentation structure). Moves teams closer to "write once, deploy anywhere" for DS components.

## Input

`$ARGUMENTS` = source component and target framework (e.g., "Button from React to Vue"). If insufficient, ask:
1. **Source component**: name, path, or paste the code
2. **Source framework**: React, Vue, Angular, Web Components, Svelte, etc.
3. **Target framework**: what to translate to
4. **Any target-specific conventions?** (e.g., Composition API vs. Options API for Vue)

## Methodology

1. **Get the source component:**
   - GitHub MCP: read the component file(s) — code, styles, types, stories, tests
   - If not available, prompt user for source code, as no automated source is available

2. **Identify what transfers directly vs. what needs translation:**
   - **Transfers**: design tokens (CSS custom properties), SCSS/CSS, documentation content
   - **Translates**: component logic, lifecycle, state management, event handling, template syntax
   - **Adapts**: framework-specific patterns (hooks → composables, JSX → templates, etc.)

3. **Translate the component:**
   - Map framework concepts (React hooks → Vue composables, Angular decorators, etc.)
   - Preserve the exact same prop API where possible
   - Maintain identical token usage and styling
   - Adapt event handling to target framework patterns
   - Preserve accessibility attributes and keyboard behavior

4. **Translate supporting files:**
   - Storybook story (adapt imports and rendering)
   - Test file (adapt to target testing patterns)
   - Type definitions (adapt to target type system)

5. **Flag what needs human attention:**
   - Framework-specific patterns that don't have direct equivalents
   - Performance considerations that differ across frameworks
   - Any behavior that couldn't be directly translated

## Output

Present each translated file. Include a "Translation Notes" section documenting what changed, what was preserved, and what needs verification.
- Generate only the requested artifact; no supplementary explanation unless asked
- Keep generated code/config under 100 lines per file
