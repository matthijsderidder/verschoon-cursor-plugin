---
name: Verschoon API - Pick-up requests
description: "Work with Verschoon Pick-up requests (PickupRequestsController, 7 endpoints) via the Verschoon MCP server: Requests to have bags picked up."
---

# Verschoon API - Pick-up requests

Requests to have bags picked up.

- **Controller:** `PickupRequestsController`
- **Base route:** `/PickupRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PickupRequests` | `get_pickup_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all pick-up requests you are allowed to see with `GET /PickupRequests`. |
| `POST` | `/PickupRequests` | `post_pickup_requests` | - | `PickupRequest` (required: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Create add a new pick-up request with `POST /PickupRequests`. |
| `PUT` | `/PickupRequests` | `put_pickup_requests` | - | `PickupRequest` (required: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Update save changes to an existing pick-up request with `PUT /PickupRequests`. You need write access. |
| `GET` | `/PickupRequests/{id}` | `get_pickup_requests_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pick-up request by its id with `GET /PickupRequests/{id}`. If the pick-up request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PickupRequests/{id}` | `delete_pickup_requests_by_id` | `id` (path, required) | - | Delete remove a pick-up request with `DELETE /PickupRequests/{id}`. You need delete access. Where pick-up requests support it, the pick-up request is only marked as deleted and can be restored later. |
| `GET` | `/PickupRequests/Search/{query}` | `get_pickup_requests_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find pick-up requests by name with `GET /PickupRequests/Search/{query}`. |
| `POST` | `/PickupRequests/{id}/restore` | `post_pickup_requests_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted pick-up request with `POST /PickupRequests/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-bag-requests`
- `api-routes`
- `api-trips`
- `api-locations`
- `api-pickup-overrides`
