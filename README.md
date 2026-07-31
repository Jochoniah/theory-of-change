# theory-of-change

A [Claude Code](https://claude.com/claude-code) skill for building and critiquing **theories of
change, logframes, results frameworks, M&E plans, indicator reference sheets, and evaluation
designs**.

Built for people who write and review these documents for real — programme designers, M&E advisers,
evaluators, and proposal teams in global health and international development.

## Why this exists

Most AI-generated results frameworks are fluent and useless. They fill the matrix, invent baselines,
leave the assumptions column generic, and specify indicators with no denominator — producing a
document that passes a skim and fails at evaluation.

This skill encodes the discipline that prevents that:

- **The theory comes first.** A logframe, results framework, and M&E plan are three formats for one
  causal argument. The matrix is derived, never drafted first.
- **Assumptions are the product.** One assumption per causal arrow, each rated for evidence strength
  and consequence if wrong. The weak-and-fatal ones become monitored learning questions.
- **Baselines are never invented.** Missing data is marked `[BASELINE UNKNOWN]`, not filled with
  plausible prose.
- **Every indicator gets an explicit denominator.** Most disputes about programme performance are
  denominator disputes.
- **Every means of verification must be real and budgeted.** An unbudgeted endline survey is the most
  common defect in submitted logframes.
- **Nothing overclaims.** If a 12-month project cannot move a mortality indicator, the skill says so
  and proposes the outcome it can move.

It is grounded in primary sources rather than recalled convention — principally Vogel's 2012
DFID-commissioned review for theory of change, and the OECD-DAC revised evaluation criteria (2019)
with the 2021 guidance for evaluation. Donor formats were verified against current published
guidance. See [`references/sources.md`](references/sources.md).

## What it covers

| Area | File |
|---|---|
| Core workflow, quality bar, how to work with the user | [`SKILL.md`](SKILL.md) |
| The five minimum ToC elements, assumption taxonomy, quality criteria, failure modes | [`references/toc-elements.md`](references/toc-elements.md) |
| Results chain, logframe structure, vertical/horizontal logic tests, review protocol | [`references/logframe.md`](references/logframe.md) |
| Indicator specification, numerator/denominator discipline, disaggregation, M&E plan structure | [`references/indicators.md`](references/indicators.md) |
| OECD-DAC six criteria, equity and environment lenses, attribution vs contribution, evaluability | [`references/evaluation.md`](references/evaluation.md) |
| Counterfactual designs — RCT, RDD, DiD, matching, synthetic control, IV — and their threats | [`references/impact-evaluation.md`](references/impact-evaluation.md) |
| Outcome harvesting's six steps, plus contribution analysis, MSC, process tracing, outcome mapping | [`references/outcome-harvesting.md`](references/outcome-harvesting.md) |
| Results-based management and the ten-step results-based M&E system model | [`references/results-based-management.md`](references/results-based-management.md) |
| Impact bonds, PBF, outcomes funds, cash-on-delivery, DLIs — mechanics, evidence, perverse incentives | [`references/outcome-based-financing.md`](references/outcome-based-financing.md) |
| ToC diagram conventions — layout, assumption annotation, accessibility, tool choice | [`references/diagramming.md`](references/diagramming.md) |
| FCDO, EU/INTPA, Global Fund GC8, Gavi, UN, World Bank, national systems, US post-merger status | [`references/donor-formats.md`](references/donor-formats.md) |
| Citations and further reading | [`references/sources.md`](references/sources.md) |

Templates: [ToC](assets/toc-template.md) · [logframe](assets/logframe-template.md) ·
[indicator reference sheet](assets/indicator-reference-sheet.md)

## Install

### As a personal skill

```bash
git clone https://github.com/Jochoniah/theory-of-change.git \
  ~/.claude/skills/theory-of-change
```

On Windows (PowerShell):

```powershell
git clone https://github.com/Jochoniah/theory-of-change.git `
  "$env:USERPROFILE\.claude\skills\theory-of-change"
```

### As a project skill

Clone into `.claude/skills/theory-of-change/` inside a repository to share it with a team via version
control.

Claude Code picks the skill up automatically — no configuration needed. Verify with `/help` or by
asking a question that matches the triggers below.

## Use

The skill activates on mentions of theory of change, ToC, logframe, logical framework, results
framework, results chain, logic model, M&E plan, MEAL, MERL, indicator definition, means of
verification, baseline/endline, evaluation questions, evaluability, OECD-DAC criteria, attribution vs
contribution, or the donor frameworks above. It also activates when reviewing a proposal's results
section.

Examples:

```
Build a theory of change for a community health worker programme targeting
under-five pneumonia in a rural county. Baseline data is in DHIS2.

Review this logframe and tell me what will fail at evaluation.

Convert this narrative project description into a Global Fund GC8
performance framework.

Write indicator reference sheets for these five outcome indicators.

Our central assumption is that trained CHWs will refer appropriately.
Interrogate it.
```

Invoke it explicitly with `/theory-of-change` if it does not trigger on its own.

### Pairs well with

The skill structures the argument; data sources supply the numbers. It composes naturally with MCP
servers for [DHIS2](https://github.com/Dradebo/dhis2-mcp),
[World Bank Data360](https://github.com/worldbank/data360-mcp), Google Data Commons, and literature
tools (PubMed, [OpenAlex](https://github.com/oksure/openalex-research-mcp)) for evidence-checking
causal claims.

## A caution on donor formats

Donor frameworks change. [`references/donor-formats.md`](references/donor-formats.md) was verified in
**July 2026** and notes the substantive recent changes — including that USAID no longer exists as an
independent agency, and that the Global Fund is on Grant Cycle 8 with a 2026–2028 Modular Framework.
Where a live submission is at stake, confirm against the donor's current published template. The
skill is written to flag this rather than assume.

## Contributing

Useful contributions, in rough order of value:

1. **Donor format corrections and updates**, with a link to the current published guidance.
2. **Worked examples** — real (anonymised) ToCs and logframes with commentary on what makes them
   work.
3. **Sector-specific reference files** — WASH, education, nutrition, climate adaptation, social
   protection.
4. **Additional failure modes** you have seen in practice.

Please keep the attribution discipline described at the end of
[`references/sources.md`](references/sources.md): claims drawn from a source are marked as such;
practical syntheses are presented as working tools, not attributed to sources that do not support
them. Do not add citations that were not consulted.

## Licence

Apache License 2.0 — see [LICENSE](LICENSE).

Quoted material from Vogel (2012) and the OECD remains the property of its respective rights holders
and is used here as brief attributed quotation for reference purposes.
