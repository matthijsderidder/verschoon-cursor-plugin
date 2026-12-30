---
name: Verschoon API - Contact requests
description: "Work with Verschoon Contact requests (ContactRequestsController, 7 endpoints) via the Verschoon MCP server: Requests sent through the contact form."
---

# Verschoon API - Contact requests

Requests sent through the contact form.

- **Controller:** `ContactRequestsController`
- **Base route:** `/ContactRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.
- **New requests:** `POST /ContactRequests` allows both anonymous and signed-in visitors to submit a new request. Reading, changing and deleting still require access. This plugin uses MCP with the signed-in account.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ContactRequests` | `contact_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all contact requests you are allowed to see with `GET /ContactRequests`. |
| `POST` | `/ContactRequests` | `contact_requests_create` | - | `ContactRequest` (required: `name`, `email`, `subject`) | Create add a new contact request with `POST /ContactRequests`. |
| `PUT` | `/ContactRequests` | `contact_requests_update` | - | `ContactRequest` (required: `name`, `email`, `subject`) | Update save changes to an existing contact request with `PUT /ContactRequests`. You need write access. |
| `GET` | `/ContactRequests/{id}` | `contact_requests_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single contact request by its id with `GET /ContactRequests/{id}`. If the contact request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ContactRequests/{id}` | `contact_requests_delete` | `id` (path, required) | - | Delete remove a contact request with `DELETE /ContactRequests/{id}`. You need delete access. Where contact requests support it, the contact request is only marked as deleted and can be restored later. |
| `GET` | `/ContactRequests/Search/{query}` | `contact_requests_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find contact requests by name with `GET /ContactRequests/Search/{query}`. |
| `POST` | `/ContactRequests/{id}/restore` | `contact_requests_restore` | `id` (path, required) | - | Restore bring back a deleted contact request with `POST /ContactRequests/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
