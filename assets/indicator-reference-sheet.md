# Indicator Reference Sheet

One sheet per indicator. Without this, the same indicator name is computed differently by different
people in different quarters, and the resulting trend measures definitional drift rather than
performance.

---

## Identification

| Field | Value |
|---|---|
| **Code** | [Stable, e.g. `OC1.1`. Never reuse or renumber] |
| **Name** | [Short. No target embedded] |
| **Result level** | Input / Process / Output / Outcome / Impact |
| **Links to** | [ToC arrow or logframe row] |
| **Aligned standard** | [National HMIS / Global Fund Indicator Guidance Sheet / PEPFAR MER / INTPA core / custom] |
| **Version** | [n] · **Effective from** | [date] |

If **custom**, state why no standard indicator fits. Custom indicators are a common source of
grant-making delay and should be a deliberate choice.

## Definition

**Definition.** [Precise prose: exactly what is counted.]

**Explicitly excluded.** [What a reasonable person might wrongly include.]

**Unit.** Number / percentage / proportion / rate / ratio / score / index

## Calculation

| | |
|---|---|
| **Numerator** | [Exact counting rule] |
| — inclusion criteria | |
| — exclusion criteria | |
| **Denominator** | [Exact population or event set — mandatory for any rate or proportion] |
| — inclusion criteria | |
| — exclusion criteria | |
| — source and vintage | [e.g. 2019 census projection to 2026; facility catchment estimate, updated 2024] |
| **Formula** | [Including multiplier: ×100, per 1,000, per 100,000] |
| **Unit of count** | Unique individuals / contacts / events / facilities |

**Why this denominator.** [Different denominators measure different things — service retention,
population coverage, or coverage of a registered subset. State the choice and what it means. Never
switch mid-programme without renaming the indicator.]

**Denominator management risk.** [If exclusion criteria are broad or discretionary, note the
incentive to narrow the denominator rather than improve the numerator, and specify a check.]

## Disaggregation

| Axis | Categories | Required by |
|---|---|---|
| Sex | | Default |
| Age | [Bands matching national HMIS — do not invent bands] | Default |
| Geography | | |
| Disability | | |
| [Other axis of exclusion] | | |

- [ ] Confirmed whether disaggregates **sum to the total** or the total is collected independently
      (some donor systems auto-sum, in which case entering both double-counts)
- [ ] Handling of **unknown / refused** specified — reported, not dropped
- [ ] Cell sizes checked for re-identification risk

## Data

| Field | Value |
|---|---|
| **Data source** | [Specific register, form, survey, or system] |
| **Collection method** | Routine extract / survey / audit / observation / qualitative |
| **Frequency** | Monthly / quarterly / annually / baseline & endline only |
| **Data flow** | [Point of collection → system → extraction → report. Name each hand-off] |
| **Responsible for collection** | [Role, not person] |
| **Responsible for verification** | [Role] |
| **Reporting level** | [Where it aggregates to] |
| **Budgeted?** | [Yes, line item / **No — flag this**] |

If collection is not budgeted, this indicator will not be reported. Say so now.

## Values

| | Value | Date | Source |
|---|---|---|---|
| **Baseline** | [or `UNKNOWN` — never estimate] | | |
| **Milestone Y1** | | | |
| **Milestone Y2** | | | |
| **Target** | | | |

**Basis for the target.** [Why is this achievable? Comparable programme, published effect size, or
rate of change observed elsewhere. "Donor expectation" is not a basis.]

## Quality and interpretation

**Interpretation caveats.** [Known biases and what would make this misleading. For example: a rise
may reflect improved detection rather than worsening incidence; administrative coverage may exceed
survey estimates. This field is the one most often omitted and most often needed a year later.]

**Perverse incentive check.** [What behaviour would maximising this produce? If maximising could harm
the objective, note the counterbalancing indicator.]

**Data quality checks.** [How completeness and accuracy are verified, how often, and who acts on
discrepancies.]

**Validity note.** [Does this measure the construct it claims to? Attendance does not measure
competence.]

## Change log

| Version | Date | Change | Effect on comparability |
|---|---|---|---|
| 1.0 | | Initial | — |

Any change to numerator, denominator, or exclusion criteria **breaks the trend**. Version it, record
it here, and consider whether the indicator needs a new name and code.
