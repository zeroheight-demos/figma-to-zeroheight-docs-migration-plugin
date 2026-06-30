# Figma construct → DSDS block → zeroheight tab

The transform map. Each Figma source maps to a DSDS block (see `dsds-0.12.0-model.md` and
`entity-block-rules.md`) and lands in a zeroheight tab/section. Use this to decide which tab
each extracted piece becomes and how to render it in the paste pack.

## Master map

| Figma source | DSDS block | zeroheight tab/section | Render as |
| --- | --- | --- | --- |
| Component description field **or** doc-frame Overview prose | description | Overview / intro | H1 + lead paragraph + body paragraphs |
| Variant properties (e.g. Style, Hierarchy) | variants (flag vs enum) | Variants | Table: Variant · Description · When to use |
| `State=` variant values | states | States | Table: State · Behaviour |
| Component properties / props (`get_design_context`) | api | Code / Props | Table: Prop · Type · Default |
| Variables used (`get_variable_defs`) + Specs table | design-specifications / token refs | Tokens & Variables (+ Specs) | Table: Token · Resolved value · Used for |
| Annotations / numbered callouts ①②③ | anatomy | Anatomy | Table: # · Part · Detail (place beside specimen) |
| Do/Don't frames, usage text | guidelines / content | Guidelines / Content | Do and Don't lists; content as Element · Guidance table |
| Accessibility annotations / a11y section | accessibility | Accessibility | Intro + bulleted rules |
| *(not in Figma)* usage stance, criteria, agent rules | useCases / criteria / agentDocumentBlocks | **For Agents** tab (scaffolded) | See `generation-gaps.md` |

## Per-block guidance

**description → Overview.** Lead with the one-sentence standfirst, then the fuller Overview
paragraph(s). Keep the component name as the H1. Source priority: doc-frame Overview →
component description field → free-form.

**variants → Variants.** One row per allowed value of each non-state variant property. Pull
the value list from `get_design_context` (authoritative) and the prose rationale ("use
sparingly", "avoid back-to-back") from the doc frame. Name the property (`style`) so the row
set is traceable to the API.

**states → States.** One row per `State=` value. Capture the behavioural delta (what changes
on hover: padding, border, underline). If the only state is Default, say so rather than
omitting the tab.

**api → Code / Props.** Straight from the typed props interface: text props with defaults
and variant props with their union types. Don't editorialise — this is the contract.

**design-specifications → Tokens & Variables.** Merge `get_variable_defs` (name → value)
with the doc Specs table (which adds human "used for" labels and any token not bound under
the probed node, e.g. spacing scale references). Keep token names verbatim — never rename or
invent. Render the full dev Specs table as its own section under the same tab when present.

**anatomy → Anatomy.** Preserve the numbering (①②③…) so the table aligns with the labelled
specimen image. Each row: number · part name · detail. Tell the author (in the paste-pack
`where` note) to place it beside the anatomy specimen.

**guidelines / content → Guidelines / Content.** Do/Don't render as two lists; tell the
author to create the Do/Don't blocks in the zeroheight UI first, then paste each list.
Content guidelines render as an Element · Guidance table.

**accessibility → Accessibility.** Intro line + bulleted rules. Mark `code`-style spans for
attributes like `aria-label`. These rules are also harvested as **seeds** for the For Agents
tab's hard rules (see `generation-gaps.md`).

## Tab order in the paste pack

Group all blocks for one component together, in this order, so it matches a typical
zeroheight component page: Overview → Variants → States → Anatomy → Content → Guidelines →
Accessibility → Tokens & Variables → Specs → Code/Props → **For Agents**. Omit a tab only if
there is genuinely no source for it *and* it isn't a standard expected tab; otherwise emit it
as a **Gap** scaffold rather than dropping it silently.
