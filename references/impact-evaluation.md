# Impact evaluation designs

Companion to `references/evaluation.md`, which covers the OECD-DAC criteria and the choice between
attribution and contribution strategies. This file covers counterfactual designs in depth. For
sample size and power calculation, see the `epi-research-methods` skill.

## The identification problem

Impact is the difference between the outcome with the intervention and the outcome that would have
occurred without it. The second quantity is never observed. Every design below is a strategy for
constructing a credible stand-in for it — a **counterfactual**.

Two comparisons that look reasonable and are almost always wrong:

- **Before versus after** (a single group, pre and post). Attributes to the programme every change
  that would have happened anyway — secular trends, seasonality, other programmes, economic shocks.
  In a setting where the indicator was already improving, this manufactures an effect.
- **Participants versus non-participants** (no design). People who enrol differ systematically from
  those who do not, in motivation, access, need, and information. This is **selection bias**, and its
  direction is usually unknowable. It can hide a real effect as easily as invent one.

The design question is always: *what determined who got the intervention?* The answer dictates which
method is available. You do not choose a method from preference; you read it off the assignment rule.

## Choosing a design from the assignment rule

| How was the intervention assigned? | Design | Identifying assumption |
|---|---|---|
| Randomly, by you | **Randomised assignment** | Randomisation succeeded; no differential attrition or spillover |
| Randomly, in order of rollout | **Randomised phase-in** | Later groups are valid controls for earlier ones while still untreated |
| Offered randomly, take-up voluntary | **Randomised promotion / encouragement** | Encouragement affects outcome only via take-up |
| By a threshold on a continuous score | **Regression discontinuity** | Units just above and below the cut-off are comparable; no manipulation of the score |
| To some areas/groups at a known time | **Difference-in-differences** | Parallel trends: treated and comparison would have moved together absent the intervention |
| Non-randomly, on observable characteristics | **Matching / propensity scores** | No unobserved confounding, conditional on observables |
| One treated unit, many untreated | **Synthetic control** | A weighted combination of controls reproduces the treated unit's pre-period path |
| Non-randomly, but with a plausible instrument | **Instrumental variables** | Instrument affects take-up, is unrelated to the outcome except through take-up |
| Cannot construct any counterfactual | **Not an impact evaluation** — use contribution analysis, process tracing, or outcome harvesting |

If the honest answer to the assignment question is "the programme went where staff judged it was most
needed", you do not have a counterfactual design available, and no amount of statistical adjustment
creates one. Say so, and move to a contribution strategy. This is the single most useful piece of
advice in this file.

## Randomised assignment

The benchmark, because randomisation makes treatment status independent of everything else — observed
and unobserved.

**Variants worth knowing:**

- **Individual randomisation** — highest power for a given sample, but vulnerable to spillover between
  treated and control individuals in the same community.
- **Cluster randomisation** — randomise villages, facilities, or schools. Necessary when the
  intervention operates at group level or spillover is likely. Costs power: the design effect is
  `1 + (m − 1)ρ`, where `m` is cluster size and `ρ` the intracluster correlation. Ignoring clustering
  in analysis produces standard errors that are far too small and false positives.
- **Randomised phase-in** — everyone eventually receives it; the order is randomised. Politically far
  easier than exclusion, and often the only feasible design for a government programme. Constrains
  you to short-run effects.
- **Randomised promotion / encouragement design** — the intervention is open to all, but outreach is
  randomised. Estimates the effect on those induced to take up (a local average treatment effect).
- **Stepped-wedge** — clusters cross over from control to treatment in randomised sequence. Common in
  health systems research; requires care with time effects.

**Estimands.** Distinguish clearly, and say which you are reporting:

- **Intention to treat (ITT)** — effect of being assigned, regardless of compliance. This is the
  policy-relevant quantity for a programme that will also face imperfect uptake.
- **Treatment on the treated (TOT) / complier average causal effect** — effect among those who
  actually took up, recovered by instrumenting take-up with assignment. Larger than ITT, and often
  what implementers want to quote. Be explicit that it does not describe what would happen at scale.

**Threats.** Differential attrition (if drop-out relates to treatment, randomisation is broken —
report attrition by arm and bound the bias); spillovers to control units (biases the effect toward
zero); Hawthorne and John Henry effects; and contamination where control units obtain the
intervention elsewhere.

**Always report a baseline balance table.** Not as proof randomisation worked — with many covariates
some imbalance is expected — but so readers can judge it themselves.

## Regression discontinuity

Where eligibility is set by a cut-off on a continuous index — a poverty score, a test mark, an age
threshold, a facility catchment size — units just either side of the threshold are near-identical
except for treatment.

Requirements:

- The assignment score must be continuous and the rule actually enforced.
- **No manipulation** of the score around the cut-off. Test by examining the density of the score for
  bunching just on the eligible side.
- Enough observations near the threshold. This is the binding constraint in practice.
- Show the outcome plotted against the score. If the discontinuity is not visible in the raw plot, be
  sceptical of a regression that finds one.

**Fuzzy RDD** applies where crossing the threshold changes the *probability* of treatment rather than
determining it. Estimated by instrumenting treatment with threshold-crossing.

Strong internal validity, weak external validity: the estimate applies to units near the cut-off, and
says nothing about effects far from it. State this explicitly — it is routinely over-generalised.

## Difference-in-differences

Compares the change over time in a treated group with the change in a comparison group, differencing
out both time-invariant group differences and common time trends.

**The identifying assumption is parallel trends**, and it is an assumption about the counterfactual,
so it cannot be proved. What you can do:

- Show **multiple pre-periods**. Parallel pre-trends are supporting evidence, not proof, but diverging
  pre-trends are close to disproof.
- Run an **event-study** specification with period-by-period effects relative to treatment, to see
  whether anything moves before treatment begins.
- Consider whether anything *else* changed for the treated group at the same time. A programme rolled
  out alongside a policy change confounds the two permanently.

**Staggered adoption needs care.** Where units are treated at different times, the conventional
two-way fixed-effects estimator can be badly biased — it makes comparisons using already-treated
units as controls, and with heterogeneous effects over time the weights can even be negative. Use a
modern estimator designed for staggered timing rather than a single fixed-effects regression, and say
which you used.

**Inference.** With few treated clusters, cluster-robust standard errors are unreliable. Consider
randomisation inference or wild cluster bootstrap, and report the number of treated clusters
prominently — it is the real determinant of precision.

Triple differences (DDD) adds a third dimension — for example an untargeted subgroup within treated
areas — and can help where parallel trends is doubtful in two dimensions.

## Matching and propensity scores

Constructs a comparison group by pairing treated units with untreated units similar on observed
characteristics.

**The assumption is strong and untestable:** selection into treatment is driven entirely by variables
you observe and include. Wherever motivation, information, or unrecorded need drove participation,
matching cannot fix it. It balances what you measured, and is silent on what you did not.

Practical requirements:

- **Common support / overlap** — check the propensity score distributions of both groups actually
  overlap, and report how many treated units are dropped for lack of a match.
- **Balance after matching** — report standardised mean differences before and after, not just
  p-values, which are sensitive to sample size.
- Use baseline covariates measured *before* treatment. Matching on post-treatment variables
  introduces bias rather than removing it.

Matching is strongest when **combined with difference-in-differences** — match on baseline
characteristics, then difference over time. This removes both observed differences and
time-invariant unobserved differences, and is often the best available design for a programme that
was not randomised.

Treat matching alone as the weakest of the counterfactual designs. Where it is all that is available,
report it with explicit caveats and, ideally, a sensitivity analysis showing how large an unobserved
confounder would have to be to overturn the result.

## Synthetic control

For a single treated unit — one county, one region, one national policy — with many untreated units
and a long pre-period. Constructs a weighted combination of comparison units that tracks the treated
unit's pre-treatment outcome path, then projects it forward.

Requires a substantial pre-period and comparison units whose weighted path genuinely reproduces the
treated one. Inference relies on placebo tests: apply the method to untreated units and check the
treated unit's estimate is unusual. Well suited to policy evaluation at county or national level.

## Instrumental variables

Where an instrument shifts the probability of take-up but has no direct path to the outcome. Common
instruments include distance to a facility, randomised outreach, and eligibility rules.

The exclusion restriction — the instrument affects the outcome *only* through treatment — is an
argument, not a test. Make the argument explicitly and address the obvious violations. Weak
instruments produce badly biased estimates; report the first-stage strength.

IV recovers a local effect for those whose take-up responded to the instrument, not an average for
everyone. Say who that is.

## Threats that apply to all designs

| Threat | Consequence | Mitigation |
|---|---|---|
| Differential attrition | Breaks the comparison | Track and report by arm; bound the effect |
| Spillover / contamination | Usually attenuates the estimate | Buffer zones; measure spillover as an outcome |
| Non-compliance | ITT and TOT diverge | Report both; pre-specify which is primary |
| Outcome measurement error | Attenuates; if differential, biases either way | Same instrument and enumerator protocol in both arms |
| Multiple outcomes | False positives | Pre-specify a primary outcome; adjust for multiplicity |
| Underpowered design | Inconclusive, often misread as "no effect" | Compute the minimum detectable effect *before* fielding |
| Short follow-up | Misses effects that take time, or catches only novelty | Match follow-up to the ToC's expected timeline |

**"No statistically significant effect" is not "no effect."** Always report the confidence interval
and the minimum detectable effect. An underpowered null result rules out very little, and reporting
it as a failed programme is a serious error.

## Pre-analysis and transparency

- **Pre-register** the design and analysis plan, and pre-specify the primary outcome, subgroups, and
  estimator. This is what makes a null result credible.
- Distinguish **pre-specified** from **exploratory** analysis in reporting. Exploratory findings are
  hypotheses, not results.
- Plan and report **heterogeneity** by the axes of exclusion that matter to the programme — this is
  where OECD-DAC's "differential results across groups" is satisfied.
- Report **cost** alongside effect. A cost-effectiveness ratio is what allows comparison against
  alternatives, and is usually the number a decision-maker actually needs.

## When an impact evaluation is the wrong choice

Do not commission one where:

- The intervention is still changing shape — evaluate a stable intervention, or use developmental
  evaluation.
- The ToC's central claim is contribution to a system-level change with no counterfactual.
- The sample cannot support detection of a plausible effect size.
- The decision it would inform has already been made, or will be made before results arrive.
- Basic implementation questions are unanswered. If you do not yet know whether the intervention was
  delivered, you need process evaluation and monitoring data first. Impact-evaluating an
  unimplemented programme measures nothing and is a well-documented way to waste money.

Pair impact evaluation with **process evaluation**. Without it, a null result cannot distinguish "the
theory is wrong" from "the intervention was never delivered as designed" — two findings with opposite
implications.

## Source

Primarily Gertler, P., Martinez, S., Premand, P., Rawlings, L., and Vermeersch, C. (2016), *Impact
Evaluation in Practice*, 2nd edition, World Bank (CC BY 3.0 IGO) — chapters on randomised assignment,
instrumental variables, regression discontinuity, difference-in-differences, and matching. Freely
available: https://openknowledge.worldbank.org/entities/publication/impact-evaluation-in-practice

Guidance on staggered-adoption estimators, clustered inference, and sensitivity analysis reflects
subsequent methodological literature; verify current best practice before finalising an analysis plan.
