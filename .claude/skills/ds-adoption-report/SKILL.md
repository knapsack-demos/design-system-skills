---
name: ds-adoption-report
description: Generate a periodic adoption report translating system usage into delivery outcomes — time-to-ship, rework reduction, onboarding speed. Formatted for leadership.
user-invocable: true
---

# DS Adoption Report

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for leadership-audience output conventions.

## Purpose

Generate a periodic adoption report that translates system usage into delivery outcomes. Adoption numbers are context, not the headline — lead with what the system enabled, not how many components were used. Uses industry benchmarks to project ROI.

## Input

`$ARGUMENTS` = optional time period (e.g., "Q1 2026", "last 30 days") or focus area. Default: last 30 days.

## Methodology

1. **Gather adoption data from available sources:**
   - GitHub MCP: component imports across repos, PR activity, new consumers
   - DS platform MCP: component/token usage data if exposed
   - Figma MCP: library analytics (component, style, variable adoption)
   - Linear MCP: DS issue velocity, support ticket trends
   - If none available, note metrics are unavailable and produce qualitative assessment from available data

2. **Translate to delivery outcomes** using industry benchmarks where team-specific data isn't available:
   - **Time saved**: estimate based on component reuse (benchmark: 38% design efficiency, 31% dev efficiency)
   - **Rework avoided**: estimate from consistency gains and reduced custom implementations
   - **Onboarding speed**: time for new team members to ship their first feature using the DS
   - **Quality signals**: reduction in UI-related bugs, accessibility issues caught early

3. **Contextualize the numbers.** "47 components adopted" means nothing alone. Frame as: "47 components in active use across 12 product teams, covering an estimated 73% of common UI patterns and saving approximately X hours of duplicated implementation effort per sprint."

4. **Identify trends** — improving, stable, or declining? New teams onboarding? Teams drifting away?

5. **Include 1-3 recommendations** for improving outcomes next period.

## Output

Follow the report template from output-patterns.md with leadership-audience conventions. Include executive summary, key metrics with trend, and prioritized recommendations.
- Executive summary: 3-5 sentences max
- Limit to top 5 metrics and top 3 recommendations
- Each recommendation: 1-2 sentences with rationale
