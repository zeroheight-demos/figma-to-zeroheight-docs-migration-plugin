# figma-to-zeroheight-docs

A Claude Code plugin that **migrates component documentation from Figma into zeroheight**.

Point it at a Figma page. It reads the documentation there through the **Figma Dev Mode
MCP**, structures it against the **Design System Documentation Spec (DSDS 0.12.0)**, and
emits **zeroheight-ready tabs as copy-pastable rendered content** — plus a **migration
report** of what Figma could and couldn't provide.

It is a sibling to the [`zeroheight-audit-docs`](https://github.com/zeroheight-demos/zeroheight-audit-docs)
plugin: that one audits docs already in zeroheight; this one gets docs *into* zeroheight.

## What it does

- **Reads both** structured Figma components *and* authored documentation frames — it
  auto-detects and routes each top-level frame.
- **Transforms, doesn't guess.** Component/variant properties, props, variables, annotations
  and authored prose map almost directly onto DSDS blocks. Free-form text is a secondary,
  lower-fidelity source.
- **Never invents.** Every block is traceable to a Figma source (cited by node id / tool) or
  clearly marked "author this in zeroheight". No fabricated guidance; no JSON to hand-author.
- **Outputs author-actionable content**: a `paste-pack.html` (rendered tabs you copy into
  zeroheight) and a `migration-report.md` (per-component Derived / Partial / Gap coverage).

## Requirements

- **Figma desktop app** with the **Dev Mode MCP server enabled**
  (Figma → Preferences → *Enable Dev Mode MCP server*). The plugin connects to it at
  `http://127.0.0.1:3845/mcp` (see `.mcp.json`). The skill uses `get_metadata`,
  `get_design_context`, `get_variable_defs`, and `get_screenshot`.
- A Figma file you can open in the desktop app, containing component docs.

## Usage

```
/migrate-docs <Figma page or node URL>
```

For example:

```
/migrate-docs https://www.figma.com/design/<fileKey>/<file>?node-id=1305-987
```

The skill will:
1. Confirm scope (whole page vs single node).
2. Discover + classify every top-level frame (structured component / authored doc frame /
   image-only / ignore).
3. Per component, extract structured props + tokens and authored prose, and merge into one
   DSDS entity.
4. Map the entity to zeroheight tabs and tag each block Derived / Partial / Gap.
5. Emit `paste-pack.html` and `migration-report.md`.

Then open `paste-pack.html` in a browser, click **Copy formatted** on each card, and paste
into the named zeroheight tab. Containers (a new tab, callouts, Do/Don't blocks, specimens)
are created in the zeroheight UI first; the paste fills the body.

## What's in here

```
.
├── .claude-plugin/
│   ├── plugin.json                       # plugin manifest
│   └── marketplace.json                  # marketplace entry
├── .mcp.json                             # bundles the Figma Dev Mode MCP
├── commands/migrate-docs.md              # /migrate-docs entry point
├── examples/card-page/                   # worked example: real output for the Baseline "Card" page
│   ├── paste-pack.html
│   └── migration-report.md
└── skills/figma-zh-migrate/
    ├── SKILL.md                          # the migration procedure
    ├── reference/
    │   ├── dsds-0.12.0-model.md          # vendored, pinned
    │   ├── entity-block-rules.md         # vendored, pinned
    │   ├── figma-extraction.md           # how to read Figma (both paths)
    │   ├── figma-to-dsds-mapping.md      # Figma construct → DSDS block → zh tab
    │   └── generation-gaps.md            # derivable vs must-author; never invent
    └── templates/
        ├── paste-pack.html               # the zeroheight tab output (rendered)
        └── migration-report.md           # per-component coverage + gaps
```

## Pinned to DSDS 0.12.0

The DSDS model is vendored and frozen so output is reproducible. On a DSDS bump, re-snapshot
the two vendored `reference/` files and re-tag.

## Status

Validated end-to-end on the **structured + authored-doc** case (see `examples/card-page/`):
8 of 9 zeroheight tabs were Derived directly from Figma, with the **For Agents** tab the only
true gap (scaffolded, seeded from accessibility + dos/don'ts). The **image-only free-form
path** is specified but not yet validated against a real flattened doc frame — its output is
treated as low-confidence until probed.
