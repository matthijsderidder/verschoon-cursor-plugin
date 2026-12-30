---
name: Verschoon API - Collection areas
description: "Work with Verschoon Collection areas (CollectionAreasController, 7 endpoints) via the Verschoon MCP server: The areas in which bags are collected."
---

# Verschoon API - Collection areas

The areas in which bags are collected.

- **Controller:** `CollectionAreasController`
- **Base route:** `/CollectionAreas`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/CollectionAreas` | `collection_areas_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all collection areas you are allowed to see with `GET /CollectionAreas`. |
| `POST` | `/CollectionAreas` | `collection_areas_create` | - | `CollectionArea` (required: `name`, `zipCodeNumbers`, `city`) | Create add a new collection area with `POST /CollectionAreas`. |
| `PUT` | `/CollectionAreas` | `collection_areas_update` | - | `CollectionArea` (required: `name`, `zipCodeNumbers`, `city`) | Update save changes to an existing collection area with `PUT /CollectionAreas`. You need write access. |
| `GET` | `/CollectionAreas/{id}` | `collection_areas_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single collection area by its id with `GET /CollectionAreas/{id}`. If the collection area does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/CollectionAreas/{id}` | `collection_areas_delete` | `id` (path, required) | - | Delete remove a collection area with `DELETE /CollectionAreas/{id}`. You need delete access. Where collection areas support it, the collection area is only marked as deleted and can be restored later. |
| `GET` | `/CollectionAreas/Search/{query}` | `collection_areas_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find collection areas by name with `GET /CollectionAreas/Search/{query}`. |
| `POST` | `/CollectionAreas/{id}/restore` | `collection_areas_restore` | `id` (path, required) | - | Restore bring back a deleted collection area with `POST /CollectionAreas/{id}/restore`. |

## Fields

- **municipalityName**: the municipality of the collection area (optional).

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-routes`
- `api-locations`
