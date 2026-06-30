# Figma extraction — how to read a page (both paths)

How to pull a documentation model out of Figma using the **Figma Dev Mode MCP**. The
guiding principle: Figma already holds semi-structured data — component/variant properties,
the description field, annotations, variables, and authored doc frames — that maps almost
directly onto DSDS blocks. Transform that structured model; treat free-form text as a
secondary, lower-fidelity source.

This file describes the **observed** behaviour of the tools (validated against a real
Baseline Design System "Card" page), not assumptions. Re-probe if a file behaves differently.

## Tools and what each actually returns

| Tool | Input | Returns | Use it for |
| --- | --- | --- | --- |
| `get_metadata` | page or node id | XML node tree: ids, layer types, names, x/y/w/h. **Text-node `name` attributes carry the actual text content** — so authored doc-frame prose and spec tables come back here verbatim. | Discovery + classification; harvesting authored doc-frame prose and spec tables. |
| `get_design_context` | component/instance node id | React+Tailwind reference code with a typed props interface (variant enums + text props with defaults), plus asset URLs. | The component **API/props**; confirming variant property names + allowed values. |
| `get_variable_defs` | node id | Map of token name → resolved value (e.g. `brand/color/brand/100` → `#2968e0`) for variables bound under that node. | The **tokens** a component uses. |
| `get_screenshot` | node id | Short-lived PNG URL (curl to download). `maxDimension` caps the long edge. | Visual QA; the free-form path when a doc frame is flattened to image. |

Notes from the probe:
- `get_metadata` is the **highest-value** tool for documentation. On a well-authored doc
  frame, every section's prose and the entire dev-spec table arrived as text-node names —
  no OCR needed.
- `get_design_context` may interrupt with a **Code Connect prompt**. Relay it to the user
  per the tool's script, or re-call with `disableCodeConnect: true` to proceed without it.
- The component **description field is frequently empty** — authors put narrative in a doc
  frame instead. Do not assume it's populated; fall back to the doc frame.
- A node id from a URL like `?node-id=1305-987` becomes `1305:987`.

## Discovery pass

1. Take the Figma page/node URL. Extract `fileKey` and `nodeId`.
2. `get_metadata` on the node → map the top-level frames.
3. Classify each top-level frame (below) and route it. Ignore decorative/scaffolding frames.

## Classification (per top-level frame)

| Signal | Classify as | Route |
| --- | --- | --- |
| Layer type is `symbol`/component-set, or children are `Style=…, State=…` variants; name often "Main Component" | **Structured component** | Structured path (high fidelity) |
| Named like "Component Documentation — X"; tall frame of `text` nodes grouped into labelled sections (Overview, Variants, Anatomy, Specs…) | **Authored doc frame** | Harvest prose from `get_metadata` (high fidelity — it's real text) |
| Mostly images / flattened vectors with little/no live text | **Image-only doc frame** | Free-form path (`get_screenshot` + vision; mark low-confidence) |
| Section dividers, cover/title blocks, stray notes | **Ignore** | Skip |

A single page commonly holds **both** a structured component and an authored doc frame for
the same component (the Card page did). Merge them — they describe one entity.

## Structured path (high fidelity, mostly deterministic)

For a component / component-set node:
1. `get_design_context` → parse the props interface: variant properties (enums like
   `style: "Default" | "Filled"`) and text props (with defaults). This is the **api** block
   and confirms **variants**/**states**.
2. `get_variable_defs` → the **tokens**. Keep both the token name and the resolved value.
3. From `get_metadata`, read the variant matrix child names (`Style=Default, State=Hover`)
   to enumerate the full variant/state set.
4. Component **description field**, annotations, numbered callouts → feed description /
   anatomy if present. Often empty — see fallback below.

## Authored-doc-frame path (high fidelity — it's real text)

When the doc frame is live text, the prose is already in the `get_metadata` output as
text-node names. Walk the section frames (Overview, Variants, States, Anatomy, Dos and
Don'ts, Accessibility, Content guidelines, Specs…) and lift each section's text verbatim.
The dev **Specs** table comes through as labelled rows (property · token · value) — capture
it whole; it feeds both the Tokens tab and a Specs section with no inference.

## Free-form path (lower fidelity, inference) — only when needed

When a doc frame is image-only (little live text): `get_screenshot` the frame, then
interpret sections with vision. Everything from this path is **lower-confidence** — tag it
so the migration report flags it for review before publishing. (Not exercised by the Card
example; validate separately on a real image-only frame before trusting it.)

## Merge

Combine the structured component + any doc frame(s) for the same component into **one DSDS
entity model**. Resolution rules:
- Prose (description, usage, guidelines, a11y) → prefer the authored doc frame; fall back to
  the component description field; then free-form/vision.
- Props, variant names, allowed values → prefer `get_design_context` (authoritative API).
- Tokens → `get_variable_defs`, cross-referenced with the doc Specs table for human labels.
- Record the **source (node id / tool)** for every block — provenance drives the report and
  the Derived/Partial/Gap tags. See `figma-to-dsds-mapping.md` and `generation-gaps.md`.
