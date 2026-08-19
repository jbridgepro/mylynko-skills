---
name: organize-library
description: Organize a MyLynko library with tags, archives, nested folders, and collection updates. Use when the user asks to tidy, retag, archive, or rename collections.
---

# Organize the MyLynko library

## Workflow

1. `mylynko_list_tags` to reuse existing tags.
2. `mylynko_search_links` to find items to change.
3. `mylynko_update_link` for note, tags, favorite, read, or archive. Prefer archive over delete.
4. `mylynko_list_collections` then `mylynko_update_collection` to rename or edit descriptions.
5. Nest new folders with `mylynko_create_collection` + `parentCollectionId`.

## Rules

- Do not hard-delete items. Archive with `isArchived: true`.
- Ask before bulk-archiving more than 10 items.
- Keep tag names short (existing 40-character limit).
