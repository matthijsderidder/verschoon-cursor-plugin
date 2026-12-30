---
name: Verschoon API - Absences
description: "Work with Verschoon Absences (AbsencesController, 8 endpoints) via the Verschoon MCP server: Absences recorded for a location."
---

# Verschoon API - Absences

Absences recorded for a location.

- **Controller:** `AbsencesController`
- **Base route:** `/Absences`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Absences` | `absences_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all absences you are allowed to see with `GET /Absences`. |
| `POST` | `/Absences` | `absences_create` | - | `Absence` (required: `name`, `locationId`) | Create add a new absence with `POST /Absences`. |
| `PUT` | `/Absences` | `absences_update` | - | `Absence` (required: `name`, `locationId`) | Update save changes to an existing absence with `PUT /Absences`. You need write access. |
| `GET` | `/Absences/ByLocation/{locationId}` | `absences_get_by_location` | `locationId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the absences of a location (`GET /Absences/ByLocation/{locationId}`). |
| `GET` | `/Absences/{id}` | `absences_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single absence by its id with `GET /Absences/{id}`. If the absence does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Absences/{id}` | `absences_delete` | `id` (path, required) | - | Delete remove an absence with `DELETE /Absences/{id}`. You need delete access. Where absences support it, the absence is only marked as deleted and can be restored later. |
| `GET` | `/Absences/Search/{query}` | `absences_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find absences by name with `GET /Absences/Search/{query}`. |
| `POST` | `/Absences/{id}/restore` | `absences_restore` | `id` (path, required) | - | Restore bring back a deleted absence with `POST /Absences/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-persons`
- `api-locations`
