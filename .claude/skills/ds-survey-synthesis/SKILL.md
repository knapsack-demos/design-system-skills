---
name: ds-survey-synthesis
description: Synthesize feedback from surveys, office hours, Slack, and support tickets. Identify themes, sentiment, and prioritized improvement recommendations.
user-invocable: true
---

# DS Survey Synthesis

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

Synthesize feedback from multiple sources — satisfaction surveys, office hours notes, Slack threads, support tickets — into actionable themes. Identify sentiment trends and top pain points, then output prioritized improvement recommendations with evidence.

## Input

`$ARGUMENTS` = optional source focus (e.g., "latest survey results", "Slack feedback from last month") or a pasted survey dataset. Default: gather from all available sources.

## Methodology

1. **Gather signals.** Launch signal-gatherer agent (read ../agents/signal-gatherer.md) to collect from available sources:
   - Slack MCP: DS channels, support threads, questions
   - Linear MCP: DS issues, comments, feature requests
   - Notion MCP: meeting notes, survey results, feedback pages
   - User-provided: pasted survey data, notes, or summaries

2. **Classify signals** by type (question, bug, feature request, complaint, praise, confusion) and topic (which component/pattern/process).

3. **Identify themes** — group by topic and frequency:
   - Recurring questions = documentation gap
   - Clustered complaints = systemic issue
   - Feature requests = unmet need (potential pattern-scout input)
   - Praise = what's working well (reinforce, don't change)

4. **Assess sentiment** — overall and by topic. Is it improving or declining?

5. **Prioritize recommendations** by impact (how many people affected × severity).

## Output

Follow the report template from output-patterns.md. Include themes ranked by frequency, sentiment overview, and 3-5 prioritized recommendations with evidence from the signals.
- Keep total output under 150 lines of markdown
- Prioritize actionable items; limit to top 5 per section
