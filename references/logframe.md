# Logframes, results frameworks, and results chains

## The three formats are one argument

A theory of change, a results framework, and a logframe are different representations of the same
causal reasoning, serving different audiences:

| Format | Shows | Audience | Strength | Weakness |
|---|---|---|---|---|
| **Theory of change** | Causal pathways with assumptions on arrows; context; plural routes | Designers, implementers, evaluators | Carries the reasoning and the uncertainty | Not a management tool; hard to report against |
| **Results framework** | Outcome hierarchy as a tree, no matrix | Strategy and portfolio audiences | Compact, shows how outcomes nest | Loses assumptions and means of verification |
| **Logframe** | Matrix: results × indicators × means of verification × assumptions | Donors, contract managers | Auditable, ties results to data | Reads as linear; invites compliance behaviour |

Derive in this order: ToC → results framework → logframe. Going the other way produces a matrix with
no defensible causal argument behind it.

## The results chain

```
Inputs → Activities → Outputs → Outcomes → Impact
```

The distinction that matters is **control**:

- **Inputs** — resources: funds, staff, commodities, time.
- **Activities** — what you do. Fully within your control.
- **Outputs** — what you deliver, direct products of activities. Within your control; you are
  accountable for them. Usually countable: people trained, facilities equipped, guidelines issued.
- **Outcomes** — changes in behaviour, capacity, access, quality, or institutional performance among
  people or organisations outside your team. You *influence* but do not control these.
- **Impact** — the longer-term change in wellbeing or system state to which you contribute alongside
  other actors.

The **accountability boundary** sits between outputs and outcomes. Above it you argue contribution;
below it you accept accountability. Getting this line wrong is the most consequential logframe
error: accepting accountability for an outcome you cannot control creates unmeetable obligations,
while placing a genuine outcome at output level understates ambition and hides the causal gap.

A useful test for outputs versus outcomes: if the programme could deliver it while every external
actor did nothing, it is an output. If it requires someone else to change their behaviour, it is an
outcome.

## Logframe structure

The classic four-column matrix:

| Results hierarchy | Indicators | Means of verification | Assumptions |
|---|---|---|---|
| Impact / Goal | | | |
| Outcome(s) / Purpose | | | |
| Outputs | | | |
| Activities | | | (inputs sometimes here) |

**Means of verification** must name: the specific data source, the collection method, who collects
it, and how often. "Project records" is not a means of verification. "Monthly CHW register,
aggregated in DHIS2, extracted quarterly by the county M&E officer" is.

**Assumptions** carries the *contextual* assumptions — external conditions that must hold for the
next level up to follow. This column, not the indicators, is the reason the logframe format exists.
An empty assumptions column means the framework has not been thought through.

Some donors add a **risks** column, or merge assumptions and risks. An assumption is a condition you
need to hold; a risk is an event that would break it. If a donor requires both, derive risks by
negating the assumptions and then rate likelihood and severity.

## The two logic tests

Run both before showing any logframe to anyone.

### Vertical logic

Read upward as a conditional chain:

> If activities are implemented **and** assumption A1 holds, then outputs are delivered.
> If outputs are delivered **and** A2 holds, then outcomes occur.
> If outcomes occur **and** A3 holds, then impact follows.

Read it aloud as prose. If it does not hold together as an argument, the structure is wrong — do not
fix it by rewording the result statements. Common breaks:

- A level jump: outputs to impact with nothing between. Insert the missing behavioural or
  institutional change.
- An assumption doing too much work: "assuming government scales this nationally" is not an
  assumption, it is the programme's central untested bet, and it belongs in the ToC as a monitored
  question.
- Outputs that do not sum to the outcome: necessary but plainly not sufficient. Either add the
  missing output or lower the outcome.

### Horizontal logic

For every row: result → indicator → means of verification → and a real person, budget, and frequency
behind it.

Flag every indicator whose means of verification depends on data collection nobody has funded. An
unbudgeted endline survey is the single most common defect in submitted logframes, and it converts
the whole framework into fiction at reporting time.

## Writing result statements

**Impact and outcome** — state as a changed state, not an action. Convention is a past-participle
or noun form: "Increased skilled birth attendance among women in X county", not "To increase..." or
"Increasing...".

**Outputs** — state as delivered products: "Community health units equipped with functional
referral tools".

**Activities** — verb-led: "Train CHWs on integrated community case management".

Rules that prevent most rework:

- **One result per statement.** If it contains "and", it is probably two results with different
  indicators. Split it.
- **No indicators inside result statements.** "Reduced stunting by 15%" mixes result and target. The
  result is "Reduced stunting among children under five"; the 15% is a target on the indicator.
- **Name the population and the geography.** Every outcome and impact statement should answer
  *for whom* and *where*.
- **No method inside the result.** "Improved nutrition through cash transfers" bakes the pathway into
  the result. State the result; the pathway belongs in the ToC.

## Terminology varies by donor

The same concepts carry different labels. Always confirm which set applies before drafting — using
the wrong vocabulary signals unfamiliarity even when the logic is sound. See
`references/donor-formats.md`.

Notable ambiguity: **"Goal"** and **"Purpose"** are used inconsistently across traditions. In the
classic USAID logframe, Goal is the highest level and Purpose is the project objective. In some
European traditions, Overall Objective is the highest and Project Purpose sits below. Do not assume —
ask, or state your reading explicitly at the top of the document.

Second ambiguity: **"outcome" plural or singular.** Some donors require exactly one outcome per
programme; others expect several. This materially changes the structure, so establish it early.

## Number of rows

Practical guidance rather than a rule: one impact statement, one to three outcomes, three to six
outputs per outcome, and one to three indicators per result. Beyond that the framework becomes a
reporting burden that displaces the work it was meant to steer.

If a donor template forces more, fill it, but tell the user which indicators are there for compliance
and which are genuinely for management. Distinguishing the two is a service — it tells them where to
put real measurement effort.

## Reviewing someone else's logframe

Work through in this order — it surfaces the structural problems before the cosmetic ones:

1. Is there a ToC behind it, or was the matrix written first? (Symptom: assumptions column thin or
   generic.)
2. Does the vertical logic read as an argument upward?
3. Is the accountability boundary in the right place?
4. Does every indicator have an explicit denominator?
5. Is every means of verification a real, resourced data source?
6. Are baselines present, or invented?
7. Are targets plausible against the baseline, the timeframe, and comparable programmes?
8. Is disaggregation specified?
9. Do result statements contain hidden multiples, targets, or methods?
10. Does terminology match the donor's conventions?

Report findings as: the structural defects first, then the specification defects, then wording. Lead
with what would cause the programme to be judged unfairly at evaluation — that is the finding with
the most value.
