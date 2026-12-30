---
name: Verschoon API - Feature fields
description: "Work with Verschoon Feature fields (FeatureFieldsController, 7 endpoints) via the Verschoon MCP server: Feature fields: the shared questions (fields) used across feature forms."
---

# Verschoon API - Feature fields

Feature fields: the shared questions (fields) used across feature forms.

- **Controller:** `FeatureFieldsController`
- **Base route:** `/FeatureFields`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Backoffice data: only Administrators can see or change these records; other callers get an empty list or 403/404. Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/FeatureFields` | `feature_fields_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all feature fields you are allowed to see with `GET /FeatureFields`. |
| `POST` | `/FeatureFields` | `feature_fields_create` | - | `FeatureField` (required: `key`, `name`) | Create add a new feature field with `POST /FeatureFields`. |
| `PUT` | `/FeatureFields` | `feature_fields_update` | - | `FeatureField` (required: `key`, `name`) | Update save changes to an existing feature field with `PUT /FeatureFields`. You need write access. |
| `GET` | `/FeatureFields/Search/{query}` | `feature_fields_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find feature fields by name or key with `GET /FeatureFields/Search/{query}`. |
| `GET` | `/FeatureFields/{id}` | `feature_fields_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single feature field by its id with `GET /FeatureFields/{id}`. If the feature field does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/FeatureFields/{id}` | `feature_fields_delete` | `id` (path, required) | - | Delete remove a feature field with `DELETE /FeatureFields/{id}`. You need delete access. Where feature fields support it, the feature field is only marked as deleted and can be restored later. |
| `POST` | `/FeatureFields/{id}/restore` | `feature_fields_restore` | `id` (path, required) | - | Restore bring back a deleted feature field with `POST /FeatureFields/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-features`
- `api-diaper-changes`
