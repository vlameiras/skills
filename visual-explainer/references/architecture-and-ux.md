# Architecture, Simulator UX & Accessibility Rules

Concrete patterns distilled from iterating on real technical visual explainers.

## 1. The Layered Narrative Arc (Section 0 + Sections 1–6)

Keep the page linear, scannable, and self-contained (skip or merge sections only when a subject genuinely has no stateful simulation or rollout). Always pair **high-level plain-English orientation** with deep technical accuracy so executives, skimmers, and engineers can all use the same page:

| # | Section | Goal | Pitfalls to Avoid |
|---|---|---|---|
| 0 | **The Big Picture (30 sec)** | Zero-jargon high-level overview: 1-sentence Big Idea, 3-step plain-English mental model, headline win/takeaway, plus an action-first Hero with a 3-step **"Start Here"** path. | Diving straight into formulas, jargon, or dense tables before the reader knows *what* is being solved and *why* it matters. |
| 1 | **The "Why"** | Side-by-side comparison of the naive/baseline approach vs. the mechanism being explained, with concrete numbers (≤ 5 bullets per card). | Using different example sizes than the simulator without stating it is a separate simplified example. |
| 2 | **Architecture & Safeguards** | 1-sentence left-to-right plain-English flow above an inline SVG showing boundaries (inside vs. outside scope), data/control flows, and layered protections. | Drawing a subset (e.g., exception users) as a separate parallel box; omitting operational limits mentioned in comments or config (e.g., ephemeral state, manual steps, drift). |
| 3 | **Unified Simulator + Step Inspector** | One closed-loop multi-step simulation with a 2–3 step **"Try this"** cue, paired charts, step scrubber, event log, and live formula/state readout for the selected step. | Splitting into a redundant 1-step calculator AND a multi-step timeline (doubles maintenance and splits attention). |
| 4 | **Parameter Experimentation** | 1-sentence trade-off TL;DR + 2-click experiment cue, live knobs for key parameters, curated presets, and (when helpful) a clickable sensitivity matrix. | Loading with custom/tuned settings instead of exact source defaults; hiding the Reset button; letting sliders omit the real min/max bounds. |
| 5 | **Rules, Guards & Operations** | Plain-English cards for decision rules, safety guards, prerequisites, open decisions, and rollout/lifecycle details (≤ 5 bullets per card). | Omitting minor threshold rules (e.g., `< 2%` hysteresis/skip) in card prose while implementing them in JS. |
| 6 | **Glossary** | Plain-English definitions of every variable, formula symbol, and domain term used on the page, grouped into labeled sets of **≤ 5 terms** when there are more than 5 terms. | Dumping 12–20 definitions into one undifferentiated wall, or assuming the reader remembers symbols introduced three sections earlier. |

## 1b. High-Level Framing & ADHD-Friendly Scannability (`i-have-adhd`)

Design the HTML page itself so a reader with small working memory or limited time can start immediately and never lose track of state:

1. **Action-First Hero:** Lead with the concrete headline answer/win (not preamble) and a clickable 3-step **"Start Here (~3 min total)"** strip with exact time estimates (`~30 sec`, `~1 min`).
2. **Section TL;DR + Time Badge:** Place a concrete time badge (`~30 sec read`, `~1 min interactive`) in every section header and a 1-sentence high-level **TL;DR** callout directly below the heading before any diagram, table, or math.
3. **Guided Micro-Experiments:** Put a short numbered **"Try this (~1 min)"** cue above the Simulator and a 2-click cue above the Parameter Matrix so starting takes zero guesswork.
4. **Restated Progress & One Next Action:** End every section with a compact progress strip (`Step X of 6 done: <1-line takeaway>`) and **one concrete next action** (anchor link to the next section, or at the bottom of the page, the exact command/step to run next).
5. **Cap Visible Lists to ≤ 5 Items:** Keep contrast cards, rules cards, and glossary groups at ≤ 5 items per group; use labeled groups or `<details>` progressive disclosure for larger reference sets without dropping completeness.

## 2. Simulator UX Rules

1. **Start on Step 1:** Every scenario must open on Step 1 (e.g., Day 1, Tick 1, Request 1) so the introductory narrative matches the charts and scorecards. Provide **▶ Play**, **Step**, a scrubber, and **Jump to end** for readers who want the final outcome immediately.
2. **One-Sentence "What Changed?" Banner:** Place a prominent plain-English callout directly above the main chart that updates on every step and answers:
   - *What happened on this step?* (using the selected step's exact numbers)
   - *What is the user-visible consequence?* (explicitly distinguish *automation paused* from *users blocked* and note what continues working).
3. **Cumulative Scorecards:** KPI cards beside the charts must show counts and totals **through the selected step**, not final end-of-run totals that contradict the current step.
4. **4–5 Named Stress Scenarios:** Always include:
   - 1 **Steady / Baseline** scenario (shows normal operation without alarms).
   - 3–4 **Stress / Failure** scenarios tailored to the system's risks (e.g., mid-period surge, quiet start → late crunch, slow drift/lag, severe runaway that trips safety guards).
5. **Dual-Unit Clarity:** When a system tracks two related metrics in different units (e.g., estimated internal cost vs. billed external cost, or queued vs. processed work), plot **both** series on the chart and label which threshold watches which line.
6. **Progressive Disclosure for Assumptions:** Put a concise visible badge (**"Illustrative scenario, not production data"**) near the simulator header, and place detailed modeling assumptions inside a collapsible `<details>` block so caveats do not bury the Play button.

## 3. Naming & Language Clarity

Readers stumble most on overloaded words. Audit every chart title, badge, and button:
- **Avoid ambiguous time/unit labels:** If a policy sets a *monthly* limit that is recalculated *daily*, label the chart **"Monthly cap by day"**, never **"Daily Cap"**.
- **Distinguish soft controls from hard cutoffs:** Never label a preset **"Zero Stops"** if soft limits or guard pauses still occur; label it **"0 Hard Stops"** and explain the difference in plain English.
- **Show derived arithmetic, not magic numbers:** If Step 1 starts at a computed value, show the 2–3 line calculation in the Step Inspector so readers never mistake a derived example for a hardcoded constant.

## 4. Layout, Accessibility & Visual Polish

Verify these before considering the UI done:
- **Sticky Navigation Offset:** Match section `scroll-margin-top` to the actual rendered height of the sticky header (especially when nav links wrap on narrower screens) so `#anchor` links never cover section headings or instructions.
- **Accessible Controls:**
  - Every `<input type="range">` has an associated `<label for="...">`.
  - Scenario and preset buttons expose `aria-pressed="true|false"`.
  - Clickable timeline/event rows are `<button>` elements (never `<div onclick>`) with accessible names (e.g., `"Day 25: Guard stop — cap updates paused"`).
- **Contrast (WCAG AA):** Check links on dark hero headers and colored status badges (`WARN`, `NORMAL`, `STOP`, `GUARD`) — all text must meet `>= 4.5:1` contrast.
- **Formula & Code Blocks:** Use `white-space: pre-wrap` or separate block `<div>` lines inside dark formula boxes so multi-line equations never collapse onto one line.
- **Responsive Diagrams:** Avoid wide horizontal scroll traps on narrow viewports where a vertical stack communicates the same architecture cleanly.
