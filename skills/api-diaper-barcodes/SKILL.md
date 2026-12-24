---
name: Verschoon API - Diaper barcodes
description: "Work with Verschoon Diaper barcodes (DiaperBarcodesController, 8 endpoints) via the Verschoon MCP server: Barcodes of diapers (for example per pack size or country), each belonging to a diaper."
---

# Verschoon API - Diaper barcodes

Barcodes of diapers (for example per pack size or country), each belonging to a diaper.

- **Controller:** `DiaperBarcodesController`
- **Base route:** `/DiaperBarcodes`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/DiaperBarcodes` | `get_diaper_barcodes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all diaper barcodes you are allowed to see with `GET /DiaperBarcodes`. |
| `POST` | `/DiaperBarcodes` | `post_diaper_barcodes` | - | `DiaperBarcode` (required: `barcode`, `diaperId`) | Create add a new diaper barcode with `POST /DiaperBarcodes`. |
| `PUT` | `/DiaperBarcodes` | `put_diaper_barcodes` | - | `DiaperBarcode` (required: `barcode`, `diaperId`) | Update save changes to an existing diaper barcode with `PUT /DiaperBarcodes`. You need write access. |
| `GET` | `/DiaperBarcodes/ByDiaper/{diaperId}` | `get_diaper_barcodes_by_diaper_by_diaper_id` | `diaperId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the barcodes of a diaper (`GET /DiaperBarcodes/ByDiaper/{diaperId}`). |
| `GET` | `/DiaperBarcodes/Search/{query}` | `get_diaper_barcodes_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find diaper barcodes whose barcode contains the search text with `GET /DiaperBarcodes/Search/{query}`. |
| `GET` | `/DiaperBarcodes/{id}` | `get_diaper_barcodes_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single diaper barcode by its id with `GET /DiaperBarcodes/{id}`. If the diaper barcode does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/DiaperBarcodes/{id}` | `delete_diaper_barcodes_by_id` | `id` (path, required) | - | Delete remove a diaper barcode with `DELETE /DiaperBarcodes/{id}`. You need delete access. Where diaper barcodes support it, the diaper barcode is only marked as deleted and can be restored later. |
| `POST` | `/DiaperBarcodes/{id}/restore` | `post_diaper_barcodes_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted diaper barcode with `POST /DiaperBarcodes/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diapers`
- `api-diaper-series`
- `api-diaper-brands`
