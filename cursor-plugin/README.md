# MyLynko Cursor plugin

Save research, create collections, and file links into your MyLynko account from Cursor.

## Install

1. Copy this folder to `~/.cursor/plugins/local/mylynko/` (or symlink it).
2. Edit `mcp.json` and replace `YOUR_API_HOST` with your MyLynko API origin (the same host as `POST /mcp`). Example: `https://api.mylynko.com/mcp`.
3. Reload Cursor. On first tool use, complete OAuth in the browser and approve library scopes.

Alternatively, skip the plugin and add a remote MCP server in Cursor Settings → MCP:

```json
{
  "mcpServers": {
    "mylynko": {
      "url": "https://YOUR_API_HOST/mcp"
    }
  }
}
```

## Skills

Skills in `skills/` tell the agent when to call MCP tools. They do not duplicate backend logic.

| Skill | Use |
|---|---|
| save-research | Keep sources and write-ups after research |
| file-into-collection | Create folders / add items to existing collections |
| command-center | Find/open links by person, shared folder, or chat |
| search-library | Recall what you already saved; report match stats |
| account-insights | Library totals, unread, top tags/domains, most opened |
| organize-library | Tags, archive, rename |
| watch-link | Page-change monitors (`monitoring:write`) |
| import-youtube | Playlist import |
| shop-with-mylynko | Commerce tools (`commerce:*`); confirm checkout |

## Scopes

Default grant: `links:read links:write collections:read collections:write`.

Reconnect and approve `chats:read` for chat-origin find, plus extra scopes for sharing, monitoring, or shopping.
