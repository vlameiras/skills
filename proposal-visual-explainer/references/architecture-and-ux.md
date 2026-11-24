# Architecture, Simulator UX & Accessibility Rules

Concrete patterns distilled from iterating on real technical proposal explainers.

## 1. The 6-Section Narrative Arc

Keep the page linear, scannable, and self-contained:

| # | Section | Goal | Pitfalls to Avoid |
|---|---|---|---|
| 1 | **The "Why"** | Side-by-side comparison of naive/current approach vs. proposed approach with concrete numbers. | Using different cohort/example sizes than the simulator without stating it is a separate simplified example. |
| 2 | **Architecture & Safeguards** | Inline SVG showing boundaries (inside vs. outside scope), data/control flows, and layered protections. | Drawing a subset (e.g., exception users) as a separate parallel box; omitting operational limits mentioned in PR comments (e.g., ephemeral state, manual steps, drift). |
| 3 | **Unified Simulator + Step Inspector** | One closed-loop multi-step simulation with paired charts, step scrubber, event log, and live formula readout for the selected step. | Splitting into a redundant 1-step calculator AND a multi-step timeline (doubles maintenance and splits attention). |
| 4 | **Policy Experimentation** | Live knobs for key proposal parameters, curated presets, and (when helpful) a clickable sensitivity matrix. | Loading with custom/tuned settings instead of exact proposal defaults; hiding the Reset button; letting sliders omit the proposal's actual min/max bounds. |
| 5 | **Rules, Guards & Rollout** | Plain-English cards for decision rules, safety guards, prerequisites, open decisions, and phased rollout. | Omitting minor threshold rules (e.g., `< 2%` hysteresis/skip) in card prose while implementing them in JS. |
| 6 | **Glossary** | Plain-English definitions of every variable, formula symbol, and domain term used on the page. | Assuming the reader remembers symbols introduced three sections earlier. |

## 2. Simulator UX Rules

1. **Start on Step 1:** Every scenario must open on Step 1 (e.g., Day 1) so the introductory narrative matches the charts and scorecards. Provide **▶ Play**, **Step**, a scrubber, and **Jump to end** for readers who want the final outcome immediately.
2. **One-Sentence "What Changed Today?" Banner:** Place a prominent plain-English callout directly above the main chart that updates on every step and answers:
   - *What happened on this step?* (using the selected step's exact numbers)
   - *What is the user-visible consequence?* (explicitly distinguish *automation paused* from *users blocked* and note what continues working).
3. **Cumulative Scorecards:** KPI cards beside the charts must show counts and totals **through the selected step**, not final end-of-run totals that contradict the current step.
4. **4–5 Named Stress Scenarios:** Always include:
   - 1 **Steady / Baseline** scenario (shows normal operation without alarms).
   - 3–4 **Stress / Failure** scenarios tailored to the proposal's risks (e.g., mid-period surge, quiet start → late crunch, slow drift/lag, severe runaway that trips safety guards).
5. **Dual-Unit Clarity:** When a proposal tracks two related metrics in different units (e.g., estimated internal cost vs. billed external cost), plot **both** series on the chart and label which threshold watches which line.
6. **Progressive Disclosure for Assumptions:** Put a concise visible badge (**"Illustrative scenario, not production data"**) near the simulator header, and place detailed modeling assumptions inside a collapsible `<details>` block so caveats do not bury the Play button.

## 3. Naming & Language Clarity

Readers stumble most on overloaded words. Audit every chart title, badge, and button:
- **Avoid ambiguous time/unit labels:** If a policy sets a *monthly* limit that is recalculated *daily*, label the chart **"Monthly cap by day"**, never **"Daily Cap"**.
- **Distinguish soft controls from hard cutoffs:** Never label a preset **"Zero Stops"** if soft limits or guard pauses still occur; label it **"0 Hard Stops"** and explain the difference in plain English.
- **Show derived arithmetic, not magic numbers:** If Step 1 starts at a computed value (e.g., `$317`), show the 2–3 line calculation in the Step Inspector so readers never mistake a derived example for a hardcoded policy constant.

## 4. Layout, Accessibility & Visual Polish

Verify these before considering the UI done:
- **Sticky Navigation Offset:** Match section `scroll-margin-top` to the actual rendered height of the sticky header (especially when nav links wrap on narrower screens) so `#anchor` links never cover section headings or instructions.
- **Accessible Controls:**
  - Every `<input type="range">` has an associated `<label for="...">`.
  - Scenario and policy preset buttons expose `aria-pressed="true|false"`.
  - Clickable timeline/event rows are `<button>` elements (never `<div onclick>`) with accessible names (e.g., `"Day 25: Guard stop — cap updates paused"`).
- **Contrast (WCAG AA):** Check links on dark hero headers and colored status badges (`WARN`, `NORMAL`, `STOP`, `GUARD`) — all text must meet `>= 4.5:1` contrast.
- **Formula & Code Blocks:** Use `white-space: pre-wrap` or separate block `<div>` lines inside dark formula boxes so multi-line equations never collapse onto one line.
- **Responsive Diagrams:** Avoid wide horizontal scroll traps on narrow viewports where a vertical stack communicates the same architecture cleanly.
