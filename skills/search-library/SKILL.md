---
name: search-library
description: Search the connected MyLynko account with granular filters — dates, social/video types, topics, notes, transcripts, and tags. Use when the user asks what they saved, to recall a source, or for a filtered library query such as “videos about X from the last two weeks.”
---

# Search the MyLynko library

The user is connected via OAuth. Pull results from **their** account. Do not invent items they did not save.

## Granular requests

Translate natural language into `mylynko_search_links` filters. Example:

> Show me all the links I saved in the last two weeks that are social or video about photo shoots.

```
mylynko_search_links
  query: "photo shoots"
  topics: ["photography", "photoshoot"]
  contentTypes: ["social", "video"]
  savedWithinDays: 14
```

- `savedWithinDays` / `savedAfter` / `savedBefore` — when they saved it
- `contentTypes` — `social` (Instagram, TikTok, Twitter, Reddit) and `video` (YouTube and video posts). Use both when they ask for social **and** video.
- `sources` — a specific platform (`youtube`, `instagram`, …)
- `topics` — extra phrases so matches are not limited to one keyword
- `collectionId` / `tags` / `isFavorite` / `isRead` / `isArchived` when named

## How matching works

Results can match **even if the exact words are not in the title**. Each item includes `matchReasons` naming the field (`title`, `note`, `aiSummary`, `transcript`, `userTags`, `aiTags`, `description`, `semantic`).

1. Call `mylynko_search_links` with the filters above.
2. Read `stats` and `appliedFilters`, then lead with counts.
3. For each result, cite the title, URL, and **why it matched** (`matchReasons`).
4. If you need the full note, AI summary, or YouTube transcript, `mylynko_get_link`.
5. ChatGPT default Connectors: `search` then `fetch` (same matching; `search` includes stats).

## Rules

- Search MyLynko before claiming the user has not saved something.
- Prefer `sortBy: "relevance"` for topics, `"recent"` for latest saves, `"clicks"` / `"opens"` for what they use most.
- Do not fetch every item. Use filters + `stats` + a page of results.
- If `truncated` is true, say the scan was sampled.
- Whole-account questions (“how many unread?”) use **account-insights** (`mylynko_account_stats`).
- People, shared folders, chat, or “open this link” use **command-center** (`mylynko_resolve_person` / `mylynko_resolve_collection` / `mylynko_find` / `mylynko_open_link`). Do not guess among similar names.
