# AI guides -- for any AI flying with the bridge

> **New in this fork:** KSP AI Bridge's wiki has no such page. See [About this fork](About-this-fork).

**What this is.** Guides for an AI that plays KSP through this bridge: which tool does which job, and the traps the
flights have found, in general words. They are kept in `wiki/AI-Guides/`, in the fork's wiki, so that the MCP server
offers one folder, `wiki/`, to any connected AI.

**What this is not.** Not a journal of a particular career or save. Not the bridge's own description of each tool
(`mcp/ksp_mcp.py`, which every AI gets when it connects; the wiki's [Tool reference](Tool-reference) shows the same text to people). Not the wiki's other pages, which describe the mod for
everyone (upstream's pages matched to this build, and pages of the fork's own); these guides say how to fly with it,
and link to those pages.

| Guide | Read it | What it holds |
| --- | --- | --- |
| [`bridge-tools.md`](bridge-tools) | before using a tool for something new | which tool for which job; the traps already hit, and what to do instead; the AI's time while it thinks |

## Keeping them in step

- **They describe the build in the game,** not code still to come: a tool or behaviour comes in with the release
  that brings it.
- **Short:** one screen per topic. A finding (F..) is named as plain text; a page of the wiki is linked by its file,
  as `../Limits.md`.
- **No link leaves `wiki/`:** packaged in the mod and served over MCP, only `wiki/` goes with them.

## History

| When | What |
| --- | --- |
| 2026-12-08 | This page's notes rewritten for readers of the fork. |
| 2026-12-03 | Written, and moved into `wiki/AI-Guides/` so that the MCP server can offer `wiki/` alone. |
