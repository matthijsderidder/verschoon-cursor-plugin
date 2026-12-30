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
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Products` | `products_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all products you are allowed to see with `GET /Products`. |
| `POST` | `/Products` | `products_create` | - | `Product` (required: `name`, `productGroupId`) | Create add a new product with `POST /Products`. |
| `PUT` | `/Products` | `products_update` | - | `Product` (required: `name`, `productGroupId`) | Update save changes to an existing product with `PUT /Products`. You need write access. |
| `GET` | `/Products/ByGroup/{groupId}` | `products_get_by_brand` | `groupId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the products of a group (`GET /Products/ByGroup/{groupId}`). |
| `GET` | `/Products/{id}` | `products_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single product by its id with `GET /Products/{id}`. If the product does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Products/{id}` | `products_delete` | `id` (path, required) | - | Delete remove a product with `DELETE /Products/{id}`. You need delete access. Where products support it, the product is only marked as deleted and can be restored later. |
| `GET` | `/Products/Search/{query}` | `products_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find products by name with `GET /Products/Search/{query}`. |
| `POST` | `/Products/{id}/restore` | `products_restore` | `id` (path, required) | - | Restore bring back a deleted product with `POST /Products/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-product-groups`
- `api-stock-parts`
