# Migration Report — Card

> Migrated from Figma against **DSDS 0.12.0** on 2026-06-30.
> Source: Baseline Design System, page "Card" — node [`1305:987`](https://www.figma.com/design/b1eIxHEgrX6NfsiCg5PPNp/Baseline-Design-System?node-id=1305-987).
> Companion deliverable: **`paste-pack.html`** (open in a browser, click *Copy formatted* per block, paste into the named zeroheight tab — pasting raw Markdown won't keep tables/lists).
>
> Every generated block is **traceable to a Figma source** (node id / MCP tool, cited below). Nothing is invented. Blocks with no Figma source are emitted as **Gap** scaffolds for a person to author.

## Summary

This page is close to best-case for migration: it carries both the **live component set** (`Main Component`, a 2×2 Style×State matrix) and a **hand-authored documentation frame** (`Component Documentation — Card`, 8 sections + a full dev-spec table). Critically, the doc-frame prose returns as real text via `get_metadata` — no vision inference was needed — so all narrative tabs are high-confidence **Derived**, not low-fidelity guesses.

Eight of nine zeroheight tabs map directly from Figma. The only true gap is the **For Agents** tab, which has no Figma source; it is scaffolded with hard rules seeded from the Accessibility and Dos/Don'ts sections, and a disambiguation placeholder to author.

| Metric | Value |
| --- | --- |
| zeroheight tabs covered | 9 |
| Derived (from Figma) | 8 |
| Partial | 0 |
| Gap (author in zeroheight) | 1 — For Agents |
| Low-confidence (free-form/vision) extractions | 0 |
| Must-author items | 2 (see list) |

## Coverage by tab

| zeroheight tab | Status | DSDS block | Figma source | Confidence |
| --- | --- | --- | --- | --- |
| Overview | ✅ Derived | description | Doc lead `1315:22` + Overview `1315:28` | High |
| Variants | ✅ Derived | variants (enum) | Variants prose `1315:47` + `style` property `1315:319–322` | High |
| States | ✅ Derived | states | States prose `1315:84` + `state` property `1315:323–326` | High |
| Anatomy | ✅ Derived | anatomy | Numbered parts ①–⑥ `1315:121` | High |
| Content | ✅ Derived | content | Content guidelines `1315:196` | High |
| Guidelines | ✅ Derived | guidelines | Dos &amp; Don'ts `1315:140` | High |
| Accessibility | ✅ Derived | accessibility | A11y prose `1315:177` | High |
| Tokens &amp; Variables | ✅ Derived | design-specifications | `get_variable_defs` (9 tokens) + Specs table `1315:212` | High |
| Code / Props | ✅ Derived | api | `get_design_context` → `CardProps` | High |
| For Agents | ⚠️ Gap | useCases / criteria / agentDocumentBlocks | *None* (seeded from a11y + Dos/Don'ts) | n/a |

## Provenance — how each tool contributed

| Source | What it provided | Maps to |
| --- | --- | --- |
| `get_metadata` (page tree) | All doc-frame prose verbatim (8 sections) **and** the entire dev-spec table (40+ rows) as text-node names; the Style×State variant matrix structure | Overview, Variants, States, Anatomy, Content, Guidelines, Accessibility, Specs |
| `get_design_context` (node `1307:50`) | Prop schema with types + defaults: `title`, `subtitle`, `description`, `label` (text); `style`, `state` (variants) | Code / Props; confirms Variants &amp; States enums |
| `get_variable_defs` (node `1307:50`) | 9 design tokens resolved to hex values | Tokens &amp; Variables |
| `get_screenshot` | Visual confirmation of the 2×2 matrix and doc layout (used to verify section ordering, not as a text source) | QA only |

## Must author in zeroheight

1. **For Agents tab — disambiguation.** Figma carries no "when NOT to use a Card / vs other components" content, and this page has no sibling components to diff against. Author distinctions vs look-alikes (e.g. Tile, Banner, List item) and link their pages. *(Gap)*
2. **For Agents tab — confirm seeded hard rules + acceptance criteria.** The paste pack pre-fills MUST/MUST-NOT rules and three acceptance-criteria stubs extracted from the Accessibility and Dos/Don'ts sections. These are derived, not authoritative — review, adjust wording to your agent-rule conventions, and add product-specific criteria before publishing. *(Derived seed, needs sign-off)*

## Notes / observations for the build

- **The component description field appears empty.** All narrative lives in the authored doc frame, not the Figma component's `description`. The mapping in the handoff ("Component description field → description → Overview") held for *content* but via the doc frame, not the field. The plugin should treat the description field as **optional/often-empty** and fall back to the doc frame, rather than assuming it's populated.
- **Specs table is a high-value, deterministic source.** The dev-spec table (`1315:212`) round-trips perfectly as structured rows and already references tokens by name — it feeds both the Tokens tab and a Specs section with no inference.
- **No free-form/vision path was exercised.** Because this doc frame is text (not flattened images), fidelity was high without `get_screenshot` OCR. A genuinely image-only doc frame would still need the lower-confidence path — not validated by this example.

## Method

Probed the Figma Dev Mode MCP against the live page: `get_metadata` on `1305:987` (structure + prose), `get_design_context` and `get_variable_defs` on the component set `1307:50` (props + tokens), `get_screenshot` for visual QA. Classified the page as **structured component + authored doc frame**, merged both into one DSDS entity, mapped blocks to zeroheight tabs, and tagged each Derived / Partial / Gap. Generated blocks are rendered into `paste-pack.html` for formatting-preserving paste.
