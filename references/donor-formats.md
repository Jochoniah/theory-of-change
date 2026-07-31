# Donor formats and terminology

Verified July 2026. Donor frameworks change — where a submission is at stake, confirm against the
donor's current published template rather than relying on this file. Flag to the user that you have
done so.

## Terminology crosswalk

The same causal levels under different labels:

| Concept | OECD-DAC | FCDO (UK) | EU / DG INTPA | Global Fund | Classic logframe |
|---|---|---|---|---|---|
| Long-term change | Impact | Impact | Impact | Impact | Goal |
| Change you influence | Outcome | Outcome | Outcome | Outcome / coverage | Purpose |
| What you deliver | Output | Output | Output | Output / coverage | Output / Result |
| What you do | Activity | Activity | Activity | Activity / intervention | Activity |

Two persistent traps:

- **"Goal" and "Purpose"** are used inconsistently across traditions. In the classic USAID-lineage
  logframe, Goal is highest and Purpose is the project objective; in older European templates,
  Overall Objective is highest with Project Purpose below. Never assume — ask, or state your reading
  at the top of the document.
- **"Outcome" singular or plural.** Some donors require exactly one; others expect several. This
  changes the whole structure, so settle it before drafting.

## United States — status changed

**USAID no longer exists as an independent agency.** Following the 2025 reorganisation, its
functions were absorbed into the Department of State, with the merger taking effect 1 July 2025 and
substantially all remaining USAID personnel released. Traditional development accounts were
consolidated into a new National Security Investment Programs account.

Practical implications:

- Do not draft for "USAID" as a live counterparty, or cite ADS 201 as current policy, without
  confirming what the relevant State Department bureau now requires.
- Foreign assistance indicator reporting runs through State's **Foreign Assistance Master Indicator
  List**. Check the current year's list for standard indicator definitions.
- **ADS 201 vocabulary persists in practice.** Development Objective, Intermediate Result (IR),
  sub-IR, Results Framework, CDCS, and Activity MEL Plan remain in wide use among implementers and
  in legacy award documents. Use the terms when working with those documents; do not present them as
  current agency policy.
- **PEPFAR MER** indicators continue to be a reference standard for HIV programming, and the MER
  Indicator Reference Guide remains a good model for how to write a reference sheet — regardless of
  its institutional home.

When a user says "USAID logframe", they most often mean the ADS 201 results-framework style. Confirm
whether they are working on a legacy award, a State-administered successor, or simply using the
familiar vocabulary.

## United Kingdom — FCDO

Governed by the **FCDO Programme Operating Framework** (last updated October 2025). Key features:

- **Business Case** is the core design document; the logframe sits within it.
- Hierarchy is **Impact → Outcome → Output → Activity**. Impact is the shared vision the programme
  contributes towards; Outcome is the programme's specific objective and the change expected,
  including who benefits; Outputs are the tangible results providing the conditions necessary to
  achieve the Outcome.
- Outputs carry an **Impact Weighting** (their relative contribution to the Outcome, summing across
  outputs) and a **Risk Rating**. These are set at first Annual Review and drive the automated
  scoring.
- **Annual Review** is mandatory — at minimum annually and after completion — scoring achievement
  against planned targets for the year. Scores feed the **ARIES** management system.
- Logframes carry baselines, milestones per year, and targets per indicator.

When drafting for FCDO, the impact weighting discipline matters: outputs must be genuinely
differentiable in importance, and an even split across all outputs signals the design was not
thought through.

## European Union — DG INTPA

- The **Action Document** is the design instrument; it contains the **logical framework matrix**.
- Current terminology aligns to OECD: **Impact**, **Outcome**, **Output**. Per INTPA guidance,
  impact means the primary and secondary long-term effects produced by the action; outcome means the
  likely or achieved short- and medium-term effects of the action's outputs; output means the
  products, capital goods and services resulting from the action's activities.
- Older templates and many partner documents still use **Overall Objective / Specific Objective /
  Expected Results**. Expect to encounter both; map explicitly rather than silently converting.
- INTPA maintains **predefined / core indicators** and sector indicator guidance. Use these where
  they fit — deviating without reason attracts comment at Quality Review.
- Logframe matrices are assessed through a **Quality Review** process, which is what the results and
  indicators guidance was built to support.

## Global Fund — Grant Cycle 8

Currently on **Grant Cycle 8 (GC8)**, with the **Modular Framework Handbook 2026–2028** published
April 2026. This is the live cycle; do not draft against GC7 materials.

Structure:

- Four components: **RSSH** (resilient and sustainable systems for health), **HIV**, **TB**, and
  **malaria**.
- The **Modular Framework** organises work into **modules** → **interventions** → indicative
  activities. Budget and workplan align to this structure.
- The **Performance Framework** is the M&E instrument. It provides a standardised menu of core HIV,
  TB, malaria and RSSH indicators drawn from the Modular Framework and the **Indicator Guidance
  Sheets** — the intent is harmonised, comparable reporting rather than bespoke indicators.
- Indicator types include **coverage indicators** and **workplan tracking measures**.
- **Select from the standard menu wherever possible.** Custom indicators require justification and
  are a common source of grant-making delay.

GC8 strategic shifts to reflect in a design: a revamped approach to **co-financing**, stronger
emphasis on **transition planning**, enhanced support for **public financial management**, and
scaled-up **integration** across programmes and health systems. A GC8 funding request that does not
address integration and sustainability is out of step with the cycle.

The Indicator Guidance Sheets are the authoritative definitions — including numerators, denominators,
and disaggregation. Use them verbatim rather than paraphrasing.

## Gavi

- Works through country **full portfolio planning**, with grant performance frameworks linked to the
  national immunisation strategy (NIS) and cMYP-successor planning instruments.
- Coverage and equity indicators dominate — notably zero-dose and under-immunised children, which
  makes the denominator choice unusually consequential.
- Alignment with national HMIS and WUENIC coverage estimates matters; discrepancies between
  administrative coverage and survey estimates need explaining, not smoothing.

## United Nations agencies

- Results-based management terminology, generally Impact / Outcome / Output.
- Country programmes nest within the **UN Sustainable Development Cooperation Framework (UNSDCF)**,
  and outcomes are expected to map upward to it and to the SDGs.
- Expect explicit **SDG indicator alignment** and a theory of change section in programme documents.

## World Bank

- **Results Framework** with PDO-level (Project Development Objective) indicators and intermediate
  results indicators.
- Each indicator requires definition, baseline, end target, frequency, data source, methodology, and
  responsibility for data collection — effectively the reference sheet described in
  `references/indicators.md`.
- **Programme-for-Results (PforR)** operations use Disbursement-Linked Indicators (DLIs), where
  indicator definition carries direct financial consequence and verification protocols are formal.

## National governments

For health programming, the ministry's own framework often takes precedence in practice:

- Use the **national HMIS indicator definitions** where they exist, even where you would define them
  differently. Diverging creates a parallel measurement system and produces numbers the ministry
  will not accept.
- Map programme indicators to the **national health sector strategic plan** and its monitoring
  framework, and to county or district plans in devolved systems.
- Where routine data flows through **DHIS2**, align data elements and reporting periods to it rather
  than building a parallel pipeline. Where community-level data originates in a community health
  platform, specify the aggregation and hand-off point explicitly.

This is a **coherence** requirement under OECD-DAC, not merely a convenience.

## Multi-donor programmes

Where several donors fund one programme:

1. Build one ToC and one master indicator set.
2. Maintain a crosswalk mapping each donor's required indicator to a master indicator, noting where
   definitions differ.
3. Where two donors define the "same" indicator incompatibly, compute both and label them
   distinctly. Never report one value under both definitions.
4. Report the union, measure the intersection once.

The crosswalk is the deliverable that prevents the same data being recollected three times.
