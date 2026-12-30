---
name: Verschoon API - Move requests
description: "Work with Verschoon Move requests (MoveRequestsController, 7 endpoints) via the Verschoon MCP server: Requests to move a location to a new address."
---

# Verschoon API - Move requests

Requests to move a location to a new address.

- **Controller:** `MoveRequestsController`
- **Base route:** `/MoveRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.
- **Postcodes:** Dutch postcodes are stored in compact form, without a space and in upper case (for example `1234AB`). The API and MCP normalize postcodes and return them as stored. Show them to the user as `1234 AB`.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/MoveRequests` | `move_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Move requests you are allowed to see. |
| `POST` | `/MoveRequests` | `move_requests_create` | - | `MoveRequest` (required: `currentLocationId`, `moveDate`, `zipCode`) | Requests to move a location to a new address (requires write access to the current location). The collection area is checked by the server and administrators are notified. |
| `PUT` | `/MoveRequests` | `move_requests_update` | - | `MoveRequest` (required: `currentLocationId`, `moveDate`, `zipCode`) | Updates a move request (requires write access to the current location). The collection area is checked again; only administrators can change the state and the new location. |
| `GET` | `/MoveRequests/check-address` | `move_requests_check_address` | `zipCode` (query), `addressNumber` (query), `addressAddition` (query) | - | Looks up an address and checks whether it is in an active collection area (`AddressCheckResult`: `resolved`, `street`, `city`, `inCollectionArea`, `collectionAreaName`). |
| `GET` | `/MoveRequests/{id}` | `move_requests_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single move request by its id with `GET /MoveRequests/{id}`. If the move request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/MoveRequests/{id}` | `move_requests_delete` | `id` (path, required) | - | Deletes a move request (soft delete; requires delete access to the location). |
| `POST` | `/MoveRequests/{id}/restore` | `move_requests_restore` | `id` (path, required) | - | Restore bring back a deleted move request with `POST /MoveRequests/{id}/restore`. |

## Fields (`MoveRequest`)

- `currentLocationId`, `moveDate`, `zipCode`, `addressNumber`, `addressAddition`, `addressStreet`, `city`.
- `newLocationId`: the new location, set by administrators.
- `inCollectionArea`: whether the new address is in an active collection area (checked by the server).
- `movePail`: whether the pail moves along; `notes`.
- `state` (`RequestState`): `NotSet`, `New`, `Paused`, `Accepted`, `Rejected`, `InProgress`, `Completed`; only administrators can change it.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
- `api-collection-areas`
- `api-pail-requests`
