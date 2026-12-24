---
name: Verschoon API - Orders
description: "Work with Verschoon Orders (OrdersController, 6 endpoints) via the Verschoon MCP server: Orders."
---

# Verschoon API - Orders

Orders.

- **Controller:** `OrdersController`
- **Base route:** `/Orders`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Backoffice data: only Administrators can see or change these records; other callers get an empty list or 403/404. Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Orders` | `get_orders` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all orders you are allowed to see with `GET /Orders`. |
| `POST` | `/Orders` | `post_orders` | - | `Order` | Create add a new order with `POST /Orders`. |
| `PUT` | `/Orders` | `put_orders` | - | `Order` | Update save changes to an existing order with `PUT /Orders`. You need write access. |
| `GET` | `/Orders/{id}` | `get_orders_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single order by its id with `GET /Orders/{id}`. If the order does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Orders/{id}` | `delete_orders_by_id` | `id` (path, required) | - | Delete remove a order with `DELETE /Orders/{id}`. You need delete access. Where orders support it, the order is only marked as deleted and can be restored later. |
| `POST` | `/Orders/{id}/restore` | `post_orders_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted order with `POST /Orders/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.
