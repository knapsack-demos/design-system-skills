---
name: ds-token-audit
description: Audit token architecture for naming consistency, semantic coverage, W3C/DTCG compliance, cross-source parity, and AI-readiness.
user-invocable: true
---

# DS Token Audit

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

Audit the design system's token architecture across multiple dimensions. Semantic tokens carry intent — they're a communication protocol for both humans and machines. This audit checks whether the token system is well-structured, consistent, and ready to serve as infrastructure.

## Input

`$ARGUMENTS` = optional focus (e.g., "color tokens", "W3C compliance", "AI readiness") or scope (e.g., a specific brand/theme). Default: full audit.

## Methodology

1. **Get the token data.** Check for:
   - DS platform MCP (tokens with reference resolution, modes, metadata) — preferred
   - Figma MCP (variables) — good for design-side tokens
   - GitHub MCP (token source files — JSON, YAML, Style Dictionary config)
   - If none available, note that token data could not be auto-retrieved; produce audit from available data or prompt user for token files as required input

2. **Audit across dimensions:**

   **Naming consistency**
   - Consistent prefix/namespace pattern?
   - Consistent casing (kebab-case, camelCase)?
   - Consistent category taxonomy (color, spacing, typography, etc.)?
   - Flag outliers and suggest corrections

   **Semantic vs. primitive ratio**
   - What percentage of tokens are semantic (carry intent: `color-feedback-error`) vs. primitive (carry value: `red-600`)?
   - Are primitives properly abstracted behind semantic tokens?
   - Flag primitives used directly in components without semantic mapping

   **W3C/DTCG compliance**
   - Does the token format align with the W3C Design Tokens Format Module?
   - Correct type definitions? Proper $value/$type structure?
   - Multi-file support and $description usage?

   **Cross-source parity** (if multiple sources available)
   - Do token values in Figma match code?
   - Launch source-comparator agent (read ../agents/source-comparator.md) for detailed comparison

   **Unused tokens**
   - If code access available, check which tokens are defined but never referenced
   - Flag candidates for deprecation

   **AI-readiness**
   - Would an AI coding tool understand the token names without additional context?
   - Are semantic names descriptive enough to convey intent?
   - Is the hierarchy navigable (an agent could find the right token by reasoning about the name)?

3. **Score each dimension** (strong / adequate / needs work) and provide specific findings.

## Output

Follow the audit template from output-patterns.md. Include a summary score card, per-dimension findings with specific examples, and prioritized recommendations.
- Limit findings to top 5 per category, sorted by severity
- Executive summary: 3-5 sentences max
- Each finding: 1-2 sentences with specific evidence reference
