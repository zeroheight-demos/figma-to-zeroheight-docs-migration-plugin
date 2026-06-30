# Migration Report — {{Component name}}

> Migrated from Figma against **DSDS {{version, e.g. 0.12.0}}** on {{date}}.
> Source: {{file name}}, page/node "{{name}}" — node [`{{nodeId}}`]({{figma URL}}).
> Companion deliverable: **`paste-pack.html`** (open in a browser, click *Copy formatted*
> per block, paste into the named zeroheight tab — pasting raw Markdown won't keep
> tables/lists).
>
> Every generated block is **traceable to a Figma source** (node id / MCP tool, cited
> below). Nothing is invented. Blocks with no Figma source are emitted as **Gap**
> scaffolds for a person to author.

## Summary

{{2–4 sentences: what the page contained (structured component / authored doc frame /
both), how many tabs mapped cleanly, where the gaps are. Lead with the coverage headline,
then name the single biggest must-author item — usually the For Agents tab.}}

| Metric | Value |
| --- | --- |
| zeroheight tabs covered | {{n}} |
| Derived (from Figma) | {{n}} |
| Partial | {{n}} |
| Gap (author in zeroheight) | {{n}} |
| Low-confidence (free-form/vision) extractions | {{n}} |
| Must-author items | {{n}} (see list) |

## Coverage by tab

Repeat one row per zeroheight tab. Status is **Derived** / **Partial** / **Gap**.

| zeroheight tab | Status | DSDS block | Figma source | Confidence |
| --- | --- | --- | --- | --- |
| {{Overview}} | {{✅ Derived}} | {{description}} | {{node id / tool}} | {{High/Med/Low}} |
| … | | | | |
| For Agents | {{⚠️ Gap}} | useCases / criteria / agentDocumentBlocks | {{None / seeds from …}} | n/a |

## Provenance — how each tool contributed

| Source | What it provided | Maps to |
| --- | --- | --- |
| `get_metadata` | {{prose sections / spec table / variant matrix structure}} | {{tabs}} |
| `get_design_context` | {{prop schema with types + defaults}} | {{Code / Props}} |
| `get_variable_defs` | {{n tokens resolved to values}} | {{Tokens & Variables}} |
| `get_screenshot` | {{visual QA / free-form interpretation}} | {{QA / which tabs}} |

## Must author in zeroheight

Number each must-author item. Distinguish a pure **Gap** (no Figma source) from a
**Derived seed** that needs human sign-off.

1. **{{For Agents tab — disambiguation}}.** {{Why it's a gap; what to author; which sibling
   components to diff against and link.}} *(Gap)*
2. **{{…}}** {{…}} *({{Gap / Derived seed, needs sign-off}})*

## Notes / observations for the build

- {{Anything that should change extraction assumptions — e.g. the component description
  field was empty and prose lived in the doc frame; the spec table round-tripped cleanly;
  whether the free-form/vision path was exercised or not.}}

## Method

Probed the Figma Dev Mode MCP against the live page: `get_metadata` on the page node
(structure + prose), `get_design_context` and `get_variable_defs` on the component set
(props + tokens), `get_screenshot` for visual QA. Classified the page, merged structured +
free-form into one DSDS entity, mapped blocks to zeroheight tabs, and tagged each Derived /
Partial / Gap. Generated blocks are rendered into `paste-pack.html` for formatting-preserving paste.
