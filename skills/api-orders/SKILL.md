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
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Orders` | `orders_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all orders you are allowed to see with `GET /Orders`. |
| `POST` | `/Orders` | `orders_create` | - | `Order` | Create add a new order with `POST /Orders`. |
| `PUT` | `/Orders` | `orders_update` | - | `Order` | Update save changes to an existing order with `PUT /Orders`. You need write access. |
| `GET` | `/Orders/{id}` | `orders_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single order by its id with `GET /Orders/{id}`. If the order does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Orders/{id}` | `orders_delete` | `id` (path, required) | - | Delete remove a order with `DELETE /Orders/{id}`. You need delete access. Where orders support it, the order is only marked as deleted and can be restored later. |
| `POST` | `/Orders/{id}/restore` | `orders_restore` | `id` (path, required) | - | Restore bring back a deleted order with `POST /Orders/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.
