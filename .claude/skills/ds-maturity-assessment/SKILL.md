---
name: ds-maturity-assessment
description: Assess a team's design system maturity across key dimensions. Starts from organizational reality, identifies what's working, and recommends next steps.
user-invocable: true
---

# DS Maturity Assessment

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for the organic-growth-over-purity principle.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

Assess where a design system stands across key maturity dimensions. This skill honors desire paths — it finds what's already working and recommends systematizing it, rather than imposing theoretical frameworks that don't match organizational reality.

## Input

`$ARGUMENTS` = optional focus area or context (e.g., "we just started", "preparing for AI integration", "multi-brand"). Default: full assessment.

## Methodology

1. **Gather current state.** Use available MCPs to scan. Note data gaps in the assessment and score only dimensions with available evidence:

   **Dimensions to assess:**
   - **Token architecture**: structure, naming, semantic coverage, versioning, W3C alignment
   - **Component library**: coverage, documentation quality, framework support
   - **Governance model**: how decisions are made, contribution workflow, who owns what
   - **Documentation**: completeness, accuracy, audience targeting, freshness
   - **Adoption measurement**: how (or if) usage is tracked, what metrics exist
   - **Contribution model**: how external teams contribute, process maturity, contributor activity
   - **Accessibility**: systematic a11y practices, testing, standards enforcement
   - **AI readiness**: spec files, MCP availability, semantic naming for machine consumption
   - **Source authority**: is there a system of record? How are conflicts between sources resolved?

2. **For each dimension, assess maturity** on a simple scale:
   - **Establishing** — early stage, ad hoc, no formal process
   - **Practicing** — process exists, some consistency, room to grow
   - **Optimizing** — systematic, measured, continuously improving

3. **Identify desire paths** — things the team is already doing well, even if informally. These are the highest-leverage areas to formalize.

4. **Identify the biggest gap** — the dimension where improvement would have the most impact on delivery outcomes (not just the lowest score).

5. **Recommend 3-5 concrete next steps**, prioritized by impact.

## Output

Follow the report template from output-patterns.md. Include:
- Maturity scorecard (dimension × level)
- Strengths to build on (desire paths)
- Top gap with impact rationale
- Prioritized recommendations
- Suggested skills to run next (e.g., `/ds-token-audit` if tokens are the gap, `/ds-ai-readiness-audit` if AI readiness is the focus)
- Executive summary: 3-5 sentences max
- Limit to top 5 metrics and top 3 recommendations
- Each recommendation: 1-2 sentences with rationale
