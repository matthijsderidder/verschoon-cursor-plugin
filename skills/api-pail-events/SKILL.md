---
name: Verschoon API - Pail events
description: "Work with Verschoon Pail events (PailEventsController, 7 endpoints) via the Verschoon MCP server: Events reported by or recorded for pails."
---

# Verschoon API - Pail events

Events reported by or recorded for pails.

- **Controller:** `PailEventsController`
- **Base route:** `/PailEvents`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **Convenience MCP tool:** `get_pail_events` (convenience read-only list of recent events for one pail, newest first; note that the OpenAPI `GET /PailEvents` tool is named `pail_events_list`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PailEvents` | `pail_events_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all pail events you are allowed to see with `GET /PailEvents`. |
| `POST` | `/PailEvents` | `pail_events_create` | - | `PailEvent` (required: `pailId`) | Create add a new pail event with `POST /PailEvents`. |
| `PUT` | `/PailEvents` | `pail_events_update` | - | `PailEvent` (required: `pailId`) | Update save changes to an existing pail event with `PUT /PailEvents`. You need write access. |
| `GET` | `/PailEvents/ByPail/{pailId}` | `pail_events_get_by_pail` | `pailId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the pail events of a pail (`GET /PailEvents/ByPail/{pailId}`). |
| `GET` | `/PailEvents/{id}` | `pail_events_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pail event by its id with `GET /PailEvents/{id}`. If the pail event does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PailEvents/{id}` | `pail_events_delete` | `id` (path, required) | - | Delete remove a pail event with `DELETE /PailEvents/{id}`. You need delete access. Where pail events support it, the pail event is only marked as deleted and can be restored later. |
| `POST` | `/PailEvents/{id}/restore` | `pail_events_restore` | `id` (path, required) | - | Restore bring back a deleted pail event with `POST /PailEvents/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pails`
- `api-pail-commands`
- `api-bag-changes`
