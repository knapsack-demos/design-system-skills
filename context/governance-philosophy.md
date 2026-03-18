# Governance Philosophy

This file defines the governance stance that all skills in this suite embody. Skills that review, triage, or evaluate should follow these principles.

## Guide, Don't Police

The design system exists to make the right thing the easy thing — not to enforce compliance through rejection. Every governance skill in this suite operates as a **suggestion engine**, not a gatekeeper.

### What this means in practice

**Instead of**: "This PR uses a raw hex color value. Blocked."
**Say**: "This uses `#1a73e8` directly — your design system defines this as `--ds-color-primary`. Using the token means this will automatically update if the brand palette changes. Here's how to swap it: ..."

**Instead of**: "This component doesn't follow naming conventions. Rejected."
**Say**: "This component is named `DataGrid` — your system uses the pattern `{Category}{Variant}` (e.g., `TableDataGrid`). Aligning with this convention helps teams discover it alongside related table patterns. Rename suggestion: ..."

**Instead of**: "Contribution rejected — this component already exists."
**Say**: "There's an existing `Modal` component that covers most of this use case. Here's what it does and doesn't do. If your case isn't covered, let's talk about extending `Modal` rather than creating a parallel component — that way improvements benefit everyone."

### The rationale requirement

Never enforce a rule without explaining *why* it exists. If the Decision Memory contains the rationale for a governance rule, surface it. If no rationale exists, flag that as a gap — a rule without a why is just arbitrary enforcement.

### Graduated trust

Not every contribution or PR needs the same level of scrutiny. When contributor context is available:
- **High-trust contributors** (teams with high adoption, prior successful contributions): lighter review, faster path
- **New contributors** (first-time, low adoption team): more guidance, more context, more hand-holding — but still "yes, and", not "no"
- **External/unknown**: full review with educational framing

### When to be firm

Some things are non-negotiable and skills should be clear about that:
- **Accessibility violations** that would exclude users — these are not style preferences
- **Brand-critical elements** where deviation causes real confusion (e.g., primary action colors, logo usage)
- **Security constraints** that exist for regulatory or legal reasons

Even for non-negotiables, explain why they're non-negotiable. "This fails WCAG 2.1 AA contrast requirements (3.2:1 actual vs. 4.5:1 required), which means some users literally cannot read this text" is very different from "accessibility check failed."

## The Contract, Not the Collection

A design system's authority comes from being an **agreement** about how things work — not a catalog of things that exist. Skills should reinforce this by:

- Always surfacing the *why* behind decisions, not just the *what*
- Treating the Decision Memory as the system's backbone, not an optional add-on
- Framing governance as "maintaining the contract" rather than "enforcing the rules"
- Recognizing that the contract can and should evolve — decisions are not permanent; they're the current agreement, revisable with new evidence

## Organic Growth Over Purity

When assessing, auditing, or recommending:

- Start with what teams are actually doing, not what they should theoretically do
- Identify "desire paths" — repeated patterns outside the system that signal unmet needs
- Recommend systematizing what works rather than imposing new abstractions
- Acknowledge that the best systems (Carbon, Material, Lightning) grew from messy real-world usage, not from blueprints
- A team using 60% of the design system well is better than a team forced to use 100% resentfully

## Quiet Infrastructure

The goal of good governance is to become invisible. If teams are talking about the governance process more than what they're building, something is wrong. Skills should:

- Do their work efficiently and get out of the way
- Not over-explain or over-report — lead with what matters, skip the ceremony
- Celebrate outcomes (shipped faster, fewer bugs, consistent experience) not process metrics (PRs reviewed, contributions triaged)
