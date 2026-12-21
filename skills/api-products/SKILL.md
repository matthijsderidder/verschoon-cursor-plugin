---
name: Verschoon API - Products
description: "Work with Verschoon Products (ProductsController, 8 endpoints) via the Verschoon MCP server: Products, each belonging to a product group."
---

# Verschoon API - Products

Products, each belonging to a product group.

- **Controller:** `ProductsController`
- **Base route:** `/Products`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Products` | `get_products` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all products you are allowed to see with `GET /Products`. |
| `POST` | `/Products` | `post_products` | - | `Product` (required: `name`, `productGroupId`) | Create add a new product with `POST /Products`. |
| `PUT` | `/Products` | `put_products` | - | `Product` (required: `name`, `productGroupId`) | Update save changes to an existing product with `PUT /Products`. You need write access. |
| `GET` | `/Products/ByGroup/{groupId}` | `get_products_by_group_by_group_id` | `groupId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the products of a group (`GET /Products/ByGroup/{groupId}`). |
| `GET` | `/Products/{id}` | `get_products_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single product by its id with `GET /Products/{id}`. If the product does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Products/{id}` | `delete_products_by_id` | `id` (path, required) | - | Delete remove a product with `DELETE /Products/{id}`. You need delete access. Where products support it, the product is only marked as deleted and can be restored later. |
| `GET` | `/Products/Search/{query}` | `get_products_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find products by name with `GET /Products/Search/{query}`. |
| `POST` | `/Products/{id}/restore` | `post_products_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted product with `POST /Products/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-product-groups`
- `api-stock-parts`
