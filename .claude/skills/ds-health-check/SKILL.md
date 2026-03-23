---
name: ds-health-check
description: Generate a health assessment of the design system — source parity, token coverage, contribution velocity, adoption signals, and delivery outcomes.
user-invocable: true
---

# DS Health Check

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

Generate a health assessment synthesizing available data: token coverage, component adoption signals, source parity (are design and code in agreement?), contribution velocity, open issues, and accessibility status. Outputs a leadership-ready narrative focused on delivery outcomes, not just adoption numbers. The best systems are quietly embedded in "how we work here" — this skill surfaces that invisible value.

## Input

`$ARGUMENTS` = optional focus area (e.g., "tokens", "adoption", "accessibility") or time period. Default: full health check, last 30 days.

## Methodology

1. **Detect available sources** per ds-context-guide.md. This skill benefits from many integrations but works with any subset.

2. **Gather data from available sources.** Launch subagents in parallel where possible:
   - **DS platform MCP**: component count, token count, documentation coverage. Read ../agents/signal-gatherer.md for methodology.
   - **GitHub MCP**: recent PRs touching DS packages, open issues, contribution activity
   - **Linear MCP**: open DS issues, cycle velocity, backlog size
   - **Figma MCP**: library adoption stats (if available at org level)
   - **Slack MCP**: recent DS-related questions, sentiment signals

3. **For any source not available**, note it in the output and work with what you have. If no MCPs are available, produce a qualitative assessment from codebase analysis alone; note which dimensions lack data.

4. **Synthesize into health dimensions:**
   - **System completeness**: component coverage, token architecture, documentation gaps
   - **Source parity**: design-code alignment (if both Figma and code access available)
   - **Adoption signals**: usage trends, new teams onboarding, teams drifting away
   - **Contribution health**: who's contributing, velocity, open proposals
   - **Quality**: open bugs, accessibility issues, breaking changes
   - **Team satisfaction**: sentiment from Slack/surveys if available

5. **Translate to delivery outcomes** — not "47 components adopted" but "47 components in active use across 12 product teams, estimated to save X hours of duplicated implementation effort."

## Output

Follow the report template from output-patterns.md. Include:
- Executive summary (3-5 sentences for leadership)
- Health by dimension with trend indicators (improving/stable/declining)
- Top 3 recommendations prioritized by impact
- Data sources used and not used
- Limit findings to top 5 per category, sorted by severity
- Executive summary: 3-5 sentences max
- Each finding: 1-2 sentences with specific evidence reference
