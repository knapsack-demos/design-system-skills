# Design System Skills for Claude Code

Most design system teams are drowning in coordination work. Answering the same Slack questions. Reviewing PRs against rules no one can find the rationale for. Producing adoption reports that count components when leadership wants to know about delivery impact. Running governance processes that product teams experience as friction rather than infrastructure.

This is a suite of 29 skills that absorb that tax. They detect your integrations at runtime, degrade gracefully when tools are missing, and get smarter over time through a shared Decision Memory that accumulates the *why* behind every call the team makes.

Every integration is optional. The skills work with a fully instrumented enterprise setup — Figma, GitHub, Linear, Slack, Notion, your DS platform — or with nothing at all, operating from conversation context alone. No configuration required to start. The system meets you where you are.

## Getting Started

Clone the repo and point Claude Code at it:

```bash
git clone https://github.com/knapsack-labs/design-system-skills.git
```

The skills live in `.claude/skills/` and register as slash commands. Run any skill directly:

```
/ds-maturity-assessment
```

Claude detects available integrations, asks for preferences on first use, and runs the skill.

### Integrations

All detected automatically. All optional.

| Integration | What it enables |
|------------|----------------|
| **DS Platform MCP** (Knapsack, Zeroheight, Supernova, etc.) | Component data, tokens, patterns, governance rules |
| **Figma MCP** | Design specs, variables, component structure, Code Connect |
| **GitHub MCP** | Code search, PR review, contributor analysis, component scanning |
| **Linear MCP** | Issue tracking, project management, cycle data |
| **Slack MCP** | Question gathering, signal synthesis, announcements |
| **Notion MCP** | Decision storage, report publishing, team documentation |
| **Axe / Accessibility MCP** | Automated WCAG auditing |
| **Playwright MCP** | Browser-based component testing |

## Skills

### Foundation Layer: Decision Memory

Every other skill in the suite can query Decision Memory for rationale behind past decisions. This is the backbone — the part that turns a collection of tools into a system that compounds.

**`/ds-decision-record`** — Capture a decision with its rationale, alternatives, and context. Run whenever the team makes a call worth remembering.

**`/ds-decision-query`** — Query the decision history. "Why did we do X?" "What's our stance on Y?" Also called internally by `/ds-support-answer`, `/ds-governance-review`, and others.

---

### System Intelligence

Skills that observe and detect — understanding the current state across sources, tokens, adoption, and maturity.

**`/ds-health-check`** — Periodic health assessment covering source parity, token coverage, contribution velocity, and delivery outcomes. Produces a leadership-ready narrative, not a raw dashboard.

**`/ds-token-audit`** — Audit naming consistency, semantic coverage, W3C/DTCG compliance, cross-source parity, and AI-readiness. Flags where token architecture is carrying intent versus just carrying values.

**`/ds-source-parity`** — Compare what's in Figma against what's in code. Surface conflicts. Recommend which source should be authoritative. Turn silent disagreement into visible decisions.

**`/ds-impact-analysis`** — Before deprecating or changing a component: "If we change X, who's affected and how badly?" Scans consuming codebases, generates per-team impact summaries.

**`/ds-maturity-assessment`** — Assess maturity across tokens, governance, documentation, AI readiness, and contribution model. Starts from what's already working, not theoretical ideals.

---

### Contribution & Governance

Making the right thing the easy thing for contributors while maintaining system integrity. Every governance skill here operates as a suggestion engine — guide, don't police.

**`/ds-contribution-triage`** — Classify incoming contributions (fix/small/large/new), check for duplicates, assess contributor context, route to the right workflow. High-trust contributors get fast-tracked.

**`/ds-governance-review`** — Review a proposal against naming conventions, token usage, accessibility, and brand rules. Surfaces the *why* from Decision Memory and offers a path to compliance, not just a pass/fail.

**`/ds-deprecation-plan`** — Orchestrate the full deprecation lifecycle: identify consumers, generate migration guides, create tickets, draft announcements.

**`/ds-release-notes`** — Generate categorized release notes from Git history, tailored for different audiences. Optionally post to Slack or Notion.

---

### Documentation & Knowledge

Reducing the documentation burden while making DS knowledge accessible to everyone who needs it.

**`/ds-component-doc`** — Generate documentation from code and design specs: description, usage guidance, props/API, do/don't examples, accessibility notes. Adapts to the reader's role.

**`/ds-usage-guidance`** — "Which component should I use for X?" Structured recommendation with rationale and code examples.

**`/ds-onboarding-guide`** — Personalized onboarding for a new team or engineer based on their stack, likely component needs, and common pitfalls.

**`/ds-support-answer`** — Answer any DS usage question by searching documentation, Decision Memory, and patterns. Every answer strengthens the knowledge base.

---

### Adoption & Health

Translating system activity into outcomes that leadership and the DS team can act on.

**`/ds-adoption-report`** — Periodic report translating usage into delivery outcomes: time-to-ship, rework reduction, onboarding speed. Leads with what the system enabled, not adoption counts.

**`/ds-survey-synthesis`** — Synthesize signals from surveys, office hours, Slack, and support tickets. Identify themes, sentiment, and prioritized improvement recommendations.

**`/ds-contributor-health`** — Track contribution patterns across teams. Who's contributing, velocity trends, and early warnings of disengagement.

---

### Product Team Partnership

Making the DS team a force multiplier for product teams, not a bottleneck.

**`/ds-pr-review`** — Review PRs for component usage, token adherence, accessibility, naming. Suggestions with rationale — a guide, not a gatekeeper.

**`/ds-migration-guide`** — Scan a team's codebase for usage affected by breaking changes, generate step-by-step migration instructions, estimate effort.

**`/ds-office-hours-prep`** — Synthesize recent questions, issues, and PR themes into a briefing for office hours or design council meetings.

**`/ds-pattern-scout`** — Search product team codebases for repeated UI patterns built outside the DS. Surface candidates for systematization with frequency evidence. Find desire paths worth paving.

---

### AI-Augmented Creation

Accelerating component creation while maintaining quality and consistency.

**`/ds-component-scaffold`** — Generate a component skeleton from a Figma design and target framework, following the DS's conventions, tokens, and coding standards. Always requires human review.

**`/ds-a11y-audit`** — Automated accessibility checks catching ~57% of real-world issues, with categorization of what needs human review and fix suggestions with DS-specific context.

**`/ds-test-generate`** — Generate unit and interaction tests based on props, variants, and documented behavior.

**`/ds-framework-translate`** — Translate a component from one framework to another while preserving shared tokens, stories, and documentation structure.

---

### AI Readiness

Preparing the design system to function as a control plane for AI-driven delivery. This is where it gets interesting.

**`/ds-ai-readiness-audit`** — Score how well the DS serves AI coding tools across semantic token quality, documentation completeness, spec file coverage, governance structure, source authority, and MCP availability.

**`/ds-spec-file-generate`** — Generate spec/rules files (CLAUDE.md, .cursor/rules/, llms.txt) that encode DS context for AI tools. Turn organizational knowledge into machine-readable infrastructure.

**`/ds-context-optimize`** — When AI tools produce non-compliant output, diagnose the root cause. It's usually missing context, not bad AI. Track regeneration cycles as a signal of context quality. Fewer cycles to correctness means a better control plane.

## Skill Chaining

Skills work independently, but they compound in sequence:

```
/ds-maturity-assessment → /ds-ai-readiness-audit → /ds-spec-file-generate
  Assess → audit AI readiness → generate spec files

/ds-contribution-triage → /ds-governance-review → /ds-component-doc → /ds-release-notes
  Triage → review → document → announce

/ds-deprecation-plan → /ds-migration-guide → /ds-impact-analysis
  Plan deprecation → generate guides → track impact

/ds-pattern-scout → /ds-decision-record → /ds-component-scaffold → /ds-a11y-audit → /ds-test-generate → /ds-component-doc
  Discover → decide → build → verify → test → document
```

## Architecture

```
design-system-skills/
├── .claude/skills/
│   ├── agents/                    Subagent methodologies
│   │   ├── code-scanner.md        Codebase pattern search
│   │   ├── signal-gatherer.md     Multi-source signal collection
│   │   └── source-comparator.md   Cross-source conflict detection
│   ├── context/                   Shared context (loaded by all skills)
│   │   ├── ds-context-guide.md    MCP detection, configuration, graceful degradation
│   │   ├── governance-philosophy.md   "Guide, don't police" principles
│   │   └── output-patterns.md    Standard output formats and audience conventions
│   └── ds-*/SKILL.md             29 skill definitions
└── README.md
```

**Agents** are methodology files that skills reference when launching parallel subagents for code scanning, signal gathering, or source comparison. They run as haiku-tier models for cost efficiency and include output contracts to keep return sizes bounded.

**Context** files are the shared brain. Every skill reads the context guide to detect integrations and adapt. The governance philosophy ensures all governance-related skills operate as suggestion engines, not gatekeepers. Output patterns enforce consistent formatting across audiences.

## Design Principles

**Zero required integrations.** Every MCP is optional. Skills detect what's available, adapt, and produce the best output they can from whatever they have. If nothing is available, they work from conversation context.

**Guide, don't police.** Governance skills surface the *why* behind every rule and offer a path to compliance. A rule without a rationale is just arbitrary enforcement — and these skills flag that gap rather than enforcing it.

**Outcomes over adoption.** "47 components adopted" means nothing. "47 components in active use across 12 product teams, saving an estimated 340 hours of duplicated implementation effort per quarter" — that's a different conversation with leadership.

**Compounds over time.** Decision Memory gets richer with every use, making every skill in the suite smarter. The investment accrues.

**Start with reality.** Skills honor desire paths and organizational reality over theoretical purity. A team using 60% of the design system well is better than a team forced to use 100% resentfully.

## Contributing

Each skill is a standalone SKILL.md file. To add or modify skills:

- Read `context/ds-context-guide.md` for environment detection patterns
- Read `context/governance-philosophy.md` if the skill involves governance or review
- Follow `context/output-patterns.md` for consistent formatting
- All integrations must be optional with graceful degradation

## License

License TBD.
