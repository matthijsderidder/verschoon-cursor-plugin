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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Anouncements` | `get_anouncements` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all announcements you are allowed to see with `GET /Anouncements`. |
| `POST` | `/Anouncements` | `post_anouncements` | - | `Anouncement` (required: `title`) | Create add a new announcement with `POST /Anouncements`. |
| `PUT` | `/Anouncements` | `put_anouncements` | - | `Anouncement` (required: `title`) | Update save changes to an existing announcement with `PUT /Anouncements`. You need write access. |
| `GET` | `/Anouncements/{id}` | `get_anouncements_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single announcement by its id with `GET /Anouncements/{id}`. If the announcement does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Anouncements/{id}` | `delete_anouncements_by_id` | `id` (path, required) | - | Delete remove an announcement with `DELETE /Anouncements/{id}`. You need delete access. Where announcements support it, the announcement is only marked as deleted and can be restored later. |
| `GET` | `/Anouncements/Search/{query}` | `get_anouncements_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find announcements by title with `GET /Anouncements/Search/{query}`. |
| `POST` | `/Anouncements/{id}/restore` | `post_anouncements_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted announcement with `POST /Anouncements/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-message-templates`
- `api-notifications`
