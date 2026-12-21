---
name: Verschoon API - Stock parts
description: "Work with Verschoon Stock parts (StockPartsController, 7 endpoints) via the Verschoon MCP server: Parts kept in stock."
---

# Verschoon API - Stock parts

Parts kept in stock.

- **Controller:** `StockPartsController`
- **Base route:** `/StockParts`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/StockParts/{id}` | `get_stock_parts_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single stock part by its id with `GET /StockParts/{id}`. If the stock part does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/StockParts/{id}` | `delete_stock_parts_by_id` | `id` (path, required) | - | Delete remove a stock part with `DELETE /StockParts/{id}`. You need delete access. Where stock parts support it, the stock part is only marked as deleted and can be restored later. |
| `GET` | `/StockParts/Search/{query}` | `get_stock_parts_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find stock parts by name with `GET /StockParts/Search/{query}`. |
| `POST` | `/StockParts` | `post_stock_parts` | - | `StockPart` (required: `name`, `size`, `baseColor`, `accentColor`, `footColor`, `count`) | Create add a new stock part with `POST /StockParts`. |
| `PUT` | `/StockParts` | `put_stock_parts` | - | `StockPart` (required: `name`, `size`, `baseColor`, `accentColor`, `footColor`, `count`) | Update save changes to an existing stock part with `PUT /StockParts`. You need write access. |
| `GET` | `/StockParts` | `get_stock_parts` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all stock parts you are allowed to see with `GET /StockParts`. |
| `POST` | `/StockParts/{id}/restore` | `post_stock_parts_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted stock part with `POST /StockParts/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-products`
