---
name: ds-support-answer
description: Answer a design system usage question by searching documentation, Decision Memory, and pattern library. Every answer strengthens the knowledge base.
user-invocable: true
---

# DS Support Answer

Read [context/ds-context-guide.md](../context/ds-context-guide.md) for environment detection and configuration.
Read [context/governance-philosophy.md](../context/governance-philosophy.md) for the guide-not-police tone.

## Purpose

Answer a DS usage question ("Which component for a data table with inline editing?", "How do I theme the Button for our sub-brand?", "Why can't I override the modal backdrop?"). Searches documentation, Decision Memory, and the pattern library. Every answer strengthens institutional knowledge — unanswered or novel questions are flagged as documentation gaps.

## Input

`$ARGUMENTS` = the question.

If empty, ask: "What's your design system question?"

## Methodology

1. **Search for the answer across available sources:**
   - **DS platform MCP**: component docs, patterns, usage guidelines, tokens
   - **Decision Memory**: prior decisions relevant to this question (via `/ds-decision-query` logic)
   - **Figma MCP**: design specs if the question is about visual patterns
   - **GitHub MCP**: code examples if the question is about implementation

2. **Construct the answer:**
   - Lead with the direct answer
   - Include the *why* (from Decision Memory or documentation) — don't just say what to do, explain why
   - Include a code or Figma example if relevant and available
   - Link to full documentation if available

3. **Assess confidence:**
   - **High**: answer found in documentation or Decision Memory
   - **Medium**: answer inferred from available patterns and conventions
   - **Low**: best guess based on general DS principles — flag for DS team review

4. **Flag knowledge gaps:**
   - If this question isn't covered by existing documentation, note it as a gap
   - If this is a novel question (no prior decisions), suggest recording the answer as a decision via `/ds-decision-record`
   - If this question has been asked before (visible in Slack search), flag it as a recurring question that warrants dedicated documentation

5. **Offer to record.** If this answer resolves a question that should be part of the system's institutional memory, suggest capturing it via `/ds-decision-record`.

## Output

```markdown
## Answer

{Direct answer to the question}

**Why**: {Rationale from Decision Memory or documentation}

{Code or design example if relevant}

**Confidence**: {High/Medium/Low}

### Documentation Gap
{If this isn't documented: "This question isn't covered in current documentation. Consider adding guidance for [topic] to [component/section]."}

### Recurring Question
{If asked before: "This has come up [N times / recently in #channel]. Consider dedicated documentation."}

- Limit to top 5 issues by severity
- Each issue: finding + suggestion in 2-3 sentences
- Overall assessment: 1-2 sentences
```
