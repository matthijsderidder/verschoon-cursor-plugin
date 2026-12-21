---
name: Verschoon API - Product groups
description: "Work with Verschoon Product groups (ProductGroupsController, 7 endpoints) via the Verschoon MCP server: Groups of products."
---

# Verschoon API - Product groups

Groups of products.

- **Controller:** `ProductGroupsController`
- **Base route:** `/ProductGroups`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ProductGroups` | `get_product_groups` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all product groups you are allowed to see with `GET /ProductGroups`. |
| `POST` | `/ProductGroups` | `post_product_groups` | - | `ProductGroup` (required: `name`) | Create add a new product group with `POST /ProductGroups`. |
| `PUT` | `/ProductGroups` | `put_product_groups` | - | `ProductGroup` (required: `name`) | Update save changes to an existing product group with `PUT /ProductGroups`. You need write access. |
| `GET` | `/ProductGroups/{id}` | `get_product_groups_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single product group by its id with `GET /ProductGroups/{id}`. If the product group does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ProductGroups/{id}` | `delete_product_groups_by_id` | `id` (path, required) | - | Delete remove a product group with `DELETE /ProductGroups/{id}`. You need delete access. Where product groups support it, the product group is only marked as deleted and can be restored later. |
| `GET` | `/ProductGroups/Search/{query}` | `get_product_groups_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find product groups by name with `GET /ProductGroups/Search/{query}`. |
| `POST` | `/ProductGroups/{id}/restore` | `post_product_groups_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted product group with `POST /ProductGroups/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-products`
