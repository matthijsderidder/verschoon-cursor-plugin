---
name: Verschoon API - Join requests
description: "Work with Verschoon Join requests (JoinRequestsController, 7 endpoints) via the Verschoon MCP server: Requests to join."
---

# Verschoon API - Join requests

Requests to join.

- **Controller:** `JoinRequestsController`
- **Base route:** `/JoinRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.
- **Postcodes:** Dutch postcodes are stored in compact form, without a space and in upper case (for example `1234AB`). The API and MCP normalize postcodes and return them as stored. Show them to the user as `1234 AB`.
- **New requests:** `POST /JoinRequests` allows both anonymous and signed-in visitors to submit a new request. Reading, changing and deleting still require access. This plugin uses MCP with the signed-in account.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/JoinRequests` | `join_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all join requests you are allowed to see with `GET /JoinRequests`. |
| `POST` | `/JoinRequests` | `join_requests_create` | - | `JoinRequest` (required: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Create add a new join request with `POST /JoinRequests`. |
| `PUT` | `/JoinRequests` | `join_requests_update` | - | `JoinRequest` (required: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Update save changes to an existing join request with `PUT /JoinRequests`. You need write access. |
| `GET` | `/JoinRequests/{id}` | `join_requests_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single join request by its id with `GET /JoinRequests/{id}`. If the join request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/JoinRequests/{id}` | `join_requests_delete` | `id` (path, required) | - | Delete remove a join request with `DELETE /JoinRequests/{id}`. You need delete access. Where join requests support it, the join request is only marked as deleted and can be restored later. |
| `GET` | `/JoinRequests/Search/{query}` | `join_requests_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find join requests by name with `GET /JoinRequests/Search/{query}`. |
| `POST` | `/JoinRequests/{id}/restore` | `join_requests_restore` | `id` (path, required) | - | Restore bring back a deleted join request with `POST /JoinRequests/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-groups`
- `api-share-invitations`
