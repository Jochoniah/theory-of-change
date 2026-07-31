---
name: theory-of-change
description: Build and critique theories of change, logframes, results frameworks, M&E plans, indicator reference sheets, evaluation and impact evaluation designs. Use when the user mentions theory of change, ToC, logframe, logical framework, results framework, results chain, logic model, M&E plan, MEAL, MERL, results-based management, indicator definition, means of verification, baseline/endline, evaluation questions, evaluability, OECD-DAC criteria, attribution vs contribution, impact evaluation, counterfactual, randomised trial or RCT design, difference-in-differences, regression discontinuity, propensity score matching, outcome harvesting, contribution analysis, most significant change, results-based or outcome-based financing, social or development impact bonds, payment by results, or donor reporting frameworks (USAID, FCDO, Global Fund, Gavi, EU, UN, World Bank). Also use when reviewing a proposal's results section, converting a narrative programme description into a structured framework, or drawing a theory of change diagram.
---

# Theory of Change, Logframes, and M&E Design

Turn programme intent into a defensible causal argument, then into a measurement system that can
detect whether the argument is holding.

## Core stance

Four commitments that separate a useful framework from a compliance artefact:

1. **The theory comes first.** A logframe, results framework, and M&E plan are three *formats* for
   the same underlying causal argument. Never start by filling a matrix — derive the matrix from a
   causal chain you can defend.
2. **Assumptions are the product, not the appendix.** The Vogel review found that the quality of a
   ToC "rests on 'making assumptions explicit'". A ToC with an unexamined causal step is
   decoration. Surface an assumption per causal *arrow*, not one generic list at the end.
3. **Plural pathways, not one arrow.** Good practice is to identify several relevant pathways to
   impact "rather than a single pathway, with acknowledgement of the non-linearity and emergent
   nature of these" (Vogel 2012).
4. **A ToC is a living organising framework, not a prediction.** Treat diagrams as "subjective
   interpretations of the change process", to be revisited at defined points in the programme
   cycle — not rigid prescriptions.

Corollary: if the user asks you to "just fill in the logframe", do it — but surface the causal gaps
you had to invent to complete it. Silently inventing a causal step is the failure mode that makes
these documents useless later.

## Choosing what to build

| User needs | Build | Reference |
|---|---|---|
| Why we believe this will work | Theory of change (diagram + narrative) | `references/toc-elements.md` |
| Donor-facing accountability matrix | Logframe / logical framework | `references/logframe.md` |
| Outcome hierarchy without the matrix | Results framework | `references/logframe.md` |
| What we measure, how, how often, by whom | M&E plan + indicator reference sheets | `references/indicators.md` |
| Judging merit or worth of an intervention | Evaluation design + questions | `references/evaluation.md` |
| How much of the change was ours | Impact evaluation / counterfactual design | `references/impact-evaluation.md` |
| What changed, where the pathway was unpredictable | Outcome harvesting or contribution analysis | `references/outcome-harvesting.md` |
| An organisation- or portfolio-wide M&E system | Results-based M&E system (ten-step model) | `references/results-based-management.md` |
| Paying for verified results | Outcome-based financing design + verification | `references/outcome-based-financing.md` |
| A diagram of the theory | Mermaid, Excalidraw, SVG, or artifact | `references/diagramming.md` |
| Donor-specific format compliance | Mapped template | `references/donor-formats.md` |

Read the relevant reference file before producing the artefact. Do not reconstruct these
conventions from memory — the terminology is donor-specific and getting it wrong is visible.

## Workflow: building a theory of change

Follow this sequence. It is deliberately backwards from how people usually write proposals.

### 1. Establish the problem and context first

Before any causal claim, pin down: the current state of the problem (with a number and a source),
who is affected and how they are differentiated, what else is already operating in this space, and
which social, political, and environmental conditions bear on change.

Ask for baseline data. If none exists, say so explicitly and mark it `[BASELINE UNKNOWN]` in the
output rather than inserting a plausible figure. Where the user has data infrastructure available
(DHIS2, CHT, DHS, Data Commons, World Bank), name the specific source that would settle the number.

### 2. Define the long-term change — and for whose benefit

State the destination as a *changed state of the world*, not as delivery. "Reduced under-five
mortality in X county" is a destination; "5,000 CHWs trained" is delivery. Always name the
population that ultimately benefits — Vogel's framing is "long-term change ... and for whose
ultimate benefit."

### 3. Work backwards to the preconditions

From the long-term change, ask repeatedly: *what must be true immediately before this, for this to
occur?* Continue until you reach conditions your intervention can plausibly influence. This is
backwards mapping, and it is the step most often skipped.

Stop when you hit something you control. That boundary is where your outputs sit; everything above
it is outcome and impact, which you contribute to but do not control.

### 4. Interrogate every arrow

For each causal link, force out four things — the assumption taxonomy is in
`references/toc-elements.md`:

- **Causal assumption** — the mechanism. *Why* would A produce B? Name the behavioural, clinical,
  economic, or political mechanism.
- **Implementation assumption** — what must go right in delivery for A to exist at the intended
  quality and scale.
- **Contextual assumption** — what must hold in the environment, outside your control.
- **Values assumption** — whose definition of "better" is embedded here, and who was not consulted
  in setting it.

Then rate each assumption on **evidence strength** (strong / moderate / weak / untested) and
**consequence if wrong** (fatal / degrading / minor). An assumption that is *weak and fatal* is the
programme's central risk, and it belongs in the M&E plan as a monitored question, not buried in a
risk register.

### 5. Cross-check against evidence

Vogel is explicit that critical thinking should be "cross-checked with evidence from research
(qualitative and quantitative)". Where the user has literature tools available, use them: search
for whether the causal mechanism is empirically supported, and report contradicting evidence rather
than confirming evidence only. State plainly when a step rests on no evidence.

### 6. Produce both diagram and narrative

Vogel lists "diagram and narrative summary" as a required element — the diagram alone is not a ToC,
because the diagram cannot carry the assumptions. Produce:

- a **diagram** showing pathways, with assumptions annotated on arrows (see "Rendering" below), and
- a **narrative** of roughly 1–2 pages: the causal argument in prose, the assumptions with their
  evidence ratings, the pathways you rejected and why, and what would falsify the theory.

The "what would falsify this" paragraph is the highest-value part and is almost always missing.
Include it.

### 7. Set review points

State when the ToC will be revisited and what would trigger an off-cycle revision. Without this,
step 4's assumptions are never tested.

## Workflow: deriving a logframe from a ToC

Only after the ToC exists. The mapping is mechanical, which is the point — see
`references/logframe.md` for the full hierarchy, the vertical/horizontal logic tests, and donor
naming variants.

In short: impact ← the long-term change; outcomes ← preconditions you influence but do not control;
outputs ← what you deliver and are accountable for; activities ← what you do. The assumptions
column carries the *contextual* assumptions from step 4 — that column is why the logframe exists,
and it is the one people leave blank.

Apply the two logic tests before showing the user anything:

- **Vertical logic:** activity + assumption → output + assumption → outcome + assumption → impact.
  Read it upwards as a sentence. If it does not read as a coherent argument, the framework is wrong,
  not the wording.
- **Horizontal logic:** every result has an indicator, every indicator has a means of verification,
  and every means of verification is a data source that actually exists and someone is resourced to
  collect.

Flag any indicator whose means of verification is a survey nobody has budgeted for. This is the most
common defect in submitted logframes.

## Workflow: indicators

Every indicator gets a reference sheet — not just a name in a matrix. A bare indicator name is
ambiguous and will be computed three different ways by three different people.
See `references/indicators.md` for the full specification, the numerator/denominator discipline,
disaggregation defaults, and the common pathologies.

Minimum viable specification: definition, numerator, denominator, unit, disaggregation, data source,
collection method, frequency, responsible person, baseline, target, and the interpretation caveat.

Two rules worth stating up front:

- **Always specify the denominator explicitly.** "Number of women reached" is not interpretable.
  Most disputes about programme performance are denominator disputes.
- **Disaggregate by default** on sex and age, plus the axes of exclusion relevant to the programme
  (disability, geography, wealth quintile, displacement status). OECD-DAC's 2019 revision added
  "differential results across groups" to effectiveness precisely because aggregate results conceal
  who was missed.

## Workflow: evaluation design

Use the six OECD-DAC criteria as lenses — relevance, coherence, effectiveness, efficiency, impact,
sustainability — with their headline questions and the two principles for their use. Full
definitions, equity and environment lenses, and guidance on attribution versus contribution are in
`references/evaluation.md`.

Apply the OECD's own caution: the criteria "should not be applied mechanistically" and their use
"depends on the purpose of the evaluation." Do not generate six sections of equal length by reflex.
Weight them to the decision the evaluation must inform, and say which you are de-emphasising.

Match the design to the causal question. If the ToC's central claim is contribution to a
system-level change with no counterfactual available, a difference-in-differences design is the
wrong answer; contribution analysis or process tracing is the right one. Do not default to
attribution designs when attribution is not the question.

**Read the design off the assignment rule, not off preference.** What determined who received the
intervention dictates which counterfactual method is available — the full mapping is in
`references/impact-evaluation.md`. If the honest answer is "it went where staff judged it was most
needed", no counterfactual design exists and no statistical adjustment creates one; move to
`references/outcome-harvesting.md`.

Two errors worth naming because they recur:

- Treating **"no statistically significant effect"** as "no effect". Always report the confidence
  interval and the minimum detectable effect; an underpowered null rules out very little.
- Commissioning an impact evaluation before knowing whether the intervention was **delivered**. Pair
  it with process evaluation, or a null result cannot distinguish a wrong theory from an
  undelivered one.

For sample size and power calculation, defer to the `epi-research-methods` skill if available.

## Rendering diagrams

Vogel requires diagram *and* narrative — the diagram cannot carry the assumptions, so it is never
sufficient alone. Full conventions, including the accountability-boundary annotation, swimlanes for
plural pathways, encoding evidence strength in line style, and accessibility rules, are in
`references/diagramming.md`.

Default to Mermaid inside the deliverable — it survives version control and renders in most viewers:

```
flowchart BT
    A[Activity] --> O1[Output]
    O1 -->|A1| OC1[Outcome]
    OC1 -.->|"A2 untested"| I[Impact]
```

Annotate arrows with assumption IDs keyed to the narrative's assumption table, and vary line style by
evidence strength — dashed for weak, dotted for untested. Do not draw uniformly confident arrows over
a thin evidence base. For a workshop artefact an Excalidraw canvas is better than a polished diagram,
because a sketch invites challenge and a clean render suppresses it; for a shareable page use a
published artifact. Ask which is wanted before building one.

## Quality bar before returning work

Check the output against these. Each corresponds to a real, common defect:

- [ ] Long-term change is a changed state, not a delivery count
- [ ] The beneficiary population is named
- [ ] Every causal arrow has at least one stated assumption
- [ ] Assumptions are rated for evidence strength and consequence if wrong
- [ ] At least one alternative pathway was considered and its rejection explained
- [ ] Baseline values are present or explicitly marked unknown — never invented
- [ ] Every indicator has an explicit denominator and a real data source
- [ ] No means of verification depends on unbudgeted data collection
- [ ] Disaggregation is specified, not implied
- [ ] A falsification paragraph exists: what would show this theory is wrong
- [ ] Review points and revision triggers are stated
- [ ] Terminology matches the target donor's conventions

## Working with the user

Ask before building, but ask narrowly — one round of questions, not an interrogation:

1. Which donor or format, if any? (Determines vocabulary — see `references/donor-formats.md`)
2. What decision does this need to support: securing funding, managing delivery, or judging worth?
3. Is there an existing ToC, logframe, or proposal to work from?
4. What baseline data exists, and where does it live?

If the user does not answer, proceed with a donor-neutral structure, state that assumption at the
top of the output, and flag the specific places where donor conventions would change the wording.
Delivering a complete draft under a stated assumption beats withholding one pending answers.

Two habits worth keeping:

- **Do not inflate the causal chain to please a funder.** If a 12-month project cannot plausibly
  move a mortality indicator, say so and propose the outcome it *can* move. Overclaiming is
  discovered at evaluation, when it is expensive.
- **Preserve the user's own language for their context.** They know their operating environment.
  Restructure their causal logic; do not overwrite their contextual description with generic
  development prose.

## Sources

Grounded in: Vogel, I. (2012) *Review of the use of 'Theory of Change' in international
development*, DFID; OECD-DAC (2019) *Better Criteria for Better Evaluation: Revised Evaluation
Criteria Definitions and Principles for Use* and the OECD evaluation criteria guidance (2021);
Davies, R. and Rogers, P. as cited in Vogel (2012). Donor format details are cited in
`references/donor-formats.md`. Full citations in `references/sources.md`.
