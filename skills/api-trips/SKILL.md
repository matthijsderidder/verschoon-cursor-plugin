---
name: Verschoon API - Trips
description: "Work with Verschoon Trips (TripsController, 20 endpoints) via the Verschoon MCP server: Collection trips: planning, starting, finishing, cancelling, and managing trip stops."
---

# Verschoon API - Trips

Collection trips: planning, starting, finishing, cancelling, and managing trip stops.

- **Controller:** `TripsController`
- **Base route:** `/Trips`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Trips` | `get_trips` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List all trips you are allowed to see. |
| `POST` | `/Trips` | `post_trips` | - | `Trip` (required: `name`, `status`, `plannedStart`, `vehicleId`, `driverId`, `bagCapacity`) | Create a new trip. |
| `PUT` | `/Trips` | `put_trips` | - | `Trip` (required: `name`, `status`, `plannedStart`, `vehicleId`, `driverId`, `bagCapacity`) | Update an existing trip (requires write access). |
| `GET` | `/Trips/{id}` | `get_trips_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get a single trip by its id (returns 404 if not found or no access). |
| `DELETE` | `/Trips/{id}` | `delete_trips_by_id` | `id` (path, required) | - | Soft-delete a trip (requires delete access). |
| `GET` | `/Trips/Search/{query}` | `get_trips_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search trips by text query. |
| `GET` | `/Trips/Driver/{personId}` | `get_trips_driver_by_person_id` | `personId` (path, required), `from` (query), `to` (query), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter trips assigned to a specific driver (person). |
| `GET` | `/Trips/Vehicle/{vehicleId}` | `get_trips_vehicle_by_vehicle_id` | `vehicleId` (path, required), `from` (query), `to` (query), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter trips assigned to a specific vehicle. |
| `POST` | `/Trips/{id}/restore` | `post_trips_by_id_restore` | `id` (path, required) | - | Restore a soft-deleted trip. |
| `POST` | `/Trips/Plan` | `post_trips_plan` | - | `TripPlanRequest` | Plan a new trip from a route or schedule. |
| `POST` | `/Trips/{id}/Start` | `post_trips_by_id_start` | `id` (path, required) | - | Mark a trip as started. |
| `POST` | `/Trips/{id}/Finish` | `post_trips_by_id_finish` | `id` (path, required) | - | Mark a trip as finished. |
| `POST` | `/Trips/{id}/Cancel` | `post_trips_by_id_cancel` | `id` (path, required) | - | Cancel a trip. |
| `GET` | `/Trips/{id}/Stops` | `get_trips_by_id_stops` | `id` (path, required) | - | List all stops belonging to a trip. |
| `POST` | `/Trips/{id}/Stops` | `post_trips_by_id_stops` | `id` (path, required) | `TripStop` (required: `tripId`, `locationId`, `sortOrder`, `type`, `status`, `plannedBags`...) | Add a stop to a trip. |
| `PUT` | `/Trips/{id}/Stops/{stopId}` | `put_trips_by_id_stops_by_stop_id` | `id` (path, required), `stopId` (path, required) | `TripStop` (required: `tripId`, `locationId`, `sortOrder`, `type`, `status`, `plannedBags`...) | Update a stop on a trip. |
| `DELETE` | `/Trips/{id}/Stops/{stopId}` | `delete_trips_by_id_stops_by_stop_id` | `id` (path, required), `stopId` (path, required) | - | Remove a stop from a trip. |
| `POST` | `/Trips/{id}/Stops/{stopId}/Complete` | `post_trips_by_id_stops_by_stop_id_complete` | `id` (path, required), `stopId` (path, required) | JSON body | Mark a trip stop as completed. |
| `GET` | `/Trips/my-stops` | `get_trips_my_stops` | `from` (query), `to` (query), `locationId` (query), `skip` (query), `take` (query) | - | Planned and past pickups (trip stops, `TripPickup`) at your own locations, for an agenda. Does not contain the driver or the other stops of the trip. |
| `GET` | `/Trips/my-pickup-days` | `get_trips_my_pickup_days` | `from` (query), `to` (query), `locationId` (query) | - | The pickup days (`PickupDay`) at your own locations between two dates (both inclusive): projected from the pickup schedule (collection area, location overrides, interval), scheduled by a trip, or extra pickups requested for a day, with absences, pickup choices and announcements. Without dates, the current month is returned. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-routes`
- `api-vehicles`
- `api-persons`
- `api-locations`
- `api-pickup-overrides`
- `api-calendar`
