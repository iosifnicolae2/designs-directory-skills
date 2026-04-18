---
name: designs-directory-mcp
version: 0.1.0
description: Install the designs.directory MCP server — a community gallery of design systems built with Claude — as a read-only tool your agent can search and fetch from.
type: install
---

# designs.directory MCP server

Wires the designs.directory MCP server into the current agent's MCP
client. The server is read-only, requires no authentication, and exposes
four tools for searching and fetching design systems from
https://designs.directory.

## Endpoint

```
https://designs.directory/api/mcp
```

Transport: MCP Streamable HTTP, protocol version `2025-06-18`.

## Tools

- `search_designs({ query, limit })` — FTS5 search across the gallery
- `list_recent_designs({ limit })` — newest-first discovery feed
- `get_design({ id })` — full detail (previews, README, zip)
- `list_curated_searches()` — admin-pinned queries

## Install — pick the client

### Claude Code

```
claude mcp add --transport http designs-directory https://designs.directory/api/mcp
```

### Claude Desktop

Merge into the user's config (Settings → Developer → Edit Config), then restart:

```json
{
  "mcpServers": {
    "designs-directory": {
      "transport": { "type": "http", "url": "https://designs.directory/api/mcp" }
    }
  }
}
```

### Cursor

Merge into `~/.cursor/mcp.json`, then restart Cursor:

```json
{
  "mcpServers": {
    "designs-directory": {
      "url": "https://designs.directory/api/mcp",
      "transport": "http"
    }
  }
}
```

## Verify

After install, the agent should list `designs-directory` with four
tools. Call `list_recent_designs` with `limit: 3` — the JSON response
carries titles, ids, and preview URLs. No tokens required.
