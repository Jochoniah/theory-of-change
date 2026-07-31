# Indicators and M&E plans

## The indicator reference sheet

An indicator name in a matrix is not an indicator. Without a reference sheet, the same name is
computed differently by different people in different quarters, and the resulting trend is an
artefact of definitional drift rather than programme performance. This is the most common cause of
uninterpretable M&E data.

Every indicator gets these fields:

| Field | Content |
|---|---|
| **Code** | Stable identifier, e.g. `OP1.2`. Never reuse or renumber |
| **Name** | Short, no target embedded |
| **Definition** | Precise prose: what exactly is counted, and what is excluded |
| **Type** | Input / process / output / outcome / impact |
| **Unit** | Number, percentage, rate, ratio, proportion, score, index |
| **Numerator** | Exact counting rule, with inclusion and exclusion criteria |
| **Denominator** | Exact population or event set. Mandatory for any rate or proportion |
| **Calculation** | The formula, including any multiplier (×100, per 1,000, per 100,000) |
| **Disaggregation** | Every required axis |
| **Data source** | The specific register, form, survey, or system |
| **Collection method** | Routine extract, survey, audit, observation, qualitative |
| **Frequency** | Monthly, quarterly, annually, baseline/endline only |
| **Responsible** | Named role for collection, and for verification |
| **Baseline** | Value, date, and source — or `UNKNOWN` |
| **Target** | Value, date, and the basis for believing it achievable |
| **Reporting level** | Where it aggregates to |
| **Interpretation caveats** | Known biases, what would make it misleading |
| **Data quality checks** | How completeness and accuracy are verified |

The **interpretation caveats** field is the one most often omitted and most often needed. It is where
you record that a rise in reported cases may reflect improved detection rather than worsening
incidence — the sort of thing that gets forgotten within a year of the person who knew it leaving.

## Numerator and denominator discipline

The denominator determines what the indicator means. Specify it explicitly, always.

Standard structure: the **numerator** is the subset of the denominator for whom the action, service,
or outcome occurred. The **denominator** is the defined population or event set to which the measure
applies.

Both need inclusion and exclusion criteria. Ambiguity in either produces incomparable data across
sites and periods.

Worked example of why it matters — "proportion of pregnant women receiving four ANC visits":

| Denominator choice | What it actually measures |
|---|---|
| Women who attended at least one ANC visit | Retention within the service |
| Expected pregnancies from population projection | Population coverage, including women never reached |
| Women registered by CHWs | Coverage of the CHW-registered subset only |

These give materially different values from the same numerator and support different conclusions. A
programme can show improvement on the first while coverage falls on the second. Choose deliberately,
state the choice, and never switch mid-programme without renaming the indicator.

**Denominator sources and their traps.** Population projections drift from census baselines and are
often the weakest link in a coverage indicator; catchment-population estimates for facilities are
frequently outdated or overlapping; and service-based denominators silently exclude everyone who
never presented. Record which you used and its vintage.

**Denominator management.** Where performance is judged on a proportion, there is an incentive to
narrow the denominator through exclusions rather than improve the numerator. If exclusion criteria
are broad or discretionary, note the risk and specify a check — for example, monitoring the
exclusion count as its own indicator.

## Indicator quality criteria

SMART is the familiar screen — specific, measurable, achievable, relevant, time-bound — but it is
about *targets* as much as indicators, and it misses several failure modes. Add:

- **Valid** — measures the construct it claims to. Training attendance does not measure competence.
- **Reliable** — same value from the same situation regardless of who measures.
- **Sensitive** — can actually move within the programme's timeframe and scale.
- **Feasible** — collectable at acceptable cost and burden.
- **Comparable** — aligns with national or international definitions where they exist, so the value
  can be benchmarked.
- **Non-perverse** — consider what behaviour maximising it would produce. If maximising the indicator
  could harm the objective, redesign it or pair it with a counterbalancing indicator.

The non-perversity check deserves real attention. Any indicator attached to consequences will be
optimised, sometimes at the expense of the outcome it proxies.

**Align with national definitions.** For health programming, use the national HMIS definition where
one exists, even if you would have defined it differently. Diverging creates a parallel measurement
system, undermines coherence, and produces numbers the ministry will not accept. If the national
definition is genuinely inadequate, report both and label them distinctly.

## Disaggregation

Disaggregate by default on **sex** and **age**, and add the axes of exclusion relevant to the
programme: disability, geography or administrative unit, wealth quintile, education, displacement or
migration status, and the locally salient marginalised categories.

The mandate for this is not stylistic. The OECD-DAC 2019 revision added "differential results across
groups" to the definition of effectiveness specifically to force investigation of exclusion and
power dynamics. An aggregate-only result does not meet the current standard.

Specification requirements:

- Use **age bands that match** the national HMIS and the relevant donor, so data can be pooled. Do
  not invent bands.
- Confirm whether disaggregates must **sum to the total**, or whether the total is collected
  independently. Some donor systems auto-sum age and sex disaggregates to derive the total, in which
  case entering both creates double-counting.
- Decide in advance how **unknown or refused** categories are handled, and report them rather than
  dropping them.
- Check that disaggregation does not create cells so small they risk re-identification, especially
  for stigmatised conditions.

## Common indicator pathologies

| Pathology | Example | Fix |
|---|---|---|
| No denominator | "Number of women reached" | Define the population; convert to a proportion or state the denominator alongside |
| Double-counted individuals | Attendances reported as people | State whether the unit is unique individuals or contacts |
| Activity proxying for outcome | "Number trained" standing in for capacity | Add a competence or practice measure |
| Unmeasurable within timeframe | Mortality indicator on an 18-month project | Move to a nearer-term outcome; state the longer chain as contribution |
| Definitional drift | Same name, changed rule, broken trend | Freeze definitions; version any change and rename the indicator |
| Aggregation-only | No disaggregation | Specify axes at design, not at reporting |
| Unfunded verification | Endline survey with no budget line | Change the source or budget the collection |
| Composite index with hidden weights | "Health system strengthening score" | Publish components and weights, or drop it |
| Milestone masquerading as indicator | "Strategy developed" | Fine as a milestone; do not present as an outcome measure |

## The M&E plan

The plan adds cadence, responsibility, and use to the indicator set. Sections:

1. **Purpose and scope** — what the system is for, and which decisions it feeds.
2. **The theory of change** — reproduced, because the plan measures the theory.
3. **Indicator matrix** — with reference sheets appended in full.
4. **Baseline strategy** — what exists, what must be collected, when, by whom.
5. **Data flow** — from point of collection to decision. Name each system and hand-off, including
   where routine systems (for example DHIS2, or a community health platform) hold the data and how
   extraction happens.
6. **Data quality assurance** — verification method, frequency, and who acts on discrepancies.
7. **Analysis plan** — which comparisons will be made, and against what standard. Decide this before
   data collection, not after.
8. **Reporting and use** — products, audiences, cadence, and the specific forum where findings meet
   decisions. If no such forum exists, the plan will not change anything.
9. **Learning questions** — carried directly from the weak-and-fatal assumptions in the ToC.
10. **Evaluation provisions** — timing, type, and independence arrangements.
11. **Roles and capacity** — who does what, and what training or system support they need.
12. **Budget** — as a percentage of programme cost, with the collection activities costed.
13. **Ethics and data protection** — consent, storage, minimisation, re-identification risk, and any
    applicable national data protection law.

Section 8 is the one that determines whether the plan matters. An M&E system with no decision forum
generates reports, not learning. Ask explicitly: which meeting, how often, who attends, what
decisions are in scope.

Section 9 is what distinguishes an M&E plan from a reporting plan. Routine indicators tell you
whether outputs are on track; the learning questions tell you whether the theory is holding.

## Data quality dimensions

Standard set used across most donor data quality assessments: **validity**, **reliability**,
**precision**, **integrity**, **timeliness**, and **completeness**. For routine systems, run
periodic verification comparing source documents to reported aggregates, and calculate a
verification factor. Persistent over-reporting is usually a systems or incentive problem, not a
training problem — diagnose before recommending more training.

## Qualitative data

Not every important change is countable. Where the ToC includes shifts in norms, agency,
relationships, or institutional behaviour, specify qualitative methods with the same rigour as
quantitative ones: sampling logic, instrument, analysis approach, and how findings will be
triangulated. Approaches such as Most Significant Change also surface unanticipated outcomes, which
indicator systems are structurally blind to.

State how qualitative and quantitative strands integrate at analysis. Naming both without an
integration plan produces two disconnected reports.
