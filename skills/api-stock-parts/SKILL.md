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
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/StockParts/{id}` | `stock_parts_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single stock part by its id with `GET /StockParts/{id}`. If the stock part does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/StockParts/{id}` | `stock_parts_delete` | `id` (path, required) | - | Delete remove a stock part with `DELETE /StockParts/{id}`. You need delete access. Where stock parts support it, the stock part is only marked as deleted and can be restored later. |
| `GET` | `/StockParts/Search/{query}` | `stock_parts_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find stock parts by name with `GET /StockParts/Search/{query}`. |
| `POST` | `/StockParts` | `stock_parts_create` | - | `StockPart` (required: `name`, `size`, `baseColor`, `accentColor`, `footColor`, `count`) | Create add a new stock part with `POST /StockParts`. |
| `PUT` | `/StockParts` | `stock_parts_update` | - | `StockPart` (required: `name`, `size`, `baseColor`, `accentColor`, `footColor`, `count`) | Update save changes to an existing stock part with `PUT /StockParts`. You need write access. |
| `GET` | `/StockParts` | `stock_parts_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all stock parts you are allowed to see with `GET /StockParts`. |
| `POST` | `/StockParts/{id}/restore` | `stock_parts_restore` | `id` (path, required) | - | Restore bring back a deleted stock part with `POST /StockParts/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-products`
