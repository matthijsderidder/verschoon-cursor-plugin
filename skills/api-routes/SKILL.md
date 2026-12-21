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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Routes` | `get_routes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all routes you are allowed to see with `GET /Routes`. |
| `POST` | `/Routes` | `post_routes` | - | `Route` (required: `name`) | Create add a new route with `POST /Routes`. |
| `PUT` | `/Routes` | `put_routes` | - | `Route` (required: `name`) | Update save changes to an existing route with `PUT /Routes`. You need write access. |
| `GET` | `/Routes/{id}` | `get_routes_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single route by its id with `GET /Routes/{id}`. If the route does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Routes/{id}` | `delete_routes_by_id` | `id` (path, required) | - | Delete remove a route with `DELETE /Routes/{id}`. You need delete access. Where routes support it, the route is only marked as deleted and can be restored later. |
| `GET` | `/Routes/Search/{query}` | `get_routes_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find routes by name with `GET /Routes/Search/{query}`. |
| `GET` | `/Routes/{id}/locations` | `get_routes_by_id_locations` | `id` (path, required) | - | The locations of this route (RouteLocation), ordered by SortOrder. Deleted locations are excluded. |
| `PUT` | `/Routes/{id}/locations/{locationId}` | `put_routes_by_id_locations_by_location_id` | `id` (path, required), `locationId` (path, required) | `RouteLocationRelationRequest` | Adds a location to this route or changes its position in the route (administrators only). (RouteLocation) |
| `DELETE` | `/Routes/{id}/locations/{locationId}` | `delete_routes_by_id_locations_by_location_id` | `id` (path, required), `locationId` (path, required) | - | Removes a location from this route (administrators only). (RouteLocation) |
| `GET` | `/Routes/{id}/vehicles` | `get_routes_by_id_vehicles` | `id` (path, required) | - | The vehicles of this route (RouteVehicle). Deleted vehicles are excluded. |
| `PUT` | `/Routes/{id}/vehicles/{vehicleId}` | `put_routes_by_id_vehicles_by_vehicle_id` | `id` (path, required), `vehicleId` (path, required) | `OwnerRelationRequest` | Links a vehicle to this route or changes whether the route owns the vehicle (administrators only). (RouteVehicle) |
| `DELETE` | `/Routes/{id}/vehicles/{vehicleId}` | `delete_routes_by_id_vehicles_by_vehicle_id` | `id` (path, required), `vehicleId` (path, required) | - | Unlinks a vehicle from this route (administrators only). (RouteVehicle) |
| `POST` | `/Routes/{id}/restore` | `post_routes_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted route with `POST /Routes/{id}/restore`. |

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
