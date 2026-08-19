---
name: account-insights
description: Pull stats and analytics from the connected MyLynko account. Use when the user asks how many links they have, unread/favorites, top tags or domains, most opened items, collection sizes, or for a library overview.
---

# Account insights from MyLynko

Use these tools whenever the user wants **numbers or an overview** of the connected account, not just a list of URLs.

## When to call which tool

| User ask | Tool |
|---|---|
| How big is my library? Unread? Favorites? Notes? What did I save this week? | `mylynko_account_stats` |
| What's in folder X? How many items? Top tags in that collection? | `mylynko_list_collections` then `mylynko_collection_stats` |
| Most clicked / opened / recently used | `mylynko_top_items` (`sortBy`: `clicks`, `opens`, `recent`, `accessed`) |
| Results for a topic, plus counts | `mylynko_search_links` and report the `stats` object |

## Workflow

1. Call `mylynko_account_stats` first for overview questions. Summarize totals, recent activity, top tags/domains, and the `topItems` list.
2. If they name a folder, list collections, then `mylynko_collection_stats` with that `collectionId`. Never invent collection ids.
3. For "show me the actual links", follow with `mylynko_search_links` or `mylynko_top_items` and quote titles + URLs.
4. If `truncated` is true, say the numbers are from a sample of the library (up to about 1,000 items), not a guaranteed exact total.

## How to answer

Lead with stats, then evidence:

- "You have **N** saved items (**U** unread, **F** favorites) across **C** collections."
- Mention `savedLast7Days` / `savedLast30Days` and `totalClicks` / `totalOpens` when talking about activity.
- List top tags and domains as the shape of the library.
- Cite a few `topItems` with click/open counts.

Do not dump raw JSON. Do not claim analytics the tools did not return.
