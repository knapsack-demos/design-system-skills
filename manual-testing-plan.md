# Manual Testing Plan

A guide for early beta testers at Knapsack to kick the tires on the design system skills suite. The goal is to validate that skills produce useful output, degrade gracefully, and feel natural in real DS team workflows.

## Setup

### Prerequisites
- Claude Code installed and working
- Access to a design system you work with (Knapsack's own DS, a customer's system, or a public one like Carbon or Material)
- At least one MCP integration configured (Figma, GitHub, or a Knapsack workspace MCP — though skills should also be tested with zero MCPs)

### Install the plugin

```bash
# Local development (from repo clone)
claude --plugin-dir ./design-system-skills
```

### Verify it loaded

Run `/ds-maturity-assessment` — you should see Claude detect your available integrations and start asking questions. If it launches without errors, the plugin is loaded correctly.

## Testing Approach

Test in three rounds, each building on the last. Each round has specific skills to try, things to watch for, and a feedback template.

---

## Round 1: Foundation + Support (Day 1)

**Goal**: Validate the core loop — can the suite answer questions, capture decisions, and recall them later?

### Test 1.1: Decision Record (cold start)

Run `/ds-decision-record` with no prior configuration.

**Try this**: "We decided to use compound components (Tabs.Root, Tabs.List, Tabs.Panel) instead of a monolithic Tabs component with config props."

**Watch for**:
- Does it ask where to store the record? (Should not assume Notion or any specific tool)
- Does the output capture rationale well, or does it need more prompting?
- Is the structured format useful, or does it feel like overhead?
- If Notion MCP is available, does it offer to write there? If not, does it handle that cleanly?

### Test 1.2: Decision Query (recall)

After recording at least one decision, run `/ds-decision-query`.

**Try this**: "What's our approach to compound vs. monolithic components?"

**Watch for**:
- Does it find the decision you just recorded?
- Is the answer useful without re-reading the full record?
- What happens if you query something that has no recorded decision?

### Test 1.3: Support Answer (real question)

Run `/ds-support-answer` with a question someone has actually asked about your DS.

**Try this**: Use a real Slack question from the last month. Something like "Which component should I use for a settings panel with collapsible sections?"

**Watch for**:
- Does it find the right component(s) from available sources?
- Does it check Decision Memory for relevant context?
- Is the answer something you'd be comfortable sending to a product team?
- Does it flag documentation gaps when the answer isn't well-documented?
- If no DS platform MCP is available, does it ask you to describe your component library?

### Test 1.4: Zero-MCP mode

Disconnect all MCPs (or test in a clean Claude Code session with none configured).

Run `/ds-support-answer` with: "We're using React. Which component should we use for a data table that needs sorting and filtering?"

**Watch for**:
- Does it explain what it would normally check and ask you to provide the info?
- Is the output still useful based on conversation context alone?
- Does it feel broken, or does it feel like a reasonable conversation?

---

## Round 2: Governance + Intelligence (Day 2-3)

**Goal**: Validate that governance skills embody "guide, don't police" and that intelligence skills produce actionable output.

### Test 2.1: Contribution Triage

Run `/ds-contribution-triage` with a real or realistic contribution.

**Try these** (one small, one large):
- Small: "A product team submitted a PR adding a `size='compact'` variant to the Button component"
- Large: "The payments team is proposing a new DataGrid component for their transaction tables"

**Watch for**:
- Does it classify correctly (small enhancement vs. new feature)?
- Does it check for duplicates/existing solutions?
- Is the routing recommendation useful?
- Does graduated trust work? (If contributor context isn't available, does it handle that gracefully?)

### Test 2.2: Governance Review

Run `/ds-governance-review` on a real component proposal or recent PR.

**Watch for**:
- Tone: does it suggest improvements, or does it just flag failures?
- Does it surface *why* behind governance rules (from Decision Memory if populated)?
- For each finding, does it offer a concrete path to fix it?
- Does it include "What's Good" or only problems?
- Would a contributor feel guided or rejected?

### Test 2.3: Token Audit

Run `/ds-token-audit` against your token system.

**Watch for**:
- Does it correctly assess semantic vs. primitive ratio?
- Are the naming consistency findings accurate?
- Is the AI-readiness assessment useful? (Would you act on it?)
- If using Knapsack MCP, does it read tokens correctly? If using Figma MCP? If using neither?

### Test 2.4: Health Check

Run `/ds-health-check`.

**Watch for**:
- Does it pull from all available sources without errors?
- Is the narrative useful for leadership, or does it read like a data dump?
- Does it focus on delivery outcomes or just adoption numbers?
- Are the recommendations actionable and prioritized?

---

## Round 3: Partnership + Creation (Day 4-5)

**Goal**: Validate skills that directly serve product teams and accelerate creation.

### Test 3.1: PR Review

Run `/ds-pr-review` on a recent PR from a product team (real or staged).

**Watch for**:
- Does it catch real issues (raw hex values, missing tokens, accessibility gaps)?
- Are suggestions specific and actionable (not generic "use design tokens")?
- Does it include rationale for each suggestion?
- Does it call out things done well?
- Would you be comfortable with this review appearing on a real PR?

### Test 3.2: Component Scaffold

Run `/ds-component-scaffold` with a Figma design for a component you're planning to build (or an existing one, to compare output vs. reality).

**Try this**: Point it at a Figma design via URL and specify your framework.

**Watch for**:
- Does it use your DS tokens correctly?
- Does the code follow your conventions? (Or generic conventions?)
- Is the Storybook story useful?
- Are the generated tests meaningful?
- Does the review checklist flag the right things?

### Test 3.3: Pattern Scout

Run `/ds-pattern-scout` if you have GitHub MCP access to product team repos.

**Watch for**:
- Does it find real patterns being built outside the DS?
- Are the "strong candidates" genuinely worth systematizing?
- Does it check Decision Memory for prior rejections?
- Is the frequency/variation evidence convincing?

### Test 3.4: AI Readiness Audit

Run `/ds-ai-readiness-audit`.

**Watch for**:
- Does it assess your spec files, token naming, and MCP setup accurately?
- Are the dimension scores reasonable?
- Would you act on the prioritized recommendations?
- Does the "source authority model" assessment make sense for your setup?

---

## Round 4: Edge Cases + Stress (Day 5+)

### Test 4.1: Conflicting sources

If you have both Figma MCP and GitHub MCP, run `/ds-source-parity` on a component where you know design and code have drifted.

**Watch for**:
- Does it detect the actual discrepancies?
- Is the severity classification reasonable?
- Does the authority model question make sense?

### Test 4.2: Skill chaining

Run a full chain:
```
/ds-pattern-scout → /ds-decision-record → /ds-component-scaffold
```
(Scout finds a pattern worth systematizing, record the decision to build it, scaffold the component.)

**Watch for**:
- Does context carry across skills, or does each start fresh?
- Does Decision Memory populated by earlier skills get used by later ones?
- Does the chain feel natural or forced?

### Test 4.3: Large scope

Run `/ds-impact-analysis` for a widely-used component (e.g., Button) with a hypothetical breaking change.

**Watch for**:
- Does it handle a large number of consumers without breaking?
- Are per-team summaries useful?
- Is the effort estimate reasonable?

### Test 4.4: Permissions denied

Intentionally deny an MCP tool call when Claude asks.

**Watch for**:
- Does it recover gracefully, or does the skill break?
- Does it ask for the information another way?
- Does it note the limitation in its output?

---

## Feedback Template

After each test, capture:

```markdown
### Skill: /ds-{name}
**Date**:
**Tester**:
**MCPs available**:
**Scenario**: {what you tested}

**Output quality** (1-5):
**Graceful degradation** (1-5):
**Tone/governance alignment** (1-5):
**Actionability** (1-5):

**What worked well**:
-

**What didn't work**:
-

**Suggestions**:
-

**Would you use this skill regularly?** Yes / Maybe / No
**Why**:
```

## What We're Validating

| Question | How we'll know |
|----------|---------------|
| Do skills produce useful output? | Testers rate output quality 4+ and say they'd use the skill regularly |
| Does graceful degradation work? | Skills with zero MCPs still produce actionable output (rated 3+) |
| Is the governance tone right? | Governance skills feel like guidance, not gatekeeping (tone rated 4+) |
| Does Decision Memory compound? | Later skills in a chain produce better output than the same skill run cold |
| Are the right skills prioritized? | Phase 1 skills (decision-record, support-answer, contribution-triage, pr-review) get the highest "would use regularly" scores |
| What's missing? | Testers consistently ask for something the suite doesn't cover |
| What's unnecessary? | Skills that testers skip or rate as low-value |

## Timeline

| Round | Focus | Duration | Skills tested |
|-------|-------|----------|--------------|
| 1 | Foundation + Support | 1 day | decision-record, decision-query, support-answer |
| 2 | Governance + Intelligence | 2 days | contribution-triage, governance-review, token-audit, health-check |
| 3 | Partnership + Creation | 2 days | pr-review, component-scaffold, pattern-scout, ai-readiness-audit |
| 4 | Edge cases + Stress | 1+ day | source-parity, skill chaining, large scope, permission denial |

Total: approximately one week for a thorough evaluation. A quick pass through Rounds 1-2 can be done in a single day.

## Reporting

After testing, compile feedback into a summary covering:
1. **Top 5 skills by usefulness** — which would you adopt immediately?
2. **Top 3 issues** — what needs to be fixed before wider release?
3. **Missing skills** — what workflow isn't covered?
4. **Unnecessary skills** — what should be cut or merged?
5. **Integration gaps** — where did MCP limitations block useful output?
6. **Governance tone** — did "guide, don't police" land consistently?
