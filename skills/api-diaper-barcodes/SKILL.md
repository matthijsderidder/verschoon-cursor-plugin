---
name: Verschoon API - Barcodes and diaper barcodes
description: "Work with Verschoon barcodes (BarcodesController, 10 endpoints) and the links between diapers and barcodes (DiaperBarcodesController, 6 endpoints) via the Verschoon MCP server: barcodes (EAN/GTIN) of products, product lookups by barcode or name with external providers, and the links of barcodes to diapers (for example per pack size or country)."
---

# Verschoon API - Barcodes and diaper barcodes

Barcodes (EAN/GTIN) of products are stored in `Barcodes`; a barcode is linked to a diaper through the relation `DiaperBarcodes` (`diaperId` + `barcodeId`). A diaper can have several barcodes, for example per pack size or country.

- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Barcodes

- **Controller:** `BarcodesController`
- **Base route:** `/Barcodes`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks a barcode as deleted; pass `includeDeleted=true` where supported to include deleted barcodes, and use the `/restore` endpoint to bring one back.
- **Fields (`Barcode`):** `id`, `code` (required; normalized EAN-13 / GTIN, a 12-digit UPC-A is stored with a leading 0; unique among barcodes that are not deleted), `name` (optional packaging/retail name; only filled when it differs from the linked diaper or when there is no linked diaper), `brand` (optional), `description`, `image`, `packCount` (total number of items for this barcode, also for a bundle: 40 for a 4x10 carton), `bundleCount` (number of packs in a bundle or carton: 4 for a 4x10 carton), `isBundle` (read-only, true when `bundleCount` > 1), `country` (ISO 3166-1 alpha-2, for example NL, BE or DE; empty when not country specific), `created`, `updated`, `deleted`.
- **Normalization:** `code` is normalized on create and update (spaces and hyphens are removed, UPC-A becomes EAN-13); 409 when another barcode that is not deleted already has the same code.

### Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Barcodes` | `barcodes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all barcodes you are allowed to see with `GET /Barcodes`. |
| `POST` | `/Barcodes` | `barcodes_create` | - | `Barcode` (required: `code`) | Create add a new barcode with `POST /Barcodes`. Link it to a diaper with `POST /DiaperBarcodes`. |
| `PUT` | `/Barcodes` | `barcodes_update` | - | `Barcode` (required: `id`, `code`) | Update save changes to an existing barcode with `PUT /Barcodes`. You need write access. `deleted` can not be changed, and a deleted barcode can not be updated (404) until it is restored. |
| `GET` | `/Barcodes/Lookup/{code}` | `barcodes_lookup` | `code` (path, required) | - | Look up a product by barcode in Verschoon, the barcode cache and the external providers (Open Products Facts, UPCitemdb, EAN-Search, Barcode Lookup), with the linked diaper when there is one (`GET /Barcodes/Lookup/{code}`). EAN-8, EAN-13, UPC-A and GTIN-14 are supported. Returns a list of `BarcodeLookupItem`, empty when nothing is found; 400 for an invalid barcode. |
| `GET` | `/Barcodes/Search` | `barcodes_lookup_by_name` | `query` (query, required, 2 to 128 characters) | - | Look up products by name or brand in Verschoon and the external providers, with the linked diaper when there is one (`GET /Barcodes/Search?query=...`). Returns a list of `BarcodeLookupItem`; 400 for an invalid query. |
| `GET` | `/Barcodes/ByDiaper/{diaperId}` | `barcodes_get_by_diaper` | `diaperId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the barcodes linked to a diaper (`GET /Barcodes/ByDiaper/{diaperId}`). |
| `GET` | `/Barcodes/Search/{query}` | `barcodes_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find barcodes registered in Verschoon whose code, name or brand contains the search text with `GET /Barcodes/Search/{query}`. External providers are not used. |
| `GET` | `/Barcodes/{id}` | `barcodes_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single barcode by its id with `GET /Barcodes/{id}`. If the barcode does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Barcodes/{id}` | `barcodes_delete` | `id` (path, required) | - | Delete remove a barcode with `DELETE /Barcodes/{id}`. You need delete access. The barcode is only marked as deleted and can be restored later; its links to diapers are kept, but no longer returned. |
| `POST` | `/Barcodes/{id}/restore` | `barcodes_restore` | `id` (path, required) | - | Restore bring back a deleted barcode with `POST /Barcodes/{id}/restore`; 409 when the same code has been registered again. |

### Lookup results (`BarcodeLookupItem`)

`GET /Barcodes/Lookup/{code}` and `GET /Barcodes/Search?query=` return `id` (`Guid.Empty` when the product is not registered in Verschoon, i.e. a result of an external provider), `code`, `name` and `brand` (the name and brand of the linked diaper when the barcode has none of its own), `description`, `image`, `packCount`, `bundleCount`, `isBundle`, `country`, `provider` (the source of the result), `diaperId` and `diaper` (the linked diaper with its brand and series, null when there is none).

## Diaper barcodes (links)

- **Controller:** `DiaperBarcodesController`
- **Base route:** `/DiaperBarcodes`
- **Key:** a link has no id of its own; its key is `diaperId` + `barcodeId`.
- **Fields (`DiaperBarcode`):** `diaperId`, `barcodeId`, `barcode` (the linked barcode, read-only).
- **No soft delete:** removing a link deletes it; the barcode itself is kept. There is no `PUT`, `restore` or `includeDeleted`.

### Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/DiaperBarcodes` | `diaper_barcodes_list` | `skip` (query), `take` (query) | - | List get all links between diapers and barcodes you are allowed to see, with their barcode, with `GET /DiaperBarcodes`. Links of deleted diapers or barcodes are not included. |
| `POST` | `/DiaperBarcodes` | `diaper_barcodes_create` | - | `DiaperBarcode` (required: `diaperId`, `barcodeId`) | Create link an existing barcode to an existing diaper with `POST /DiaperBarcodes`. Returns the existing link when they are already linked. |
| `GET` | `/DiaperBarcodes/ByDiaper/{diaperId}` | `diaper_barcodes_get_by_diaper` | `diaperId` (path, required), `skip` (query), `take` (query) | - | Filter list only the barcode links of a diaper (`GET /DiaperBarcodes/ByDiaper/{diaperId}`). |
| `GET` | `/DiaperBarcodes/ByBarcode/{barcodeId}` | `diaper_barcodes_get_by_barcode` | `barcodeId` (path, required), `skip` (query), `take` (query) | - | Filter list only the diaper links of a barcode (`GET /DiaperBarcodes/ByBarcode/{barcodeId}`). |
| `GET` | `/DiaperBarcodes/{diaperId}/{barcodeId}` | `diaper_barcodes_get` | `diaperId` (path, required), `barcodeId` (path, required) | - | Get fetch the link between a diaper and a barcode with `GET /DiaperBarcodes/{diaperId}/{barcodeId}`; 404 when they are not linked or you may not see it. |
| `DELETE` | `/DiaperBarcodes/{diaperId}/{barcodeId}` | `diaper_barcodes_delete` | `diaperId` (path, required), `barcodeId` (path, required) | - | Delete remove the link between a diaper and a barcode with `DELETE /DiaperBarcodes/{diaperId}/{barcodeId}`. The barcode itself is kept. Returns the number of removed links. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diapers`
- `api-diaper-series`
- `api-diaper-brands`
