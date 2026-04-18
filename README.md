# designs-directory-skills

Open agent skills for [designs.directory](https://designs.directory) — a community gallery of design systems for your next project built with Claude.

## Install

```bash
npx skills add iosifnicolae2/designs-directory-skills
```

That single command wires up the designs.directory MCP server (read-only HTTP transport, no auth) into your MCP-aware agent — Claude Code, Claude Desktop, Cursor, OpenCode, Codex, and 40+ others.

After install, your agent can `search_designs`, `list_recent_designs`, `get_design`, and `list_curated_searches` against the live gallery at `https://designs.directory/api/mcp`.
