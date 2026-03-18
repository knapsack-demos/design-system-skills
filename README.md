# Design System Skills for Claude Code

A comprehensive skill suite for design system teams at enterprise scale. 29 skills across 7 domains that help DS teams operate as coordination infrastructure — absorbing support tax, strengthening governance, and preparing the system to serve both humans and AI agents.

Every integration is optional. Works with a fully instrumented enterprise setup (Figma, GitHub, Linear, Slack, Notion, DS platform MCPs) or with no integrations at all — skills degrade gracefully and work from conversation context when needed.

## Installation

### From GitHub (recommended)

```bash
# Add the marketplace
/plugin add https://github.com/knapsack-labs/design-system-skills/raw/main/marketplace.json

# Install the plugin
/plugin install design-system-skills
```

### Local development

```bash
# Clone the repo
git clone https://github.com/knapsack-labs/design-system-skills.git

# Run Claude Code with the plugin
claude --plugin-dir ./design-system-skills
```

### Verify installation

After installing, run any skill as a slash command:

```
/ds-maturity-assessment
```

Claude will detect your available integrations, ask for any needed configuration, and run the skill.

## Configuration

**No configuration is required to get started.** Skills detect available MCP integrations at runtime and ask for preferences on first use.

Optional integrations that enhance the skills (all detected automatically):

| Integration | What it enables |
|------------|----------------|
| **Figma MCP** | Design specs, variables, component structure, Code Connect |
| **GitHub MCP** | Code search, PR review, contributor analysis, component scanning |
| **Linear MCP** | Issue tracking, project management, cycle data |
| **Slack MCP** | Question gathering, signal synthesis, announcements |
| **Notion MCP** | Decision storage, report publishing, team documentation |
| **DS Platform MCP** (Zeroheight, Supernova, Knapsack, etc.) | Component data, tokens, patterns, governance rules |
| **Axe / Accessibility MCP** | Automated WCAG auditing |
| **Playwright MCP** | Browser-based component testing |
| **Storybook MCP** | Component manifests, visual testing |

When a skill needs a user preference (where to store decisions, which source is authoritative, whether to post directly or review first), it asks once and remembers for the session.

## Skills

### Foundation Layer: Decision Memory

These two skills form the knowledge backbone of the suite. Every other skill can query the Decision Memory for rationale behind past decisions. Start here.

**`/ds-decision-record`** — After any DS decision (component approved/rejected, token naming convention chosen, governance rule changed), capture the what, why, and alternatives considered. Run whenever the team makes a call worth remembering.

**`/ds-decision-query`** — When anyone asks "why did we do X?" or "what's our stance on Y?", query the decision history for relevant rationale. Also called internally by other skills like `/ds-support-answer` and `/ds-governance-review`.

---

### Domain 1: System Intelligence

Skills that observe and detect — understanding the current state of the design system across sources, tokens, adoption, and maturity.

**`/ds-health-check`** — Run periodically (weekly/monthly) or before a leadership review to generate a health assessment covering source parity, token coverage, contribution velocity, and delivery outcomes. Produces a leadership-ready narrative, not a raw dashboard.

**`/ds-token-audit`** — Run when onboarding a new brand/theme, preparing for a W3C/DTCG migration, or periodically to check naming consistency, semantic coverage, unused tokens, cross-source parity, and AI-readiness. Flags where token architecture is carrying intent vs. just carrying values.

**`/ds-source-parity`** — Run when design-code drift is suspected or before a major release. Compares what's in Figma against what's in code, surfaces conflicts, and recommends which source should be authoritative. Turns silent disagreement into visible decisions.

**`/ds-impact-analysis`** — Run before deprecating or changing a component/token. Answers "if we change X, who's affected and how badly?" by scanning consuming codebases, then generates per-team impact summaries.

**`/ds-maturity-assessment`** — Run when a new team is adopting the DS, during annual planning, or when deciding where to invest next. Assesses maturity across tokens, governance, documentation, AI readiness, and contribution model — starting from what's already working, not theoretical ideals.

---

### Domain 2: Contribution & Governance

Skills that classify, route, and review — making the right thing the easy thing for contributors while maintaining system integrity.

**`/ds-contribution-triage`** — Run when a new contribution comes in (PR, proposal, Slack request). Classifies it (fix/small/large/new), checks for duplicates, assesses contributor context (team adoption level, prior history), and routes to the right workflow. High-trust contributors get fast-tracked.

**`/ds-governance-review`** — Run when a component or pattern proposal needs evaluation. Reviews against naming conventions, token usage, accessibility, and brand rules — surfacing the *why* from Decision Memory and offering a path to compliance, not just a pass/fail gate.

**`/ds-deprecation-plan`** — Run when a component or token needs to be retired. Identifies all consumers, generates per-team migration guides, creates tracking tickets, and drafts announcements. Orchestrates the full lifecycle instead of a single changelog entry.

**`/ds-release-notes`** — Run at each DS release. Generates categorized release notes (new/enhanced/fixed/deprecated/breaking) from Git history, tailored for different audiences (devs, designers, PMs). Optionally posts to Slack or Notion.

---

### Domain 3: Documentation & Knowledge

Skills that generate, recommend, and answer — reducing the documentation burden while making DS knowledge accessible to everyone.

**`/ds-component-doc`** — Run when a new component ships or an existing one changes significantly. Generates documentation from code and design specs — description, usage guidance, props/API, do/don't examples, accessibility notes. Adapts to the reader's role (designer vs. developer vs. PM).

**`/ds-usage-guidance`** — Run when a product team asks "which component should I use for X?" Queries the component library, Decision Memory, and pattern docs to produce a structured recommendation with rationale and code examples.

**`/ds-onboarding-guide`** — Run when a new team or engineer starts consuming the DS. Generates a personalized onboarding guide based on their tech stack, likely component needs, and common pitfalls — so the DS team doesn't have to walk each new consumer through manually.

**`/ds-support-answer`** — Run on any incoming DS usage question (Slack, office hours, ad hoc). Searches documentation, Decision Memory, and patterns to produce an answer. DS team reviews before posting, or auto-posts for high-confidence answers. Every answer strengthens the Decision Memory.

---

### Domain 4: Adoption & Health

Skills that measure, synthesize, and track — translating system activity into outcomes that leadership and the DS team can act on.

**`/ds-adoption-report`** — Run monthly or quarterly for leadership. Translates system usage into delivery outcomes — time-to-ship, rework reduction, onboarding speed — using industry benchmarks to project ROI. Leads with what the system enabled, not adoption counts.

**`/ds-survey-synthesis`** — Run after a satisfaction survey, or periodically to synthesize signals from office hours notes, Slack threads, and support tickets. Identifies themes, sentiment trends, and top pain points, then outputs prioritized improvement recommendations.

**`/ds-contributor-health`** — Run monthly to track contribution patterns across teams. Who's contributing, what types, velocity trends, and early warning signs of disengagement (teams that stopped contributing, rising workaround signals).

---

### Domain 5: Product Team Partnership

Skills that review, guide, and prepare — making the DS team a force multiplier for product teams instead of a bottleneck.

**`/ds-pr-review`** — Run on PRs from product teams (or integrate as an automated reviewer). Checks component usage, token adherence, accessibility patterns, naming conventions. Leaves suggestions with rationale — a guide, not a gatekeeper.

**`/ds-migration-guide`** — Run when a DS version upgrade has breaking changes. Scans a specific team's codebase for affected usage, generates step-by-step migration instructions tailored to their code, and estimates effort.

**`/ds-office-hours-prep`** — Run before office hours or design council meetings. Synthesizes recent Slack questions, open issues, PR review themes, and survey feedback into a briefing. Surfaces recurring topics that may warrant new docs or components.

**`/ds-pattern-scout`** — Run periodically or before roadmap planning. Searches product team codebases for repeated UI patterns built outside the DS. Surfaces candidates for systematization with frequency and variation evidence — finds desire paths worth paving.

---

### Domain 6: AI-Augmented Creation

Skills that scaffold, audit, test, and translate — accelerating component creation while maintaining quality and consistency.

**`/ds-component-scaffold`** — Run when starting a new component. Takes a Figma design and target framework, generates a component skeleton following the DS's conventions, tokens, and coding standards — including Storybook story and basic tests. Always requires human review.

**`/ds-a11y-audit`** — Run on any component or page to check accessibility. Runs automated checks (catching ~57% of real-world issues), categorizes what needs human review, and generates fix suggestions with DS-specific context. Produces per-component accessibility scorecards.

**`/ds-test-generate`** — Run after building or modifying a component. Generates unit and interaction tests based on props, variants, and documented behavior — covering rendering, accessibility, keyboard interaction, and state changes in the team's testing framework.

**`/ds-framework-translate`** — Run when a component needs to exist in multiple frameworks. Translates an implementation from one framework to another (React to Vue, Web Components to Angular, etc.) while preserving shared tokens, stories, and documentation structure.

---

### Domain 7: AI Readiness

Skills that assess, generate, and optimize — preparing the design system to serve as a control plane for AI-driven product delivery.

**`/ds-ai-readiness-audit`** — Run when evaluating how well the DS serves AI coding tools. Scores semantic token quality, documentation completeness, spec file coverage, governance rule structure, source authority model, and MCP availability. Identifies what's missing from the control plane.

**`/ds-spec-file-generate`** — Run when setting up or updating AI tool integration. Generates spec/rules files (CLAUDE.md, .cursor/rules/, llms.txt) from the DS's components, tokens, governance rules, and decision records — encoding organizational context for AI consumption.

**`/ds-context-optimize`** — Run when AI tools are producing non-compliant output. Diagnoses root cause (usually missing context, not bad AI), identifies gaps in spec files or documentation, and tracks regeneration cycles as a signal of context quality. Fewer cycles to correctness = better control plane.

## Skill Chaining

Skills are designed to work independently, but they're more powerful in sequence. Suggested chains:

```
/ds-maturity-assessment → /ds-ai-readiness-audit → /ds-spec-file-generate
  Assess → audit AI readiness → generate spec files

/ds-contribution-triage → /ds-governance-review → /ds-component-doc → /ds-release-notes
  Triage → review → document → announce

/ds-deprecation-plan → /ds-migration-guide → /ds-impact-analysis
  Plan deprecation → generate guides → track impact

/ds-survey-synthesis → /ds-adoption-report → /ds-office-hours-prep
  Synthesize feedback → report to leadership → prep for discussion

/ds-pattern-scout → /ds-decision-record → /ds-component-scaffold → /ds-a11y-audit → /ds-test-generate → /ds-component-doc
  Discover → decide → build → verify → test → document
```

## Architecture

```
design-system-skills/
├── .claude-plugin/plugin.json     Plugin manifest
├── marketplace.json               Distribution config
├── agents/                        Subagent methodologies
│   ├── code-scanner.md            Codebase pattern search
│   ├── signal-gatherer.md         Multi-source signal collection
│   └── source-comparator.md       Cross-source conflict detection
├── context/                       Shared context (read by all skills)
│   ├── ds-context-guide.md        MCP detection, config, degradation
│   ├── governance-philosophy.md   "Guide, don't police" principles
│   └── output-patterns.md        Standard output formats
└── skills/                        29 skill definitions
    └── ds-*/SKILL.md
```

**Agents** are methodology files that skills reference when launching parallel subagents for code scanning, signal gathering, or source comparison. They ship inside the plugin — no external dependencies.

**Context** files are the shared brain. Every skill reads the context guide to detect available integrations and adapt. The governance philosophy ensures consistent tone across all governance-related skills.

## Design Principles

1. **Zero required integrations.** Every MCP is optional. Skills detect, ask, and degrade gracefully.
2. **Guide, don't police.** Governance skills suggest improvements with rationale, not just flags.
3. **Outcomes over adoption.** Metrics skills lead with delivery impact, not component counts.
4. **Platform-agnostic.** Works with any DS platform MCP through a context abstraction layer.
5. **Compounds over time.** Decision Memory gets richer with every use, making all skills smarter.
6. **Start with reality.** Skills honor desire paths and organizational reality over theoretical purity.

## Contributing

Contributions welcome. Each skill is a standalone SKILL.md file — easy to add, modify, or extend.

- Skills should read `context/ds-context-guide.md` for environment detection
- Skills should read `context/governance-philosophy.md` if they involve governance or review
- Skills should follow `context/output-patterns.md` for consistent formatting
- All integrations must be optional with graceful degradation

## License

License TBD. This project is not yet licensed for public distribution.
