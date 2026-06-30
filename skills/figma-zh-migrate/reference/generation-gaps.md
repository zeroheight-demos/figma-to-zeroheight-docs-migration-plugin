# Generation gaps — derivable vs must-author, and never invent

The discipline that keeps output trustworthy: every block in the paste pack is either
**traceable to a Figma source** or **clearly marked as something a person must author**.
There is no third category. The migrator must never fabricate usage guidance, criteria,
rationale, or rules that Figma doesn't contain.

## The three tags

Tag every tab/block, and carry the tag into both deliverables (a coloured chip in
`paste-pack.html`, a status column in `migration-report.md`).

| Tag | Meaning | Test |
| --- | --- | --- |
| **Derived** | Fully backed by a Figma source. | You can cite a node id or MCP tool for every claim in the block. |
| **Partial** | Some content present in Figma, but incomplete or via a low-fidelity source. | Real source exists, but it's thin, or came from the free-form/vision path. |
| **Gap** | No Figma source. | Nothing in Figma supports it; it's a standard tab the page is expected to have. |

A **Gap** is never filled with invented prose. It is emitted as a labelled placeholder
("🚧 Author this in zeroheight…") plus any legitimately-extractable **seeds** (below).

## Confidence

Independently of the tag, record a confidence for derived content:
- **High** — from `get_design_context`, `get_variable_defs`, or live text in `get_metadata`
  (authored doc frame, spec table). Deterministic.
- **Medium / Low** — from the free-form/vision path (`get_screenshot` interpretation), or
  inferred by stitching weak signals. Always flag Low for "review before publishing".

## What's derivable (Derived, given the sources exist)

description, variants, states, api/props, tokens/design-specifications, anatomy,
guidelines, content, accessibility. For a well-authored page these are all High-confidence
Derived — the migrator is close to a clean transform, not a generator.

## What is NOT in Figma (Gap by default)

- **Usage stance / when-to-use vs when-not** beyond what a doc frame happens to state.
- **Disambiguation** — "use this vs that look-alike component". Needs sibling components to
  diff against; if the page has none, it's a pure Gap to author.
- **Acceptance criteria** — testable, tooled statements.
- **Agent rules / agentDocumentBlocks** — the machine-facing hard rules.

These belong to the **For Agents** tab, which Figma almost never supplies.

## Always scaffold a For Agents tab

Emit it on every component, tagged **Gap**, structured as:
- **Hard rules** — seed MUST / MUST NOT bullets *extracted from* the Accessibility and
  Dos/Don'ts sections (e.g. "MUST keep the hover underline — non-colour cue"; "MUST NOT nest
  interactive elements"). Label each seed with its source section. These are derived seeds,
  not authority — the author confirms wording.
- **Disambiguation** — placeholder unless sibling components exist on the page to seed from.
- **Acceptance criteria** — a few stubs phrased from the a11y rules
  (`[ ] slug-id — testable statement. Check: tool. (mode)`), then "🚧 expand when authoring".

Seeding from a11y/Dos-Don'ts is legitimate (it's re-expressing real Figma content for a
machine audience). Inventing new rules is not. If a section has nothing to seed from, leave
the placeholder and say so.

## How tags drive the deliverables

- **paste-pack.html** — each card's bar shows the tag chip and the source note. Derived cards
  contain real rendered content; Gap cards contain the placeholder + seeds.
- **migration-report.md** — the Coverage table lists the tag, DSDS block, Figma source, and
  confidence per tab. The Must-author list enumerates every Gap and every Derived-seed that
  needs human sign-off.

## The one rule

If you cannot point at the Figma source for a sentence, it does not go in a Derived block.
Either it's a seed (cite the section it's re-expressed from) or it's a Gap placeholder. Never
write plausible-sounding documentation that Figma didn't supply.
