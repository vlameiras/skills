# Proposal Visual Explainer

An agent skill for turning dense, math-heavy, stateful, or AI-authored technical proposals (PRs, RFCs, architecture plans, policy designs) into faithful, interactive visual explainers.

## Why This Exists

AI-authored proposals and complex engineering RFCs are often easy to skim and hard to truly verify. Reading prose formulas or static diagrams hides how rules interact over time—such as lag windows, asymmetric rate limits, unit drift, or edge-case cutoffs.

This skill guides an agent to build a **single-file, zero-dependency interactive HTML explainer** backed by an **automated headless verification script**, so you can inspect the exact math step by step, stress-test failure scenarios, tweak policy knobs, and catch design flaws *before* approving or shipping.

## What It Produces

- **`index.html`** — A self-contained, offline-ready analytical web page (inline CSS, inline SVG, vanilla JS, zero CDN dependencies) structured around 6 sections:
  1. **The "Why"** — Concrete side-by-side contrast of the status quo vs. the proposal.
  2. **Architecture & Safeguards** — Scope boundaries, layered protections, and explicit operational limits.
  3. **Unified Closed-Loop Simulator** — One multi-step timeline starting on Step 1 with a per-step live formula inspector, 4–5 named stress scenarios, cumulative scorecards, and a plain-English *"What changed on this step?"* banner.
  4. **Policy Experimentation & Sensitivity Matrix** — Live controls defaulting strictly to the proposal's values, plus an optional clickable parameter-sweep matrix color-coded by failure outcome.
  5. **Rules, Guards & Rollout** — Invariants, safety stops, prerequisites, open decisions, and rollout phases.
  6. **Plain-English Glossary** — Definitions for every symbol, variable, and domain term on the page.
- **`check.mjs`** — A companion Node script that extracts and runs the embedded simulator across all scenarios and steps, asserting invariants against both local and deployed HTML.
- **`sweep.mjs`** *(optional)* — A local parameter-sweep script for comparing alternative configurations under fixed constraints.

## Example Prompts

- *"I'm having trouble understanding how the proposal in PR #147 works. Build me an interactive visual explainer."*
- *"Turn this RFC into a visual simulator so we can stress-test the failure modes and test alternative thresholds."*
- *"Audit this explainer strictly against the latest PR commits and comments, and tell me if the simulation surfaces any weak spots in the plan."*

## Skill Structure

- [SKILL.md](./SKILL.md) — Main workflow and rules loaded when the skill activates.
- [references/architecture-and-ux.md](./references/architecture-and-ux.md) — 6-section layout, simulator UX rules, naming clarity, and accessibility checks.
- [references/fidelity-and-verification.md](./references/fidelity-and-verification.md) — Fidelity audit checklist, `check.mjs` pattern, parameter sweeps, and PR feedback workflow.

## Installation

```bash
npx skills add vlameiras/skills --skill proposal-visual-explainer
```
