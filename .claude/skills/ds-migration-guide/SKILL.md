---
name: ds-migration-guide
description: Generate a team-specific migration guide for a DS version upgrade with breaking changes. Scans their codebase and produces step-by-step instructions.
user-invocable: true
---

# DS Migration Guide

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for guide output format.

## Purpose

Given a version upgrade with breaking changes, generate a team-specific migration guide. Scans their codebase (via GitHub) for affected usage, produces step-by-step migration instructions tailored to their code, and estimates effort.

## Input

`$ARGUMENTS` = version upgrade (e.g., "v3 to v4"), team/repo name, or specific breaking changes. If insufficient, ask:
1. **What version are you migrating from and to?**
2. **What's your repo or codebase?** (for targeted scanning)
3. **What are the breaking changes?** (or point to release notes)

## Methodology

1. **Understand the breaking changes.** From release notes, changelog, or user description.

2. **Scan the target codebase.** Launch code-scanner agent (read ../agents/code-scanner.md) to find:
   - All usage of changed/deprecated APIs
   - Import patterns that need updating
   - Wrapper components that may need deeper changes
   - Test files that reference changed components

3. **Generate step-by-step instructions** for each breaking change:
   - Before/after code examples using their actual code patterns
   - Order steps by dependency (migrate shared utilities first, then consumers)
   - Flag anything that can't be automated (requires design decision)

4. **Estimate effort:**
   - Number of files to change
   - Complexity (find-and-replace vs. logic restructuring)
   - Whether a codemod could automate any of it
   - Suggested time estimate (hours/days)

5. **Check for common pitfalls** in this specific migration path.

## Output

Follow the guide template from output-patterns.md. Numbered steps, code examples, effort estimate. Keep it actionable — an engineer should be able to follow this and complete the migration without asking the DS team for help.
- Overview: 2-3 sentences max
- Each section: max 200 words
- Code examples: 1 primary example per pattern, keep under 20 lines
