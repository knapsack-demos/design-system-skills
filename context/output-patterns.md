# Output Patterns

Standard output conventions for all skills in the design system skills suite.

## Standard Header

Every persisted skill output starts with:

```markdown
# {Skill Name}: {Topic}
**Generated**: {YYYY-MM-DD}
**Integrations used**: {list of MCPs actually used, or "none — manual input"}
**Integrations unavailable**: {list of MCPs that would have enriched output}
---
```

For conversation-only output (not persisted), skip the header.

## Output Routing

Output destination is **always user-configured**. On first use, ask:

| Option | When to suggest |
|--------|----------------|
| **Conversation only** | Default. Show output in the chat. |
| **Notion page** | When Notion MCP is available and user wants team visibility |
| **Linear comment/issue** | When output relates to a specific issue or project |
| **Slack message** | When output should be shared with a channel |
| **Local file** | When user requests it explicitly |

Never write to an external system without asking first. "Show me first, then I'll tell you where to put it" should always be an option.

## Audience-Aware Output

Several skills produce output for different audiences. When the skill supports audience targeting:

### For leadership / stakeholders
- Lead with outcomes and impact, not technical details
- Use business language: "reduced time-to-ship", "fewer UX defects", "faster onboarding"
- Include a 2-3 sentence executive summary at the top
- Put methodology and details in a collapsible section or appendix
- Numbers should be contextualized ("47 components affected" means nothing; "47 components across 12 product teams, estimated 3 days of migration work" means something)

### For DS team members
- Lead with findings and recommendations
- Include technical detail inline
- Reference specific components, tokens, files, and PRs
- Link to Decision Memory entries where relevant

### For product team engineers/designers
- Lead with "what you need to do" and "why"
- Include code examples or Figma references
- Keep governance rationale brief but present
- Link to full documentation for deeper context

## Structured Formats

### Health / Audit outputs
```markdown
## Summary
{2-3 sentences: what was checked, what was found, what to do}

## Findings
### {Category}
| Item | Status | Severity | Recommendation |
|------|--------|----------|----------------|
| ...  |        |          |                |

## Recommendations (prioritized)
1. {Highest impact action} — {why}
2. ...

## Data Sources
- {What was checked and what wasn't}
```

### Review / Triage outputs
```markdown
## Assessment: {item being reviewed}
**Classification**: {type/category}
**Recommendation**: {approve/revise/discuss}

## Review Details
| Criterion | Status | Notes |
|-----------|--------|-------|
| ...       |        |       |

## Suggested Improvements
1. {Suggestion with rationale}
2. ...

## Related Decisions
- {Links to relevant Decision Memory entries, if available}
```

### Report outputs
```markdown
## Executive Summary
{3-5 sentences for leadership}

## Key Metrics
| Metric | Current | Trend | Context |
|--------|---------|-------|---------|
| ...    |         |       |         |

## Detailed Findings
### {Theme}
{Findings with evidence}

## Recommendations
1. {Action} — {why, by when}
2. ...
```

### Guide / Documentation outputs
```markdown
## Overview
{What this covers and who it's for}

## {Section}
{Content with code examples where relevant}

### Do
- {Recommended pattern with brief explanation}

### Don't
- {Anti-pattern with brief explanation of why}

## Related
- {Links to related components, patterns, decisions}
```

## Confidence Indicators

When findings depend on data quality, always indicate confidence:

- **High** — verified across multiple sources or directly from code/design files
- **Medium** — single source or reasonable inference from available data
- **Low** — based on partial data, user-provided context, or educated guess

Mark confidence at the finding level, not the report level. A single report can have high-confidence findings alongside low-confidence ones.

## Action Items

When a skill surfaces urgent or time-bound recommendations, format them consistently:

```markdown
## Action Items
- [ ] {action} — {urgency: now / this week / this month} — {who should own this}
- [ ] {action} — {urgency} — {owner}
```

If Linear MCP is available and the user has opted in, offer to create issues for action items. Never create them automatically.
