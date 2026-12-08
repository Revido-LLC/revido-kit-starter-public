@AGENTS.md

## Code graph (graphify MCP)

The `graphify` MCP server (declared in `.mcp.json`) serves a code knowledge graph of the **revido** project's 13 repos at `https://graphify.revido.co/mcp/revido`. Use it for exact-symbol questions ("who calls `X`", "what does `Y` touch"). It matches names, not meaning, and has no call or import links between repos, so verify cross-repo claims in the source. It signs in with Revido OAuth the first time you use it.
