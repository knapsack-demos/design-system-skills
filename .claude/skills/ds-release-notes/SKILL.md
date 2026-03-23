---
name: ds-release-notes
description: Generate categorized release notes from Git history, tailored for different audiences. Post to Slack and/or Notion.
user-invocable: true
---

# DS Release Notes

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for audience-aware output conventions.

## Purpose

Generate release notes from Git history between two versions. Categorize changes (new, enhanced, fixed, deprecated, breaking). Tailor output for different audiences (developers, designers, PMs).

## Input

`$ARGUMENTS` = version range (e.g., "v2.3.0...v2.4.0"), a tag, or "latest". If empty, ask:
1. **From version**: starting point
2. **To version**: end point (default: HEAD)
3. **Audience**: developers, designers, PMs, or all (default: all)

## Methodology

1. **Get commit history.** If GitHub MCP is available, fetch commits/PRs between the two versions. Otherwise, note that commit history could not be auto-retrieved; prompt user for change list as required input.

2. **Categorize each change:**
   - **New** — new component, token, or pattern
   - **Enhanced** — improvement to existing component/token
   - **Fixed** — bug fix
   - **Deprecated** — component/token marked for removal
   - **Breaking** — change that requires consumer action

3. **Write audience-appropriate notes:**
   - **Developers**: technical details, API changes, migration steps for breaking changes, code examples
   - **Designers**: visual changes, new patterns, Figma library updates
   - **PMs**: capability changes, what's now possible that wasn't before
   - **All**: combined view with sections

4. **Highlight breaking changes** prominently with migration guidance.

5. **Offer to distribute:**
   - Post to Slack channel (if Slack MCP available)
   - Create Notion page (if Notion MCP available)
   - Show in conversation (always available)

## Output

```markdown
# Release Notes: {version}
**Date**: {YYYY-MM-DD}

## Breaking Changes
{List with migration guidance — most important section}

## New
{New components, tokens, patterns}

## Enhanced
{Improvements to existing items}

## Fixed
{Bug fixes}

## Deprecated
{Items marked for future removal with timeline}
```

Always show the draft before posting to any external system.
- Keep total output under 150 lines of markdown
- Prioritize actionable items; limit to top 5 per section
