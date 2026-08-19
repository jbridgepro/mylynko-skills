# ChatGPT connector instructions

Add MyLynko as a Custom Connector (Developer Mode for the full `mylynko_*` tool set).

## Connection

1. ChatGPT → Settings → Connectors → add a custom MCP connector.
2. MCP server URL: `https://api.mylynko.com/mcp`
3. Complete OAuth. Approve at least `links:read`, `links:write`, `collections:read`, and `collections:write`.
4. Default Connectors UI requires tools named `search` and `fetch` — MyLynko exposes those.
5. Enable Developer Mode to call `mylynko_add_link`, `mylynko_save_note`, `mylynko_create_collection`, `mylynko_add_to_collection`, and the rest.

## Tool choice

- After research: save sources with `mylynko_add_link` / `mylynko_add_links`, then the write-up with `mylynko_save_note`. File into a collection (`mylynko_list_collections` → create if needed → pass `collectionId` or `mylynko_add_to_collection`).
- Recall saves: `search` then `fetch`, or `mylynko_search_links` then `mylynko_get_link`. Use `savedWithinDays`, `contentTypes` (`social`, `video`), and `topics` for filtered asks. Always read `stats` and `matchReasons` (notes, summaries, tags, and video text can match even when the title does not).
- People, shared folders, chat, or “open this”: follow **command-center** — `mylynko_resolve_person` / `mylynko_resolve_collection`, then `mylynko_find`. If `confidence` is high and intent is open, `mylynko_open_link` then open the returned URL in the host. If several matches, list them with origin (Library / Shared / Chat) and ask. Chat search needs the extra `chats:read` scope.
- Account overview ("how many unread?", "what's in my library?"): `mylynko_account_stats`. Folder totals: `mylynko_collection_stats`. Ranked items: `mylynko_top_items`.
- Do not invent collection ids. List first.
- Archive instead of deleting. Confirm before sharing a collection (`mylynko_share_collection`).
- Shopping tools require extra OAuth scopes and explicit confirmation before checkout.

Inbound email / SMS / the Chrome extension are separate save paths; do not try to operate them over MCP.
