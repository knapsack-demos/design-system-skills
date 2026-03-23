---
name: ds-spec-file-generate
description: Generate or update spec/rules files (CLAUDE.md, .cursor/rules/, llms.txt) that encode design system context for AI coding tools.
user-invocable: true
---

# DS Spec File Generate

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.

## Purpose

Generate or update spec/rules files that make AI coding tools DS-aware. These files encode organizational context — not just "here are the components" but "here's how we build, what we've decided, and why." This is the most direct way to improve AI output quality for teams using the design system.

## Input

`$ARGUMENTS` = target format (e.g., "CLAUDE.md", ".cursor/rules", "llms.txt") or "all". If empty, ask which format to generate.

## Methodology

1. **Gather DS data from available sources:**
   - DS platform MCP: components, tokens, patterns, governance rules
   - Figma MCP: design conventions, variables
   - GitHub MCP: coding standards (infer from existing code patterns)
   - Decision Memory: key decisions and their rationale
   - If limited sources, generate what's possible and note gaps

2. **Structure the spec file to cover:**

   **Component usage**
   - Available components and when to use each
   - Import patterns and correct package paths
   - Common props and usage patterns
   - What NOT to build (existing DS solutions for common needs)

   **Token conventions**
   - How to reference tokens (CSS custom properties, JS imports, etc.)
   - Semantic token hierarchy and naming logic
   - Token categories available (color, spacing, typography, etc.)
   - "Never use raw values — always use tokens"

   **Coding standards**
   - Naming conventions (components, files, CSS classes)
   - Framework-specific patterns (hooks, composables, etc.)
   - Accessibility requirements (ARIA patterns, keyboard handling)
   - Testing expectations

   **Governance rules** (from Decision Memory where available)
   - Key decisions and their rationale
   - Non-negotiables (accessibility, brand)
   - Contribution guidelines (how to propose new patterns)

3. **Format for the target platform:**
   - **CLAUDE.md**: markdown, read by Claude Code at project root
   - **.cursor/rules/**: markdown files in rules directory, one per topic
   - **llms.txt**: structured text format for general LLM consumption
   - Keep files concise — AI tools have context limits. Link to full docs rather than duplicating.

4. **Keep it maintainable.** Note which sections are likely to change and suggest a refresh cadence.

## Output

Present the generated file(s) with a summary of what's covered. Note any gaps where DS data wasn't available. Suggest a location to place the file in the repo.
- Overview: 2-3 sentences max
- Each section: max 200 words
- Code examples: 1 primary example per pattern, keep under 20 lines
