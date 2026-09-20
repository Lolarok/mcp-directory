# 🔧 MCP Server Directory

Catalog of Model Context Protocol (MCP) servers — searchable, filterable, and always up to date.

## 🌐 Live Dashboard

👉 **https://lolarok.github.io/mcp-directory/**

## Features

- 25+ MCP servers catalogued
- Filter by category (Developer Tools, Database, Web, Cloud, AI/ML, etc.)
- Search by name, description, or provider
- Shows compatibility (Claude, Cursor, OpenClaw, etc.)
- Stars count from GitHub
- Status badges: Official, Verified, Community

## Categories

| Category | Count | Examples |
|----------|-------|----------|
| Developer Tools | 5 | GitHub, Git, Sequential Thinking |
| Database | 3 | PostgreSQL, SQLite, Redis |
| Web | 2 | Fetch, Puppeteer |
| Productivity | 3 | Slack, Gmail, Calendar |
| Cloud | 2 | AWS KB, Cloudflare |
| Communication | 3 | Gmail, Slack, Notion |

## Adding Servers

| [Statsnet](https://github.com/usenetstate/statsnet-mcp) | Background check any company in the world: registration, executives, courts and finances. Remote: `https://statsnet.co/mcp` |
Found an MCP server not listed here? Open an issue or PR with:
- `name`, `description`, `github` URL
- `provider`, `category`, `status`, `transport`
- `compatibility` array and `stars`

Data lives in `data.json`. The dashboard is a single `index.html` + `data.js`.
