---
description: Migrate Figma component documentation into zeroheight-ready tabs (DSDS 0.12.0). Reads a Figma page via the Figma Dev Mode MCP and emits a paste pack plus a migration report (derived vs must-author).
argument-hint: "[Figma page or node URL]"
---

Run the **figma-zh-migrate** skill to migrate documentation from a Figma page into
zeroheight, structured against the Design System Documentation Spec (DSDS, pinned to 0.12.0).

Figma source for this run (optional, may be empty): $ARGUMENTS

Follow the skill's procedure exactly:

1. Confirm the **Figma Dev Mode MCP is connected** (tools `get_metadata`,
   `get_design_context`, `get_variable_defs`, `get_screenshot`). If it is not, stop and
   tell the user to enable the Dev Mode MCP server in the Figma desktop app — see the
   plugin README. Do not substitute assumptions about what Figma returns.
2. Read all six source files in the skill (`reference/` + `templates/`) before migrating.
3. If a Figma URL was given above, confirm scope (whole page vs single node) with the
   user; otherwise ask for the page/node link before probing.
4. Discover + classify every top-level frame (structured component / authored doc frame /
   ignore), then per component run structured + free-form extraction and merge into one
   DSDS entity.
5. Run the generation-gap check: tag each tab/block **Derived** / **Partial** / **Gap**.
   Never invent — gaps become "author in zeroheight" placeholders. Always scaffold a
   **For Agents** tab.
6. Produce the two deliverables the skill specifies: the rendered `paste-pack.html` and
   the `migration-report.md`.
