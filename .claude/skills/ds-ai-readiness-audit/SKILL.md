---
name: ds-ai-readiness-audit
description: Assess how well the design system functions as a control plane for AI-driven delivery — token naming, docs completeness, spec files, MCP availability, source authority.
user-invocable: true
---

# DS AI Readiness Audit

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for audit output format.

## Purpose

Assess how well the design system is structured to serve AI coding tools and agents. The DS's future role is as a control plane for AI-driven delivery — structured, authoritative context that governs what AI produces. This audit checks whether the system is ready for that role.

## Input

`$ARGUMENTS` = optional focus area (e.g., "tokens", "documentation", "MCP setup"). Default: full audit.

## Methodology

1. **Audit across AI-readiness dimensions:**

   **Semantic token quality**
   - Are tokens named by intent (`color-feedback-error`) or by value (`red-600`)?
   - Could an AI infer the correct token from its name alone?
   - Is the naming hierarchy navigable (an agent could traverse categories)?

   **Documentation completeness**
   - Do components have machine-parseable documentation?
   - Usage guidance (when to use, when not to)?
   - Do/don't examples?
   - Is documentation accessible via MCP or structured files?

   **Spec file coverage**
   - Do CLAUDE.md, .cursor/rules/, or llms.txt files exist?
   - Do they cover: component usage, token conventions, coding standards, governance rules?
   - Are they current (reflect actual DS state)?

   **MCP availability**
   - Is DS data accessible via MCP server?
   - What data is exposed (components, tokens, docs, governance)?
   - Is source authority ranking available (which source wins on conflict)?

   **Source authority model**
   - Is there a defined system of record?
   - When design and code conflict, does the system know which is authoritative?
   - Can AI agents determine the canonical truth?

   **Governance rule structure**
   - Are governance rules machine-readable (not just human-readable docs)?
   - Could an AI agent check compliance without human interpretation?

2. **Score each dimension** (strong / adequate / needs work) with specific evidence.

3. **Prioritize improvements** by impact on AI output quality.

## Output

Follow the audit template from output-patterns.md. Include dimension scorecard, specific findings, and prioritized recommendations. Suggest `/ds-spec-file-generate` for any spec file gaps and `/ds-token-audit` for token architecture issues.
- Limit findings to top 5 per category, sorted by severity
- Executive summary: 3-5 sentences max
- Each finding: 1-2 sentences with specific evidence reference
