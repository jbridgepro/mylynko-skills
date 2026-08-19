---
name: file-into-collection
description: File saved MyLynko links into an existing collection or create a nested folder. Use when the user wants to organize items into a collection, folder, or project.
---

# File into a MyLynko collection

## Workflow

1. `mylynko_list_collections` with `query` matching the folder name the user said.
2. If nothing matches, `mylynko_create_collection`. For a subfolder, pass `parentCollectionId` of the parent.
3. For a new URL, `mylynko_add_link` with `collectionId`.
4. For an already-saved item, `mylynko_add_to_collection` with `itemId` + `collectionId`.
5. Confirm with `mylynko_get_collection`.

## Rules

- Never guess collection ids. Always list or create first.
- Nested folders are one level deep. Smart collections cannot nest.
- Removing from a collection (`mylynko_remove_from_collection`) does not delete the library item.
