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
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PailRequests` | `pail_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Pail requests you are allowed to see. |
| `POST` | `/PailRequests` | `pail_requests_create` | - | `PailRequest` (required: `locationId`) | Requests a new pail for a location, or swaps an existing pail when `existingPailId` is given (requires write access to the location). Administrators are notified. |
| `PUT` | `/PailRequests` | `pail_requests_update` | - | `PailRequest` (required: `locationId`) | Updates a pail request (requires write access to the location). Only administrators can change the state. |
| `GET` | `/PailRequests/{id}` | `pail_requests_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pail request by its id with `GET /PailRequests/{id}`. If the pail request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PailRequests/{id}` | `pail_requests_delete` | `id` (path, required) | - | Deletes a pail request (soft delete; requires delete access to the location). |
| `POST` | `/PailRequests/{id}/restore` | `pail_requests_restore` | `id` (path, required) | - | Restore bring back a deleted pail request with `POST /PailRequests/{id}/restore`. |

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
