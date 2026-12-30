---
name: Verschoon API - Diaper series
description: "Work with Verschoon Diaper series (DiaperSeriesController, 8 endpoints) via the Verschoon MCP server: Diaper series, each belonging to a diaper brand and grouping the diapers (sizes) of that series."
---

# Verschoon API - Diaper series

Diaper series, each belonging to a diaper brand and grouping the diapers (sizes) of that series.

- **Controller:** `DiaperSeriesController`
- **Base route:** `/DiaperSeries`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/DiaperSeries` | `diaper_series_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all diaper series you are allowed to see with `GET /DiaperSeries`. |
| `POST` | `/DiaperSeries` | `diaper_series_create` | - | `DiaperSeries` (required: `name`, `diaperBrandId`) | Create add a new diaper series with `POST /DiaperSeries`. |
| `PUT` | `/DiaperSeries` | `diaper_series_update` | - | `DiaperSeries` (required: `name`, `diaperBrandId`) | Update save changes to an existing diaper series with `PUT /DiaperSeries`. You need write access. |
| `GET` | `/DiaperSeries/ByBrand/{brandId}` | `diaper_series_get_by_brand` | `brandId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the diaper series of a diaper brand (`GET /DiaperSeries/ByBrand/{brandId}`). |
| `GET` | `/DiaperSeries/Search/{query}` | `diaper_series_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find diaper series by name with `GET /DiaperSeries/Search/{query}`. |
| `GET` | `/DiaperSeries/{id}` | `diaper_series_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single diaper series by its id with `GET /DiaperSeries/{id}`. If the diaper series does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/DiaperSeries/{id}` | `diaper_series_delete` | `id` (path, required) | - | Delete remove a diaper series with `DELETE /DiaperSeries/{id}`. You need delete access. Where diaper series support it, the diaper series is only marked as deleted and can be restored later. |
| `POST` | `/DiaperSeries/{id}/restore` | `diaper_series_restore` | `id` (path, required) | - | Restore bring back a deleted diaper series with `POST /DiaperSeries/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diaper-brands`
- `api-diapers`
- `api-diaper-barcodes`
