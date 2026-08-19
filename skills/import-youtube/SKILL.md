---
name: import-youtube
description: Import a YouTube playlist into the user's MyLynko library and a collection. Use when the user pastes a YouTube playlist URL or asks to save a playlist.
---

# Import a YouTube playlist

1. Confirm the playlist URL contains a `list=` parameter.
2. `mylynko_list_collections` if they named an existing folder.
3. `mylynko_import_youtube_playlist` with `playlistUrl` and either `collectionId` or `collectionName`.

This saves each video as a library item. Do not re-save the same playlist unless the user asks.
