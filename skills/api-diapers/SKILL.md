---
name: Verschoon API - Diapers
description: "Work with Verschoon Diapers (DiapersController, 8 endpoints) via the Verschoon MCP server: Diapers, each belonging to a diaper brand."
---

# Verschoon API - Diapers

Diapers, each belonging to a diaper brand.

- **Controller:** `DiapersController`
- **Base route:** `/Diapers`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Diapers` | `diapers_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all diapers you are allowed to see with `GET /Diapers`. |
| `POST` | `/Diapers` | `diapers_create` | - | `Diaper` (required: `name`, `diaperBrandId`) | Create add a new diaper with `POST /Diapers`. |
| `PUT` | `/Diapers` | `diapers_update` | - | `Diaper` (required: `name`, `diaperBrandId`) | Update save changes to an existing diaper with `PUT /Diapers`. You need write access. |
| `GET` | `/Diapers/ByBrand/{brandId}` | `diapers_get_by_brand` | `brandId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the diapers of a diaper brand (`GET /Diapers/ByBrand/{brandId}`). |
| `GET` | `/Diapers/{id}` | `diapers_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single diaper by its id with `GET /Diapers/{id}`. If the diaper does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Diapers/{id}` | `diapers_delete` | `id` (path, required) | - | Delete remove a diaper with `DELETE /Diapers/{id}`. You need delete access. Where diapers support it, the diaper is only marked as deleted and can be restored later. |
| `GET` | `/Diapers/Search/{query}` | `diapers_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find diapers by name with `GET /Diapers/Search/{query}`. |
| `POST` | `/Diapers/{id}/restore` | `diapers_restore` | `id` (path, required) | - | Restore bring back a deleted diaper with `POST /Diapers/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diaper-brands`
- `api-diaper-changes`
- `api-diaper-series`
- `api-diaper-barcodes`
