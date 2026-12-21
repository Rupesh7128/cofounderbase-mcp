# Cofounderbase MCP server

Search **3,066 evidence-checked AI automation agencies** (n8n, Make, Zapier, Retool, voice agents, chatbots, RAG, internal tools) by need, tool, country and budget, from any MCP client.

- **Endpoint (Streamable HTTP, no auth, free):** `https://www.cofounderbase.com/api/mcp/`
- **Docs & live demo:** https://www.cofounderbase.com/mcp/
- **Official MCP Registry:** `io.github.Rupesh7128/cofounderbase`

This is a hosted (remote) server. There is nothing to install or run locally; this repo holds the metadata and install instructions.

## One-click install

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=cofounderbase&config=eyJ1cmwiOiJodHRwczovL3d3dy5jb2ZvdW5kZXJiYXNlLmNvbS9hcGkvbWNwLyJ9)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=cofounderbase&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//www.cofounderbase.com/api/mcp/%22%7D)

## Install

**Claude (web/desktop):** Settings → Connectors → *Add custom connector* → name `Cofounderbase`, URL `https://www.cofounderbase.com/api/mcp/`, no auth.

**ChatGPT:** Settings → Apps & Connectors → Advanced → enable *Developer mode*, then *Create* → MCP server URL `https://www.cofounderbase.com/api/mcp/`, Authentication: *No authentication*.

**Claude Code:**
```bash
claude mcp add --transport http cofounderbase https://www.cofounderbase.com/api/mcp/
```

**Cursor** (`~/.cursor/mcp.json`):
```json
{ "mcpServers": { "cofounderbase": { "url": "https://www.cofounderbase.com/api/mcp/" } } }
```

**VS Code:**
```bash
code --add-mcp '{"name":"cofounderbase","type":"http","url":"https://www.cofounderbase.com/api/mcp/"}'
```

**stdio-only clients:** `npx -y mcp-remote https://www.cofounderbase.com/api/mcp/`

## Tools

Finding agencies:

| Tool | What it does |
|---|---|
| `search_agencies` | Ranked agencies for a plain-English need; optional `city`, `country`, `service`, `tool`, `budget` and `verified_only` filters |
| `match_agencies` | 5 best-fit agencies for a project brief, each with a one-line reason |
| `top_agencies` | Highest-scored agencies for a use case, tool or country |
| `get_agency` | Public profile: location, Verified flag, tools, use cases, industries, services, published prices, case studies, score |
| `get_agency_evidence` | The facts behind an agency's Cofounderbase Score, with source links and check dates |
| `get_agency_reviews` | Published client reviews of one agency |
| `request_intro` | Asks Cofounderbase to introduce the user to up to 5 agencies (only on explicit request with the user's own name and email) |

The server also has tools for client reviews, the free Cofounderbase Awards 2026 (nominations, nominees, voting, share assets), and for agencies to list, claim and manage their own listing. Rankings use fit and Cofounderbase Score only; payment never changes the order.

Example prompt: *"Find n8n agencies in the UK that build voice agents under $5k."*

## Test

```bash
curl -s https://www.cofounderbase.com/api/mcp/ -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"top_agencies","arguments":{"category":"Voice agents","limit":3}}}'
```

Open dataset of the directory: [Rupesh7128/cofounderbase-ai-agency-dataset](https://github.com/Rupesh7128/cofounderbase-ai-agency-dataset) · [llms.txt](https://www.cofounderbase.com/llms.txt)

## License
MIT (this repo's docs/metadata). Data © Cofounderbase.
