---
name: Verschoon API - Diaper brands
description: "Work with Verschoon Diaper brands (DiaperBrandsController, 7 endpoints) via the Verschoon MCP server: The brands of diapers."
---

# Verschoon API - Diaper brands

The brands of diapers.

- **Controller:** `DiaperBrandsController`
- **Base route:** `/DiaperBrands`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/DiaperBrands` | `diaper_brands_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all diaper brands you are allowed to see with `GET /DiaperBrands`. |
| `POST` | `/DiaperBrands` | `diaper_brands_create` | - | `DiaperBrand` (required: `name`) | Create add a new diaper brand with `POST /DiaperBrands`. |
| `PUT` | `/DiaperBrands` | `diaper_brands_update` | - | `DiaperBrand` (required: `name`) | Update save changes to an existing diaper brand with `PUT /DiaperBrands`. You need write access. |
| `GET` | `/DiaperBrands/{id}` | `diaper_brands_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single diaper brand by its id with `GET /DiaperBrands/{id}`. If the diaper brand does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/DiaperBrands/{id}` | `diaper_brands_delete` | `id` (path, required) | - | Delete remove a diaper brand with `DELETE /DiaperBrands/{id}`. You need delete access. Where diaper brands support it, the diaper brand is only marked as deleted and can be restored later. |
| `GET` | `/DiaperBrands/Search/{query}` | `diaper_brands_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find diaper brands by name with `GET /DiaperBrands/Search/{query}`. |
| `POST` | `/DiaperBrands/{id}/restore` | `diaper_brands_restore` | `id` (path, required) | - | Restore bring back a deleted diaper brand with `POST /DiaperBrands/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diapers`
- `api-diaper-changes`
- `api-diaper-series`
- `api-diaper-barcodes`
