# Diagramming theories of change

Vogel lists "diagram and narrative summary" as a required element of a theory of change — the diagram
alone is never sufficient, because it cannot carry the assumptions. This file covers how to draw the
diagram well, and which tool to reach for.

## Choosing the output format

| Need | Format | Why |
|---|---|---|
| Lives in a repo, diffs cleanly, renders in most viewers | **Mermaid** in the markdown deliverable | Version-controllable; no binary asset; renders natively in artifacts and on GitHub |
| Workshop artefact people will mark up and argue over | **Excalidraw canvas** | Hand-drawn aesthetic signals "draft, change me"; exportable to PNG/SVG or a shareable URL |
| Shareable page for partners or a donor | **Published artifact** (HTML) | Self-contained, theme-aware, no software needed at the other end |
| Print in a proposal or report | **SVG**, exported | Scales without loss; embeds in Word and InDesign |
| Precise control over layout that Mermaid cannot express | Hand-authored **SVG** | Full control; higher effort |

The `diagram-maker` skill covers SVG/HTML and Excalidraw production. The `excalidraw` MCP server gives
direct canvas manipulation, including `create_from_mermaid` — so a Mermaid draft can be promoted to an
editable canvas rather than redrawn. The `dataviz` skill governs indicator charts and M&E dashboards,
which are a different job from a ToC diagram; do not apply chart conventions to a causal diagram.

**A deliberate point about the hand-drawn aesthetic.** For a ToC intended for stakeholder
interrogation, Excalidraw's sketchy style is a feature, not a limitation. A polished diagram reads as a
finished prediction and suppresses challenge; a sketch invites it. This aligns with Vogel's finding that
ToC diagrams should function as evolving organising frameworks rather than rigid prescriptions. Reserve
the clean rendering for the version that goes to the donor.

## Direction and layout

**Direction.** Bottom-to-top is the convention for a theory of change, because the reading direction
matches the causal argument: activities at the base, impact at the top. Left-to-right is equally
acceptable and often fits a landscape page better. Pick one and hold it — a diagram that mixes
directions is unreadable.

```
flowchart BT
    ACT[Activities] --> OUT[Outputs]
    OUT -->|A1| OC[Outcomes]
    OC -->|A2| IMP[Impact]
```

**Bands.** Label the levels explicitly down the side — activities, outputs, outcomes, impact. Readers
cannot infer the results hierarchy from box position alone, and mislabelled levels are the most common
substantive error in ToC diagrams.

**The accountability boundary.** Draw an explicit line between outputs and outcomes, labelled something
like *"above this line we contribute; below it we are accountable"*. This single annotation prevents
more downstream argument than anything else in the diagram, and almost nobody includes it.

**Pathways as swimlanes.** Where the ToC has multiple pathways — service delivery, demand generation,
governance — give each its own lane or a distinct colour. A ToC drawn as a single column has usually
lost the plural-pathways requirement.

**Feedback loops.** If the theory includes reinforcing dynamics, draw them. Most ToC diagrams are drawn
as strictly acyclic when the underlying theory is not, which quietly misrepresents it.

## Annotating assumptions

This is what separates a ToC diagram from a logic model.

Label arrows with assumption IDs — `A1`, `A2` — keyed to the assumption table in the narrative. Do not
try to fit assumption text onto the arrow; it will not fit and the diagram becomes unreadable. The ID
is a pointer into the register.

```
flowchart BT
    OUT1[CHWs equipped with referral tools] -->|A3| OC1[Appropriate referrals increase]
    OC1 -->|A4| IMP[Reduced under-five mortality]
```

**Encode assumption confidence visually**, and make it legible without colour:

| Evidence strength | Arrow style |
|---|---|
| Strong | Solid line |
| Moderate | Solid, thinner or lighter |
| Weak | Dashed |
| Untested | Dotted, and consider a marker on the arrow |

A diagram where the arrows into impact are all dotted tells a reviewer something true and important at
a glance. Do not smooth this over to make the diagram look more confident than the evidence is — that is
the specific dishonesty this convention exists to prevent.

## Colour and accessibility

- **Never encode meaning in colour alone.** Pair colour with line style, shape, or a label. Roughly one
  in twelve men has a colour vision deficiency, and these diagrams get printed in greyscale constantly.
- Use colour for **one** dimension only — pathway, or actor, or confidence. Two colour dimensions in one
  diagram cannot be decoded.
- Keep to a small palette. Four or five hues maximum; beyond that the legend does the work the diagram
  should.
- **Check it in greyscale** before it goes in a proposal.
- If the diagram will be published as an artifact, style for both light and dark themes — see the
  `artifact-design` skill.
- Ensure text contrast is adequate at the size it will actually be viewed. ToC diagrams are routinely
  shrunk into an annex at A5 and become illegible.

## Complexity discipline

The practical limits, from what remains readable:

- **Roughly 15–25 boxes** for a diagram that must be understood without narration. Beyond that, split
  it.
- **One idea per box.** A box containing "and" is two boxes.
- **Every arrow labelled or deliberately unlabelled.** An unlabelled arrow asserts a causal claim with
  no stated mechanism.
- **No decorative elements.** Gradients, shadows, and clip art add nothing and cost legibility.

Where the theory genuinely exceeds what one page holds, use a **two-level approach**: a summary diagram
showing pathways at outcome level, plus a detailed diagram per pathway. Do not shrink the font.

## Common visual failure modes

| Failure | Why it happens | Fix |
|---|---|---|
| Wall of boxes | Every activity drawn individually | Group activities; the ToC is not a workplan |
| Unlabelled arrows everywhere | Assumptions never surfaced | One assumption ID per arrow |
| Single linear column | Plural pathways never considered | Swimlanes per pathway |
| Levels not marked | Assumed obvious from position | Explicit level bands |
| Impact indistinguishable from output | No accountability boundary | Draw and label the line |
| Uniform confident arrows | Diagram drawn to persuade, not to describe | Vary line style by evidence strength |
| Illegible when printed | Designed on screen at full size | Test at final print size, in greyscale |
| Colour-only encoding | Default tool behaviour | Add line style or shape |

## A worked pattern

A reasonable default structure for a health programme ToC, combining the conventions above:

```
flowchart BT
    subgraph SD["Pathway A: service delivery"]
        A1[Train and equip CHWs] --> O1[CHWs delivering iCCM]
    end
    subgraph DG["Pathway B: demand"]
        A2[Community mobilisation] --> O2[Caregivers recognise danger signs]
    end
    O1 -->|"A1 strong"| OC1[Timely appropriate care-seeking]
    O2 -.->|"A2 untested"| OC1
    OC1 -.->|"A3 weak"| IMP[Reduced under-five mortality]
```

Read what this communicates: two pathways, one well-evidenced link and two doubtful ones, and a
mortality claim resting on a weak assumption. That is an honest diagram, and it directs the M&E plan
straight at `A2` and `A3`.

## Before delivering a diagram

- [ ] Levels labelled, direction consistent
- [ ] Accountability boundary drawn and labelled
- [ ] Every arrow carries an assumption ID or is deliberately unlabelled
- [ ] Line styles reflect evidence strength, and the key says so
- [ ] Multiple pathways visible where the ToC has them
- [ ] Legible in greyscale and at final print size
- [ ] Meaning never carried by colour alone
- [ ] Box count within readable limits
- [ ] The narrative it points to actually exists — a diagram alone is not a theory of change
