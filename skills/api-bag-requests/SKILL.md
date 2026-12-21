---
name: Verschoon API - Bag requests
description: "Work with Verschoon Bag requests (BagRequestsController, 7 endpoints) via the Verschoon MCP server: Requests for new bags."
---

# Verschoon API - Bag requests

Requests for new bags.

- **Controller:** `BagRequestsController`
- **Base route:** `/BagRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/BagRequests` | `get_bag_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all bag requests you are allowed to see with `GET /BagRequests`. |
| `POST` | `/BagRequests` | `post_bag_requests` | - | `BagRequest` (required: `locationId`) | Create add a new bag request with `POST /BagRequests`. |
| `PUT` | `/BagRequests` | `put_bag_requests` | - | `BagRequest` (required: `locationId`) | Update save changes to an existing bag request with `PUT /BagRequests`. You need write access. |
| `GET` | `/BagRequests/{id}` | `get_bag_requests_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single bag request by its id with `GET /BagRequests/{id}`. If the bag request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/BagRequests/{id}` | `delete_bag_requests_by_id` | `id` (path, required) | - | Delete remove a bag request with `DELETE /BagRequests/{id}`. You need delete access. Where bag requests support it, the bag request is only marked as deleted and can be restored later. |
| `GET` | `/BagRequests/Search/{query}` | `get_bag_requests_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find bag requests by notes with `GET /BagRequests/Search/{query}`. |
| `POST` | `/BagRequests/{id}/restore` | `post_bag_requests_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted bag request with `POST /BagRequests/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-bag-changes`
- `api-pickup-requests`
- `api-locations`
