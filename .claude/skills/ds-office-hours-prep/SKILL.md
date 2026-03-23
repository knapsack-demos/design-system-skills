---
name: ds-office-hours-prep
description: Synthesize recent questions, issues, and PR themes into a briefing document for DS office hours or design council meetings.
user-invocable: true
---

# DS Office Hours Prep

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

Before office hours or design council meetings: synthesize recent Slack questions, open Linear issues, PR review themes, and survey feedback into a briefing document. Identify recurring topics that might warrant new documentation or components.

## Input

`$ARGUMENTS` = optional focus (e.g., "this week", specific topic) or meeting type. Default: last 2 weeks across all sources.

## Methodology

1. **Gather recent signals.** Launch signal-gatherer agent (read ../agents/signal-gatherer.md) to collect from available sources:
   - Slack: recent DS questions and discussions
   - Linear: open issues, recently closed, feature requests
   - GitHub: recent PRs, review comments, open issues
   - If none available, note that signal sources are unavailable; produce prep from available data only

2. **Identify discussion-worthy topics:**
   - **Recurring questions** — asked 2+ times, likely needs documentation or a component
   - **Contentious issues** — disagreements or unclear guidance needing DS team decision
   - **Trending requests** — new component/pattern requests gaining traction
   - **Unresolved from last time** — topics carried forward

3. **Prepare briefing with suggested talking points** for each topic.

4. **Suggest agenda** prioritized by impact and urgency.

## Output

```markdown
# Office Hours Briefing — {date}
**Period covered**: {date range}
**Sources checked**: {list}

## Suggested Agenda
1. {Topic} — {why it's worth discussing, 1 sentence}
2. {Topic} — {why}
3. {Topic} — {why}

## Topic Details

### {Topic 1}
**Signal**: {what prompted this — questions, requests, issues}
**Frequency**: {how often it came up}
**Suggested discussion**: {what to decide or clarify}
**Relevant decisions**: {from Decision Memory, if any}

### {Topic 2}
...

## Quick Updates
- {Items that just need a mention, not discussion}

## Carried Forward
- {Unresolved topics from prior sessions, if tracked}

- Keep total output under 150 lines of markdown
- Prioritize actionable items; limit to top 5 per section
```
