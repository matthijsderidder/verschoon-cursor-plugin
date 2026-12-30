---
name: Verschoon API - Sync
description: "Work with Verschoon Sync (SyncController, 1 endpoints) via the Verschoon MCP server: Fetch non-expired synchronization events for the signed-in user after a given sequence id."
---

# Verschoon API - Sync

Fetch non-expired synchronization events for the signed-in user after a given sequence id.

- **Controller:** `SyncController`
- **Base route:** `/Sync`
- **Scopes & authorization:** `api.read` (`GET`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Sync` | `sync_get_events` | `after` (query), `take` (query) | - | Returns non-expired synchronization events for the signed-in user with sequence id greater than after. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-users`
- `api-notifications`
