---
name: command-center
description: Use MyLynko as a natural-language command center from Cursor, Claude, or ChatGPT. Resolve people and collections, find links across the library, shared folders, and chat, then open one high-confidence match or show a picker. Use when the user asks to find, open, file, or summarize a link by person, folder, chat, or meeting — without inventing items.
---

# MyLynko command center

The host (Cursor, Claude, ChatGPT) does the language understanding. MyLynko tools take **structured filters**, not canned phrases. Do not maintain a regex or keyword list of commands.

The user is connected via OAuth. Only return items they can already access (owned library, shared collections, chats they belong to). Never search all users.

## Flow

1. **Classify intent** from the ask: `open` | `show` | `file` | `summarize`.
2. **Resolve names** before searching:
   - Person → `mylynko_resolve_person` `{ name }`
   - Folder → `mylynko_resolve_collection` `{ query }`
   - If several candidates are close, **ask** which one. Do not guess.
3. **Retrieve** with `mylynko_find` using ids when you have them (`personId`, `collectionId`) plus structured filters (`topics`, `savedWithinDays`, `sources`, `contentTypes`, `origins`, `isUnread`, `hasDeal`, `commentedWithinDays`, `intent`).
4. **Act on confidence**:
   - `confidence === "high"` and intent is **open** → present the URL. Call `mylynko_open_link` with `itemId` when it is a saved item (records last accessed). Then tell the host to open that URL. The MCP server does not launch a browser.
   - Several matches, or `confidence` is medium/low → show a **picker** with origin badges (`Library` / `Shared` / `Chat`) using `matches[].origin`. Ask which one.
   - No match → ask a clarifying question (person, folder, or date). Read `clarification` when present.
5. **Writes** (`mylynko_add_to_collection`, `mylynko_create_collection`) only after the user has chosen a match.

Granular library search (`mylynko_search_links`) remains the engine for topic/date/source filters on the personal library. Prefer `mylynko_find` when the ask spans people, shared folders, chat, unread-from-others, deals, or a scheduled meeting URL.

## Filters (not phrases)

Map the user's meaning onto tool fields:

| Meaning | Tool fields |
|---|---|
| Someone by name | `resolve_person` then `personId` |
| A folder they share | `resolve_collection` then `collectionId` |
| Personal library only | `origins: ["library"]` |
| Shared folder items | `origins: ["shared_collection"]` |
| Chat | `origins: ["chat"]` (needs `chats:read`) |
| Recent saves | `savedWithinDays` |
| Unread / not opened | `isUnread: true` |
| Coupons / price | `hasDeal: true` |
| Recent comments | `commentedWithinDays` |
| Open it | `intent: "open"` |

Chat origin is omitted unless the OAuth grant includes `chats:read`. If find returns no chat matches and the user clearly meant a DM, say they need to reconnect and approve chat access.

## Picker

When listing options, include:

- Title and URL
- Origin badge
- Person name when present (`personName`)
- Collection or chat title (`collectionTitle`)
- Why it matched (`matchReasons`)

Do not open a URL until there is one high-confidence match or an explicit choice.

## Related skills

- **search-library** — topic/date/source search of the personal library
- **file-into-collection** — after a chosen match
- **account-insights** — totals, not retrieve
- **shop-with-mylynko** — checkout (confirm writes)
