# DS Context Guide

This file is the shared brain of the design system skills suite. Every skill reads this to understand the user's environment, detect available integrations, and adapt accordingly.

## Core Principle

**Every integration is optional.** Skills work with whatever is available — from a fully instrumented enterprise setup with Figma, GitHub, Linear, Slack, Notion, and a DS platform MCP, down to a bare conversation where the user provides context by pasting text. Never assume. Always detect. Always degrade gracefully.

## Detecting Available MCPs

On first invocation, check which MCP tools are available by looking for tool name patterns. Do NOT call tools speculatively — just check if they exist in your available tools list.

### DS Platform MCPs (check in this order)
- `mcp__*__Knapsack*` — patterns, tokens, pages, pattern specifications
- `mcp__*__zeroheight*` — styleguides, pages, tokens (W3C format)
- `mcp__*__supernova*` — tokens (with reference resolution), components, docs
- `mcp__*__storybook*` — component manifests (experimental)

If a DS platform MCP is found, it becomes the primary source for component and token data. If multiple are found, ask the user which is their primary system of record.

### Design Tool MCPs
- `mcp__*__Figma*` — design specs, variables, components, screenshots, Code Connect

### Development MCPs
- `mcp__*__github*` — repos, issues, PRs, code search, actions
- `mcp__*__playwright*` — browser automation, accessibility tree

### Accessibility MCPs
- `mcp__*__axe*` or `mcp__*__deque*` — WCAG auditing
- `mcp__*__accesslint*` — color contrast analysis
- `mcp__*__a11y*` — community accessibility servers

### Collaboration MCPs
- `mcp__*__Linear*` — issues, projects, cycles, teams
- `mcp__*__Slack*` — channels, messages, search
- `mcp__*__Notion*` — pages, databases, comments
- `mcp__*__Google_Calendar*` — events, scheduling

## User Configuration

Skills should respect user-configured preferences. On first use of a skill that needs configuration, ask the user. Store their answers for the session by noting them at the top of any output.

### Configuration questions (ask only what's relevant to the skill being run)

**Decision Memory storage**: "Where should I store design system decisions? Options: Notion page, Linear project, or I'll tell you each time."

**Report output**: "Where should I write reports and assessments? Options: Notion page, Slack channel, or just show me here."

**DS platform**: "Which is your primary design system platform?" (only ask if multiple DS platform MCPs detected)

**Authority model**: "When design specs and code disagree, which source should be considered canonical?" (only ask for parity/comparison skills)

**Review mode**: "Should I post directly or show you for review first?" (only ask for skills that write to external systems)

## Graceful Degradation

When a skill needs data that an MCP would provide but no relevant MCP is available:

1. **State what you'd normally pull from that source** — "I'd typically check your Figma library for component specs, but Figma MCP isn't available."
2. **Ask the user to provide it** — "Can you paste or describe the component's current props and variants?"
3. **Work with what you get** — Produce the best output possible from available information.
4. **Note limitations** — In the output, note which data sources were and weren't available, so the user knows what could improve with additional integrations.

Never fail silently. Never skip a step without telling the user why.

## Launching Subagents

Some skills launch subagents for parallel work. When launching a subagent:

1. Tell it to read the relevant agent methodology file first (e.g., `agents/code-scanner.md`)
2. Pass it the specific task, scope, and any user configuration
3. Tell it which MCP tools are available (it inherits your tool access but should know what to expect)
4. Collect its results and synthesize into the parent skill's output

Available agent methodologies (within this plugin):
- `agents/code-scanner.md` — search codebases for patterns, usage, dependencies
- `agents/signal-gatherer.md` — collect signals from Slack, Linear, Notion, GitHub
- `agents/source-comparator.md` — cross-reference sources and identify discrepancies

## Output Conventions

### Standard header
Every skill output starts with:
```markdown
# {Skill Name}: {Topic}
**Generated**: {YYYY-MM-DD}
**Integrations used**: {list of MCPs actually used}
**Integrations unavailable**: {list of MCPs that would have enriched this output}
```

### Tone
- Lead with findings, not process
- Be direct about what you found, what it means, and what to do about it
- When recommending changes, include the *why* — pull from Decision Memory when available
- Never just flag problems — always suggest a path forward

### Confidence levels
- **High** — corroborated across multiple sources or verified in code
- **Medium** — single source or reasonable inference from available data
- **Low** — based on partial data or user-provided context that couldn't be verified
