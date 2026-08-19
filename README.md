# MyLynko MCP skills

Public skill pack for **Cursor**, **Claude**, and **ChatGPT**. Connects those apps to your MyLynko library over MCP (OAuth). The MyLynko app itself stays private; this repo is only the installable playbooks and Cursor plugin.

Production MCP URL: `https://api.mylynko.com/mcp`

## Cursor

```bash
npx degit jbridgepro/mylynko-skills/cursor-plugin ~/.cursor/plugins/local/mylynko
```

Reload Cursor. On first tool use, complete OAuth and approve library scopes (`links:read`, `links:write`, `collections:read`, `collections:write`). Optional: reconnect for `chats:read` (chat search), sharing, monitoring, or shopping.

Or clone this repo and copy `cursor-plugin/` to `~/.cursor/plugins/local/mylynko/`.

## Claude

Clone this repo (or download the ZIP) and add the folders under `skills/` as project skills. Each folder is a `SKILL.md` playbook. Then add a custom connector pointed at `https://api.mylynko.com/mcp` and complete OAuth.

## ChatGPT

1. Settings → Connectors → custom MCP connector → `https://api.mylynko.com/mcp`
2. Complete OAuth.
3. Follow [`chatgpt/CONNECTOR.md`](chatgpt/CONNECTOR.md). Default UI uses `search` / `fetch`. Developer Mode unlocks `mylynko_*` tools.

## What’s in the box

| Path | Host |
|---|---|
| `cursor-plugin/` | Cursor plugin (`plugin.json`, `mcp.json`, skills) |
| `skills/` | Agent Skills for Cursor and Claude |
| `chatgpt/CONNECTOR.md` | ChatGPT connector instructions |

Skills describe *intents*. They do not hardcode command phrases. Writes go through the OAuth MCP server.

Source of truth lives in the MyLynko app repo (`packages/mcp-skills`, `packages/cursor-plugin-mylynko`). Maintainers republish with `scripts/publish-mcp-skills.sh`.
