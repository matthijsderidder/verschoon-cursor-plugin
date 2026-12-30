---
name: Verschoon API - Vehicles
description: "Work with Verschoon Vehicles (VehiclesController, 7 endpoints) via the Verschoon MCP server: Vehicles used for collecting bags."
---

# Verschoon API - Vehicles

Vehicles used for collecting bags.

- **Controller:** `VehiclesController`
- **Base route:** `/Vehicles`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Vehicles` | `vehicles_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all vehicles you are allowed to see with `GET /Vehicles`. |
| `POST` | `/Vehicles` | `vehicles_create` | - | `Vehicle` (required: `name`, `bagCapacity`, `type`, `ownership`) | Create add a new vehicle with `POST /Vehicles`. |
| `PUT` | `/Vehicles` | `vehicles_update` | - | `Vehicle` (required: `name`, `bagCapacity`, `type`, `ownership`) | Update save changes to an existing vehicle with `PUT /Vehicles`. You need write access. |
| `GET` | `/Vehicles/{id}` | `vehicles_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single vehicle by its id with `GET /Vehicles/{id}`. If the vehicle does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Vehicles/{id}` | `vehicles_delete` | `id` (path, required) | - | Delete remove a vehicle with `DELETE /Vehicles/{id}`. You need delete access. Where vehicles support it, the vehicle is only marked as deleted and can be restored later. |
| `GET` | `/Vehicles/Search/{query}` | `vehicles_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find vehicles by name with `GET /Vehicles/Search/{query}`. |
| `POST` | `/Vehicles/{id}/restore` | `vehicles_restore` | `id` (path, required) | - | Restore bring back a deleted vehicle with `POST /Vehicles/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-routes`
- `api-trips`
