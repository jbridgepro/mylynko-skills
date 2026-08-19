---
name: watch-link
description: Watch a saved MyLynko link for page or content changes. Use when the user wants monitoring, alerts, or to pause an existing monitor.
---

# Watch a MyLynko link

1. Resolve the item with `mylynko_search_links` or `mylynko_get_link`.
2. `mylynko_watch_link` with `itemId` and optional `checkFrequencyHours` (default 24).
3. List with `mylynko_list_monitors`. Pause with `mylynko_pause_monitor`.

Requires the `monitoring:write` OAuth scope. If the tool is missing from `tools/list`, tell the user to reconnect the MyLynko MCP app and approve monitoring.
