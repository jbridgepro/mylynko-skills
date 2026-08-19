---
name: save-research
description: Save researched URLs and write-ups into the user's MyLynko library and collections. Use after researching a topic, gathering sources, or when the user asks to keep findings in MyLynko.
---

# Save research to MyLynko

Use the MyLynko MCP tools. Do not invent item or collection ids.

## When to use

- The user wants research, sources, or notes stored in their MyLynko account.
- You just finished a research task and they ask to keep it.

## Workflow

1. `mylynko_list_collections` — find a matching folder by title. If none exists and they want one, `mylynko_create_collection` (pass `parentCollectionId` for a nested folder).
2. Save sources with `mylynko_add_link` (one URL) or `mylynko_add_links` (up to 20). Include a short `note`, reuse tags from `mylynko_list_tags`, and pass `collectionId`.
3. Save the write-up with `mylynko_save_note` (title + markdown body, optional `sourceUrls`). Do not send notes through `mylynko_add_link`.
4. If a link was saved but not filed, `mylynko_add_to_collection` with the returned `itemId`.

## Rules

- Confirm the collection title if several match.
- If filing into a collection fails, the item may already exist — retry with `mylynko_add_to_collection` using the returned `itemId`.
- Prefer existing tags over new ones.
