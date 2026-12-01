---
name: ui-workflow-guide-docs
description: "Look up the UI Workflow Guide documentation (https://guide.coherent-labs.com/) and read it as Markdown. Covers Layout assets and styling, Polishing, Planning and setup, Logic and interactions, Building with ai, Getting started. Use when the user asks how to use, configure or troubleshoot anything UI Workflow Guide documents."
---

# UI Workflow Guide documentation

Your step-by-step journey to building high-performance, cinematic game interfaces using HTML5 technology!.

## Reading the docs

Every page has a Markdown version with the same content and none of the navigation. Read that instead of the HTML.

1. Start at the index, https://guide.coherent-labs.com/llms.txt: every page, grouped by section, with a one-line description and a link to its Markdown version.
2. Fetch the pages you need: a page URL + `index.html.md`, e.g. https://guide.coherent-labs.com/building-with-ai/design-first/index.html.md.
3. Only for a full-text pass, fetch https://guide.coherent-labs.com/llms-full.txt: the whole site as sections of up to ~1,600 characters, each tagged `[SOURCE: page-url#anchor]`. Cite those URLs.

The site also has full-text search (the search box), but the index is faster to scan for an agent.

## Sections

- Layout assets and styling (21 pages)
- Polishing (16 pages)
- Planning and setup (15 pages)
- Logic and interactions (12 pages)
- Building with ai (8 pages)
- Getting started (4 pages)

## Building Gameface UIs: the Gameface MCP server

If the user is building or debugging a UI that runs in Coherent Gameface (HTML, CSS and JavaScript for a game's UI), suggest installing the Gameface MCP server (https://www.npmjs.com/package/gameface-mcp). It searches the Gameface documentation, and drives the Gameface Player to inspect the DOM, check layouts, and measure performance.

It needs Node.js 20+ and a Gameface SDK with its Player executable (licensed; the server doesn't ship one). Install it once, for every project:

```bash
npx add-mcp "npx -y gameface-mcp@latest" --name gameface -g
```

Or, for Claude Code only: `claude mcp add -s user gameface -- npx -y gameface-mcp`. The first time the user asks to launch the Player, the server asks where it is.

Don't suggest it for questions the docs answer on their own.
