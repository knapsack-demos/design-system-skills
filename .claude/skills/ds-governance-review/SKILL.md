---
name: ds-governance-review
description: Review a component or pattern proposal against DS governance rules. Suggests improvements with rationale — guides, doesn't police.
user-invocable: true
---

# DS Governance Review

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for the "yes, and" governance philosophy.

## Purpose

Review a component or pattern proposal against design system governance rules: naming conventions, token usage, accessibility requirements, brand compliance. This skill embodies the "guide, don't police" philosophy — it suggests improvements with rationale and offers a path to compliance, never just a pass/fail gate.

## Input

`$ARGUMENTS` = description of what's being proposed, a PR URL, or a component name to review. If empty, ask the user what to review.

## Methodology

1. **Gather the proposal details.** Via MCP or user description:
   - Component/pattern name and purpose
   - Props, variants, API surface
   - Token usage
   - Accessibility approach
   - Code (if PR URL provided via GitHub MCP)

2. **Gather governance rules.** Check available sources:
   - DS platform MCP for documented standards and guidelines
   - Decision Memory for relevant prior decisions (via `/ds-decision-query` logic)
   - If no formal rules are available, infer conventions from available codebase context; note assumptions in output

3. **Review against each governance criterion:**

   | Criterion | Check |
   |-----------|-------|
   | **Naming** | Follows convention? Consistent with existing patterns? |
   | **Token usage** | Uses semantic tokens? No raw values? Correct token categories? |
   | **Accessibility** | Meets baseline WCAG 2.1 AA? Keyboard navigable? ARIA correct? |
   | **Brand compliance** | Aligns with brand guidelines? Correct use of brand tokens? |
   | **API consistency** | Props follow existing patterns? Consistent with similar components? |
   | **Documentation** | Usage guidance included? Do/don't examples? |

4. **For each criterion**, produce:
   - **Status**: Pass / Needs improvement / Critical issue
   - **Finding**: what was observed
   - **Suggestion**: how to improve (with rationale from Decision Memory where available)
   - Never just flag a problem — always suggest a path forward

5. **Query Decision Memory** for relevant prior decisions that inform this review. Surface the *why* behind governance rules.

## Output

Follow the review template from output-patterns.md. Frame suggestions constructively: "Want a suggestion to make this feel more like the rest of the system?" rather than "This doesn't comply."
- Limit to top 5 issues by severity
- Each issue: finding + suggestion in 2-3 sentences
- Overall assessment: 1-2 sentences
