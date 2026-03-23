---
name: ds-source-parity
description: Detect conflicts between design and code sources — Figma vs. implementation, documentation vs. reality. Surface discrepancies for adjudication.
user-invocable: true
---

# DS Source Parity

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for the contract-not-collection philosophy.

## Purpose

Detect conflicts between design system sources. When Figma says one thing and code says another, passive aggregation just publishes the disagreement. This skill surfaces discrepancies and recommends which source should be authoritative — turning silent drift into visible decisions.

## Input

`$ARGUMENTS` = optional scope (e.g., "Button component", "color tokens", "all components"). Default: audit what's accessible.

## Methodology

1. **Check available sources.** This skill needs at least two sources to compare. Check for:
   - Figma MCP (design specs, variables)
   - GitHub MCP (code implementation)
   - DS platform MCP (documented components, tokens)
   - Storybook MCP (component manifests)

   If only one source is available, report what's found and note that comparison requires a second source. If none, note that comparison requires at least two sources; report available single-source data with parity assessment marked as incomplete.

2. **Ask about authority model** (first use only): "When design specs and code disagree, which source should be considered canonical? Options: design (Figma) leads, code leads, documentation leads, or decide case-by-case."

3. **Launch source-comparator agent.** Read ../agents/source-comparator.md for the full methodology. Pass it:
   - The available sources
   - The comparison scope
   - The user's authority model

4. **Review findings and add recommendations.** For each conflict:
   - If authority model is defined, recommend the authoritative source's value
   - If case-by-case, present both values and ask the DS team to adjudicate
   - For critical conflicts (visible to users, affects a11y), flag urgency

5. **Suggest recording resolutions.** For each adjudicated conflict, suggest running `/ds-decision-record` to capture why one source was chosen over the other.

## Output

Follow the audit template from output-patterns.md. Group by severity (critical/moderate/low). Include a summary count and the authority model used.
- Limit to top 10 discrepancies per severity level
- Summary table first, details only for critical findings
