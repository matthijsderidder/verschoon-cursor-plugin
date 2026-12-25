---
name: Verschoon API - Pail requests
description: "Work with Verschoon Pail requests (PailRequestsController, 6 endpoints) via the Verschoon MCP server: Requests for a new pail or to swap an existing pail at a location."
---

# Verschoon API - Pail requests

Requests for a new pail or to swap an existing pail at a location.

- **Controller:** `PailRequestsController`
- **Base route:** `/PailRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PailRequests` | `get_pail_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Pail requests you are allowed to see. |
| `POST` | `/PailRequests` | `post_pail_requests` | - | `PailRequest` (required: `locationId`) | Requests a new pail for a location, or swaps an existing pail when `existingPailId` is given (requires write access to the location). Administrators are notified. |
| `PUT` | `/PailRequests` | `put_pail_requests` | - | `PailRequest` (required: `locationId`) | Updates a pail request (requires write access to the location). Only administrators can change the state. |
| `GET` | `/PailRequests/{id}` | `get_pail_requests_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pail request by its id with `GET /PailRequests/{id}`. If the pail request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PailRequests/{id}` | `delete_pail_requests_by_id` | `id` (path, required) | - | Deletes a pail request (soft delete; requires delete access to the location). |
| `POST` | `/PailRequests/{id}/restore` | `post_pail_requests_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted pail request with `POST /PailRequests/{id}/restore`. |

## Fields (`PailRequest`)

- `locationId`: the location of the request.
- `existingPailId`: the pail to swap; empty for a new pail.
- `desiredCapacity`: the desired diaper capacity.
- `placement` (`PailPlacement`): `Indoor`, `Damp` or `Outdoor`.
- `notes`; `state` (`RequestState`): `NotSet`, `New`, `Paused`, `Accepted`, `Rejected`, `InProgress`, `Completed`; only administrators can change the state.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pails`
- `api-locations`
- `api-move-requests`
- `api-bag-requests`
