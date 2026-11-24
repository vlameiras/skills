# Fidelity Audit, Automated Verification & Policy Sweeps

An interactive explainer is only as valuable as its faithfulness to the proposal. A subtle shortcut in the simulator can either hide a real flaw in the proposal or invent a fake one.

## 1. Fidelity Audit Checklist

After building (or updating) the explainer, audit `index.html` strictly against the proposal document and PR comments:

1. **No Lookahead Bias:** Does every step compute rolling averages, drift factors, or forecasts using *only* data available at that moment (e.g., completed prior periods), never peering at the current/future step?
2. **Exact Window & Expiry Semantics:** Do temporary states, fallback flags, or cooldown windows expire after the exact number of steps specified in the proposal (rather than staying sticky forever)?
3. **Rounding & Float Precision:**
   - Do step-limit clamps round in the conservative direction (`Math.ceil` / `Math.floor`) so a max-change bound (e.g., `-10%/day`) can never be slightly exceeded?
   - Do threshold checks use an epsilon (e.g., `>= limit - 0.01` or an explicit boolean flag) so floating-point ULP rounding cannot silently skip a trigger?
4. **Constants & Control Bounds:** Do every constant, floor, ceiling, hysteresis threshold, and slider `min`/`max`/`step` match the proposal's spec?
5. **Dual-Metric / Unit Integrity:** Are thresholds compared against the exact metric they actually govern (e.g., internal estimate vs. external billed total)?
6. **Copy ↔ Code Parity:** Does every explanatory card, diagram label, and glossary entry match what the JS actually executes (including skip/deadband rules and subset relationships)?
7. **Proposal Drift Check:** Re-check the PR's latest commits and review comments before finalizing—update terminology, formulas, and caveats if the author pushed changes.

## 2. Companion Verification Script (`check.mjs`)

Always create a lightweight, zero-dependency Node script (`check.mjs`) next to `index.html` that validates both local and deployed HTML:

```js
// Pattern for check.mjs
import { readFileSync } from 'node:fs';
import vm from 'node:vm';

const target = process.argv[2] || new URL('./index.html', import.meta.url);
const html = readFileSync(target, 'utf8');

// 1. Extract inline <script> and execute in a minimal DOM-stubbed sandbox
const scriptMatch = html.match(/<script>([\s\S]*?)<\/script>/);
if (!scriptMatch) throw new Error('Inline script not found');
// Provide lightweight stub document/window so simulation functions can be called headlessly

// 2. Assert invariants across ALL scenarios and ALL steps:
//    - Every step produces finite, non-NaN values within [FLOOR, MAX]
//    - Rate-of-change limits (e.g., brake/raise clamps) are never violated
//    - Guard conditions pause writes without falsely triggering hard cutoffs
//    - Key scenario milestones (e.g., steady baseline finishes clean; stress scenario hits expected guard/stop)
//    - Policy presets and custom overrides behave deterministically
//    - Expected glossary / caveat strings exist in HTML
```

Run `node check.mjs` after every edit, and after deploying, download the live URL to a temp file and run `node check.mjs /tmp/live.html` (plus a byte-for-byte hash check against the committed `index.html`).

## 3. Parameter Sweeps & Interactive Policy Matrix

When the simulation reveals that the proposal's default parameters struggle under stress:

1. **Write a local headless sweep script (`sweep.mjs`)** that imports/evaluates the exact simulator from `index.html` and tests the grid of candidate parameter combinations across all scenarios.
2. **Respect user constraints:** Lock any non-negotiable parameters (e.g., fixed max cap or fixed budget ceiling) before sweeping.
3. **Measure meaningful failure metrics:** Track hard cutoffs / all-user lockouts, churn (number of interventions/alerts), and baseline impact (whether normal usage is harmed).
4. **Embed the interactive matrix in the UI:** Render a compact clickable table inside a collapsible `<details>` block (e.g., Parameter A × Parameter B), color-coded green/amber/red by failure outcome. Clicking any cell applies its exact parameters to the live simulator.
5. **Rank recommendations by minimal diff:** Prefer options that achieve the goal using **existing parameters** already in the proposal over options that require inventing new mechanisms or reopening settled design decisions.

## 4. Turning Findings into Proposal Feedback

Clearly separate two categories when reporting back to the user:
- **Explainer fixes** (bugs or omissions in `index.html` compared to the spec) → fix and verify.
- **Proposal weak spots surfaced by simulation** (genuine edge cases, slow lag windows, asymmetric ratchets, fixed-unit drift, or conflicts with existing prod config) → present concisely with exact scenario/step evidence and offer to draft a focused PR review comment.
