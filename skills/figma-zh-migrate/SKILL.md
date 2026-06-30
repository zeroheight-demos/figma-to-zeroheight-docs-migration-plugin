---
name: figma-zh-migrate
description: >-
  Migrate component documentation from a Figma page into zeroheight. Use this
  whenever someone wants to turn Figma design documentation into zeroheight pages
  — phrases like "migrate our Figma docs to zeroheight", "turn this Figma
  component into zeroheight tabs", "generate zeroheight docs from Figma", "we
  documented our components in Figma, get them into zeroheight", or "convert this
  Figma page into design system documentation". Reads a Figma page through the
  Figma Dev Mode MCP, transforms its structured properties, tokens, annotations
  and authored doc frames into a DSDS 0.12.0 entity model, maps that to the
  zeroheight tab structure, and emits copy-pastable rendered tabs plus a migration
  report flagging what was derived vs what must be authored. Never invents content.
---

# Figma → zeroheight documentation migration

This skill migrates documentation that lives in **Figma** into **zeroheight**. It reads a
Figma page through the **Figma Dev Mode MCP**, structures what it finds against the **Design
System Documentation Spec (DSDS)**, and emits zeroheight-ready tabs as copy-pastable rendered
content — plus a migration report of what Figma could and couldn't provide.

It targets a **pinned DSDS version** (currently **0.12.0**) so results are reproducible. The
spec is a draft and changes; this skill maps against the frozen model in `reference/`.

**The mental model:** this is **not** "read prose and hope". Figma already holds
semi-structured data — component/variant properties, the description field, annotations,
variables, and authored doc frames — that maps almost directly onto DSDS blocks. The migrator
transforms that structured model; free-form doc text is a secondary, lower-fidelity source.

**The core principle — never invent.** Every block emitted is either traceable to a Figma
source (cite the node id / tool) or clearly marked "author this in zeroheight". There is no
third category. The result is content a person pastes into zeroheight, never fabricated
documentation and never JSON for the customer to hand-author.

## What you need

- The **Figma Dev Mode MCP** connected (tools `get_metadata`, `get_design_context`,
  `get_variable_defs`, `get_screenshot`). Enable it in the Figma desktop app — see README.
- The reference files in this skill:
  - `reference/dsds-0.12.0-model.md` — the entity/block/criteria model, pinned (vendored).
  - `reference/entity-block-rules.md` — which blocks each entity accepts and the structured
    shape each needs (vendored).
  - `reference/figma-extraction.md` — how to read a Figma page: the tools' observed
    behaviour, discovery + classification, the structured / authored-doc / free-form paths,
    and the merge.
  - `reference/figma-to-dsds-mapping.md` — Figma construct → DSDS block → zeroheight tab, and
    how to render each block in the paste pack.
  - `reference/generation-gaps.md` — **the discipline**: Derived / Partial / Gap tagging,
    confidence levels, the For Agents scaffold, and the never-invent rule.
- The templates:
  - `templates/paste-pack.html` — the zeroheight tab output (rendered, paste-tested).
  - `templates/migration-report.md` — the per-component coverage + gaps deliverable.

Read all six before migrating. They are the source of truth; do not migrate from memory of
the spec, do not invent block kinds, and do not write documentation Figma didn't supply.

If the Figma Dev Mode MCP is not connected, stop and tell the user — the migration reads
their live Figma file and cannot run without it. Don't substitute assumptions about what the
tools return; the shape was validated by probing (see `reference/figma-extraction.md`), and a
new file should be probed, not guessed.

## Procedure

1. **Take the Figma page/node link; confirm scope.** Extract `fileKey` and `nodeId` from the
   URL (`?node-id=1305-987` → `1305:987`). Confirm whole-page (batch) vs single node.

2. **Discovery + classify frames.** `get_metadata` on the node → map top-level frames.
   Classify each as *structured component* / *authored doc frame* / *image-only doc frame* /
   *ignore* per `figma-extraction.md`. A page often holds both a component and its doc frame.

3. **Per component (batch): extract + merge.** Run the structured path
   (`get_design_context` for props/variants, `get_variable_defs` for tokens) and the
   doc-frame path (harvest prose + the Specs table from `get_metadata`; only use
   `get_screenshot` + vision for image-only frames). Merge into one DSDS entity model,
   recording the **source (node id / tool) for every block**. Resolution rules are in
   `figma-extraction.md` (notably: the component description field is often empty — fall back
   to the doc frame).

4. **Map the model to the zeroheight tab structure** using `figma-to-dsds-mapping.md`. Decide
   which tab each block becomes and how to render it (tables, lists, headings).

5. **Generation-gap check** (`generation-gaps.md`). Tag each tab/block **Derived** /
   **Partial** / **Gap**, with a confidence for derived content. Gaps become "author in
   zeroheight" placeholders — never invented prose. Always scaffold a **For Agents** tab:
   hard rules seeded from the Accessibility and Dos/Don'ts sections (labelled as seeds),
   disambiguation from sibling components if present (else placeholder), acceptance-criteria
   stubs from a11y rules.

6. **Emit the two deliverables.**
   - **`paste-pack.html`** — fill the vendored template: components as groups, each tab as a
     `.card` with a tag chip (Derived/Gap), a `where`-to-paste note citing the Figma source,
     and rendered semantic HTML (real `<table>`/`<h2>`/`<ul>`/`<p>`). Leave the `<style>` and
     `<script>` unchanged. This is the thing the user pastes into zeroheight.
   - **`migration-report.md`** — fill the template: per-component coverage table
     (Derived/Partial/Gap per tab), provenance, the must-author list, and any low-confidence
     extractions to review.

## Output discipline (paste fidelity)

zeroheight ignores raw Markdown on paste (it reads only the `text/plain` + `text/html`
clipboard flavours). Deliver rendered HTML via the paste pack so tables/headings/lists
survive. Paste fills **content**; **containers** (a tab, callouts, Do/Don't blocks, token
specimens) are created in the zeroheight UI first, then the body pasted in — say so in each
card's `where` note.

## A worked example ships with the plugin

`examples/card-page/` contains the real output of this procedure on the Baseline Design
System "Card" page (`paste-pack.html` + `migration-report.md`). Use it as the reference for
the exact output shape and tag/provenance style.

## Build status

Validated end-to-end on the **structured + authored-doc** case (the Card example): 8 of 9
tabs Derived, For Agents the only Gap. The **image-only free-form path** is specified but not
yet validated against a real flattened doc frame — treat its output as low-confidence and
say so until probed.
