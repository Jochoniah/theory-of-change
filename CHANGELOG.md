# Changelog

All notable changes to this skill are documented here.

Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning is [semantic](https://semver.org/), applied to the skill's guidance rather than to code:

- **Major** — a change in the skill's method or stance that would alter output on the same prompt
- **Minor** — new reference material, templates, or donor coverage
- **Patch** — corrections, donor verification refreshes, citation fixes

## [1.1.0] — 2026-07-31

Evaluation depth, results-based management, outcome-based financing, and diagramming.

### Added

- `references/impact-evaluation.md` — counterfactual designs in depth. The identification problem and
  why before/after and participants/non-participants both fail; a table mapping the **assignment rule**
  to the available design; randomised assignment and its variants (cluster, phase-in, encouragement,
  stepped-wedge) with the ITT/TOT distinction; regression discontinuity; difference-in-differences
  including parallel-trends testing and the staggered-adoption bias problem; matching and its untestable
  assumption; synthetic control; instrumental variables; a table of threats applying to all designs;
  pre-analysis and transparency practice; and when an impact evaluation is the wrong choice.
- `references/outcome-harvesting.md` — the six steps of outcome harvesting, the change agent / social
  actor / harvest user / harvester vocabulary, the three conditions for use, the outcome description
  structure (outcome / significance / contribution), and the method's own documented limitations. Plus a
  comparison table covering Most Significant Change, contribution analysis, process tracing, and outcome
  mapping, with guidance on choosing between them.
- `references/results-based-management.md` — the ten-step results-based M&E system model, with the
  framing that building one is first and foremost a political activity with technical dimensions. Guidance
  on applying it at programme rather than system scale, and a diagnostic table mapping symptoms of a
  failing M&E system to the step where the root cause sits.
- `references/outcome-based-financing.md` — the family of mechanisms (PBF, results-based aid, SIBs, DIBs,
  outcomes funds, advance market commitments, disbursement-linked indicators); the impact bond mechanism
  and its five partner roles; what the evidence actually supports and what it does not; documented risks;
  a table of perverse incentives (cherry-picking, parking, denominator management, gaming, displacement,
  falsification) with design responses; and M&E design implications where the indicator definition is the
  contract.
- `references/diagramming.md` — ToC diagram conventions: format choice across Mermaid, Excalidraw, SVG and
  published artifacts; direction and level bands; the accountability-boundary annotation; swimlanes for
  plural pathways; encoding assumption confidence in line style; colour and accessibility rules including
  greyscale testing; complexity limits; visual failure modes; and a worked pattern.

### Changed

- `SKILL.md` — trigger description extended to cover impact evaluation, specific counterfactual designs,
  outcome harvesting, contribution analysis, results-based management, and outcome-based financing.
  "Choosing what to build" table extended with five new rows. Evaluation section now directs the design
  choice off the assignment rule and names two recurring errors: reading an underpowered null as "no
  effect", and impact-evaluating an intervention before confirming it was delivered. Diagram section
  rewritten to point at the new conventions file.
- `references/sources.md` — new section covering the impact evaluation, outcome harvesting, RBM, and
  outcome-based financing sources, marking which were consulted directly.
- `LICENSE` — copyright owner filled in the Apache appendix.

## [1.0.0] — 2026-07-31

First release.

### Added

- `SKILL.md` — the core workflow: build a theory of change, derive a logframe, specify indicators,
  design an evaluation. Includes the four-commitment stance, a 12-point quality bar, and guidance on
  interacting with the user.
- `references/toc-elements.md` — the five minimum ToC elements per Vogel (2012); the four-way
  assumption taxonomy (causal / implementation / contextual / values); the evidence-strength ×
  consequence-if-wrong matrix; quality criteria for process and product; seven failure modes.
- `references/logframe.md` — the results chain and the accountability boundary between outputs and
  outcomes; logframe structure; the vertical and horizontal logic tests; result-statement hygiene; a
  ten-step protocol for reviewing someone else's logframe.
- `references/indicators.md` — the full indicator reference sheet specification; numerator and
  denominator discipline with a worked ANC example; denominator-management risk; disaggregation
  defaults; nine indicator pathologies; a thirteen-section M&E plan structure.
- `references/evaluation.md` — the six OECD-DAC criteria with headline questions; both Principles for
  Use; the equity and environment lenses added in 2019; attribution versus contribution designs;
  evaluability criteria.
- `references/donor-formats.md` — terminology crosswalk plus current conventions for FCDO, EU/DG
  INTPA, Global Fund GC8, Gavi, UN agencies, the World Bank, national HMIS alignment, and
  multi-donor programmes. Verified July 2026.
- `references/sources.md` — citations, separated into sources consulted directly and further reading,
  with an explicit note on attribution discipline.
- `assets/toc-template.md` — nine-section ToC template including a falsification section and an
  assumption register.
- `assets/logframe-template.md` — logframe matrix with the vertical and horizontal logic checklists
  built in.
- `assets/indicator-reference-sheet.md` — per-indicator specification sheet with a change log for
  tracking definitional drift.

### Notes on sourcing

Grounded in two primary sources read directly rather than recalled: Vogel (2012), *Review of the use
of 'Theory of Change' in international development* (DFID), and the OECD-DAC revised evaluation
criteria (2019) with associated OECD guidance. Donor frameworks were verified against current
published guidance in July 2026 — including that USAID no longer exists as an independent agency
following its absorption into the US Department of State on 1 July 2025, and that the Global Fund is
on Grant Cycle 8 with a Modular Framework Handbook for 2026–2028.

Frameworks presented as practical syntheses — the assumption taxonomy, the rating matrix, the
checklists, the pathology tables — are deliberately not attributed to sources that do not support
them. See the note at the end of `references/sources.md`.
