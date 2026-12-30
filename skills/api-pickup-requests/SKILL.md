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
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.
- **Postcodes:** Dutch postcodes are stored in compact form, without a space and in upper case (for example `1234AB`). The API and MCP normalize postcodes and return them as stored. Show them to the user as `1234 AB`.
- **New requests:** `POST /PickupRequests` allows both anonymous and signed-in visitors to submit a new request. Reading, changing and deleting still require access. This plugin uses MCP with the signed-in account.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PickupRequests` | `pickup_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all pick-up requests you are allowed to see with `GET /PickupRequests`. |
| `POST` | `/PickupRequests` | `pickup_requests_create` | - | `PickupRequest` (required: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Create add a new pick-up request with `POST /PickupRequests`. |
| `PUT` | `/PickupRequests` | `pickup_requests_update` | - | `PickupRequest` (required: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Update save changes to an existing pick-up request with `PUT /PickupRequests`. You need write access. |
| `GET` | `/PickupRequests/{id}` | `pickup_requests_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pick-up request by its id with `GET /PickupRequests/{id}`. If the pick-up request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PickupRequests/{id}` | `pickup_requests_delete` | `id` (path, required) | - | Delete remove a pick-up request with `DELETE /PickupRequests/{id}`. You need delete access. Where pick-up requests support it, the pick-up request is only marked as deleted and can be restored later. |
| `GET` | `/PickupRequests/Search/{query}` | `pickup_requests_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find pick-up requests by name with `GET /PickupRequests/Search/{query}`. |
| `POST` | `/PickupRequests/{id}/restore` | `pickup_requests_restore` | `id` (path, required) | - | Restore bring back a deleted pick-up request with `POST /PickupRequests/{id}/restore`. |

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
