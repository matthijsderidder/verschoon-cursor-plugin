---
name: Verschoon API - Routes
description: "Work with Verschoon Routes (RoutesController, 13 endpoints) via the Verschoon MCP server: Routes used for collecting bags."
---

# Verschoon API - Routes

Routes used for collecting bags.

- **Controller:** `RoutesController`
- **Base route:** `/Routes`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Routes` | `routes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all routes you are allowed to see with `GET /Routes`. |
| `POST` | `/Routes` | `routes_create` | - | `Route` (required: `name`) | Create add a new route with `POST /Routes`. |
| `PUT` | `/Routes` | `routes_update` | - | `Route` (required: `name`) | Update save changes to an existing route with `PUT /Routes`. You need write access. |
| `GET` | `/Routes/{id}` | `routes_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single route by its id with `GET /Routes/{id}`. If the route does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Routes/{id}` | `routes_delete` | `id` (path, required) | - | Delete remove a route with `DELETE /Routes/{id}`. You need delete access. Where routes support it, the route is only marked as deleted and can be restored later. |
| `GET` | `/Routes/Search/{query}` | `routes_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find routes by name with `GET /Routes/Search/{query}`. |
| `GET` | `/Routes/{id}/locations` | `routes_get_locations` | `id` (path, required) | - | The locations of this route (RouteLocation), ordered by SortOrder. Deleted locations are excluded. |
| `PUT` | `/Routes/{id}/locations/{locationId}` | `routes_put_location` | `id` (path, required), `locationId` (path, required) | `RouteLocationRelationRequest` | Adds a location to this route or changes its position in the route (administrators only). (RouteLocation) |
| `DELETE` | `/Routes/{id}/locations/{locationId}` | `routes_delete_location` | `id` (path, required), `locationId` (path, required) | - | Removes a location from this route (administrators only). (RouteLocation) |
| `GET` | `/Routes/{id}/vehicles` | `routes_get_vehicles` | `id` (path, required) | - | The vehicles of this route (RouteVehicle). Deleted vehicles are excluded. |
| `PUT` | `/Routes/{id}/vehicles/{vehicleId}` | `routes_put_vehicle` | `id` (path, required), `vehicleId` (path, required) | - | Links a vehicle to this route; does nothing when it is already linked (administrators only). (RouteVehicle) |
| `DELETE` | `/Routes/{id}/vehicles/{vehicleId}` | `routes_delete_vehicle` | `id` (path, required), `vehicleId` (path, required) | - | Unlinks a vehicle from this route (administrators only). (RouteVehicle) |
| `POST` | `/Routes/{id}/restore` | `routes_restore` | `id` (path, required) | - | Restore bring back a deleted route with `POST /Routes/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-trips`
- `api-vehicles`
- `api-locations`
- `api-collection-areas`
