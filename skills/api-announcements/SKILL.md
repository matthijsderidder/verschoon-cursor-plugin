---
name: Verschoon API - Announcements
description: "Work with Verschoon Announcements (AnouncementsController, 7 endpoints) via the Verschoon MCP server: Announcements shown to users. The route keeps the original spelling, Anouncements."
---

# Verschoon API - Announcements

Announcements shown to users. The route keeps the original spelling, Anouncements.

- **Controller:** `AnouncementsController`
- **Base route:** `/Anouncements`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Spelling note:** the controller, route (`/Anouncements`), and MCP tool names (`*_anouncements*`) use a single `n` (`Anouncements`). Always call the exact MCP tool names listed below.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Anouncements` | `anouncements_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all announcements you are allowed to see with `GET /Anouncements`. |
| `POST` | `/Anouncements` | `anouncements_create` | - | `Anouncement` (required: `title`) | Create add a new announcement with `POST /Anouncements`. |
| `PUT` | `/Anouncements` | `anouncements_update` | - | `Anouncement` (required: `title`) | Update save changes to an existing announcement with `PUT /Anouncements`. You need write access. |
| `GET` | `/Anouncements/{id}` | `anouncements_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single announcement by its id with `GET /Anouncements/{id}`. If the announcement does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Anouncements/{id}` | `anouncements_delete` | `id` (path, required) | - | Delete remove an announcement with `DELETE /Anouncements/{id}`. You need delete access. Where announcements support it, the announcement is only marked as deleted and can be restored later. |
| `GET` | `/Anouncements/Search/{query}` | `anouncements_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find announcements by title with `GET /Anouncements/Search/{query}`. |
| `POST` | `/Anouncements/{id}/restore` | `anouncements_restore` | `id` (path, required) | - | Restore bring back a deleted announcement with `POST /Anouncements/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-message-templates`
- `api-notifications`
