---
name: Verschoon API - Address cache
description: "Work with Verschoon Address cache (LocationCacheController, 9 endpoints) via the Verschoon MCP server: Cached addresses (zip code, house number and street), used to look up addresses quickly."
---

# Verschoon API - Address cache

Cached addresses (zip code, house number and street), used to look up addresses quickly.

- **Controller:** `LocationCacheController`
- **Base route:** `/LocationCache`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.
- **Postcodes:** Dutch postcodes are stored in compact form, without a space and in upper case (for example `1234AB`). The API and MCP normalize postcodes and return them as stored. Show them to the user as `1234 AB`.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/LocationCache/ByZipCode/{zipCode}` | `location_cache_get_by_zip_code` | `zipCode` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the addresses whose zip code contains the given text (`GET /LocationCache/ByZipCode/{zipCode}`), or look up one exact address by zip code, house number and addition (`GET /LocationCache/ByZipCodeAndNumber/{zipCode}/{number}/{addition}`). |
| `GET` | `/LocationCache/ByZipCodeAndNumber/{zipCode}/{number}/{addition}` | `location_cache_get_by_zip_code_and_number` | `zipCode` (path, required), `number` (path, required), `addition` (path, required), `includeDeleted` (query) | - | The cached address (LocationCache) with the given zip code, house number and addition (404 when not found). |
| `GET` | `/LocationCache/{id}` | `location_cache_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single address by its id with `GET /LocationCache/{id}`. If the address does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/LocationCache/{id}` | `location_cache_delete` | `id` (path, required) | - | Delete remove an address with `DELETE /LocationCache/{id}`. You need delete access. Where addresses support it, the address is only marked as deleted and can be restored later. |
| `GET` | `/LocationCache/Search/{query}` | `location_cache_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find addresses by zip code or street with `GET /LocationCache/Search/{query}`. |
| `POST` | `/LocationCache` | `location_cache_create` | - | `LocationCache` (required: `addressStreet`, `addressNumber`, `zipCode`, `city`) | Create add a new address with `POST /LocationCache`. |
| `PUT` | `/LocationCache` | `location_cache_update` | - | `LocationCache` (required: `addressStreet`, `addressNumber`, `zipCode`, `city`) | Update save changes to an existing address with `PUT /LocationCache`. You need write access. |
| `GET` | `/LocationCache` | `location_cache_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all addresses you are allowed to see with `GET /LocationCache`. |
| `POST` | `/LocationCache/{id}/restore` | `location_cache_restore` | `id` (path, required) | - | Restore bring back a deleted address with `POST /LocationCache/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
