---
name: Verschoon API - Slugs
description: "Work with Verschoon Slugs (SlugsController, 7 endpoints) via the Verschoon MCP server: Slugs: short, readable names used in URLs."
---

# Verschoon API - Slugs

Slugs: short, readable names used in URLs.

- **Controller:** `SlugsController`
- **Base route:** `/Slugs`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Slugs` | `get_slugs` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all slugs you are allowed to see with `GET /Slugs`. |
| `POST` | `/Slugs` | `post_slugs` | - | `Slug` (required: `name`, `path`, `url`) | Create add a new slug with `POST /Slugs`. |
| `PUT` | `/Slugs` | `put_slugs` | - | `Slug` (required: `name`, `path`, `url`) | Update save changes to an existing slug with `PUT /Slugs`. You need write access. |
| `GET` | `/Slugs/{id}` | `get_slugs_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single slug by its id with `GET /Slugs/{id}`. If the slug does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Slugs/{id}` | `delete_slugs_by_id` | `id` (path, required) | - | Delete remove a slug with `DELETE /Slugs/{id}`. You need delete access. Where slugs support it, the slug is only marked as deleted and can be restored later. |
| `GET` | `/Slugs/Search/{query}` | `get_slugs_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find slugs by name with `GET /Slugs/Search/{query}`. |
| `POST` | `/Slugs/{id}/restore` | `post_slugs_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted slug with `POST /Slugs/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
- `api-projects`
