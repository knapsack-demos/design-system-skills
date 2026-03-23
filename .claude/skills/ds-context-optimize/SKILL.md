---
name: ds-context-optimize
description: Diagnose why AI tools produce non-compliant output and identify gaps in spec files, documentation, or token names. Track context quality via regeneration cycles.
user-invocable: true
---

# DS Context Optimize

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/output-patterns.md](../context/output-patterns.md) for output conventions.

## Purpose

When AI coding tools produce output that doesn't comply with the design system, the root cause is usually missing context — not bad AI. This skill diagnoses what's missing from the control plane and recommends specific improvements. Tracks regeneration cycles and correction patterns as signals of context quality.

## Input

`$ARGUMENTS` = description of the problem (e.g., "Cursor keeps using raw hex colors", "Claude generates custom modals instead of using our Modal component", "AI output never includes ARIA attributes"). If empty, ask what AI compliance issues they're seeing.

## Methodology

1. **Understand the failure pattern.** From the user's description:
   - What is the AI producing incorrectly?
   - Which AI tool (Claude Code, Cursor, Copilot, etc.)?
   - How frequently does it happen?
   - What does the correct output look like?

2. **Diagnose the root cause.** Check available context sources:

   **Spec files**: Read CLAUDE.md, .cursor/rules/, or llms.txt if they exist (via local file access or user-provided). Check whether the correct behavior is documented.

   **Documentation**: Check if the correct pattern is documented in a way that's discoverable by AI tools (via DS platform MCP).

   **Token naming**: Check whether token names are descriptive enough for AI to infer correct usage without documentation (via DS platform MCP or Figma).

   **Decision records**: Check if relevant decisions are captured (via Decision Memory).

3. **Classify the gap:**
   - **Missing**: the correct behavior isn't documented anywhere AI can read
   - **Ambiguous**: it's documented but not clearly enough for AI to apply consistently
   - **Buried**: it exists in documentation but not in spec files / rules files where AI tools look
   - **Conflicting**: multiple sources give different guidance

4. **Recommend specific fixes:**
   - What to add/clarify in spec files (suggest exact text)
   - What to improve in token naming
   - What to add to documentation
   - What decisions to record

5. **Suggest quality metrics** to track:
   - Regeneration cycles (how many attempts before correct output)
   - Token cost per correct generation (lower = better context)
   - Common correction patterns (what humans most often fix)

## Output

```markdown
## Context Diagnosis: {problem}

### Root Cause
{What's missing or ambiguous in the DS context}

### Gap Type
{Missing | Ambiguous | Buried | Conflicting}

### Recommended Fixes
1. {Specific fix — e.g., "Add to CLAUDE.md: 'Always use `--ds-color-*` tokens for colors. Never use raw hex values.'"}
2. {Fix}
3. {Fix}

### Quality Tracking
{Suggested metrics to monitor improvement}

### Suggested Next Steps
- `/ds-spec-file-generate` to update spec files with fixes
- `/ds-ai-readiness-audit` for a full assessment

- Limit to top 10 discrepancies per severity level
- Summary table first, details only for critical findings
```
