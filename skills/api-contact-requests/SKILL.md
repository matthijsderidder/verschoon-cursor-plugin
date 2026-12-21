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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ContactRequests` | `get_contact_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all contact requests you are allowed to see with `GET /ContactRequests`. |
| `POST` | `/ContactRequests` | `post_contact_requests` | - | `ContactRequest` (required: `name`, `email`, `subject`) | Create add a new contact request with `POST /ContactRequests`. |
| `PUT` | `/ContactRequests` | `put_contact_requests` | - | `ContactRequest` (required: `name`, `email`, `subject`) | Update save changes to an existing contact request with `PUT /ContactRequests`. You need write access. |
| `GET` | `/ContactRequests/{id}` | `get_contact_requests_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single contact request by its id with `GET /ContactRequests/{id}`. If the contact request does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ContactRequests/{id}` | `delete_contact_requests_by_id` | `id` (path, required) | - | Delete remove a contact request with `DELETE /ContactRequests/{id}`. You need delete access. Where contact requests support it, the contact request is only marked as deleted and can be restored later. |
| `GET` | `/ContactRequests/Search/{query}` | `get_contact_requests_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find contact requests by name with `GET /ContactRequests/Search/{query}`. |
| `POST` | `/ContactRequests/{id}/restore` | `post_contact_requests_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted contact request with `POST /ContactRequests/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
