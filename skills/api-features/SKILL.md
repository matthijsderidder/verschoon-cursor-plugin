---
name: Verschoon API - Features
description: "Work with Verschoon Features (FeaturesController, 8 endpoints) via the Verschoon MCP server: Features that a license can enable."
---

# Verschoon API - Features

Features that a license can enable.

- **Controller:** `FeaturesController`
- **Base route:** `/Features`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Features` | `get_features` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all features you are allowed to see with `GET /Features`. |
| `POST` | `/Features` | `post_features` | - | `Feature` (required: `name`) | Create add a new feature with `POST /Features`. |
| `PUT` | `/Features` | `put_features` | - | `Feature` (required: `name`) | Update save changes to an existing feature with `PUT /Features`. You need write access. |
| `GET` | `/Features/{id}` | `get_features_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single feature by its id with `GET /Features/{id}`. If the feature does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Features/{id}` | `delete_features_by_id` | `id` (path, required) | - | Delete remove a feature with `DELETE /Features/{id}`. You need delete access. Where features support it, the feature is only marked as deleted and can be restored later. |
| `GET` | `/Features/ByLicense/{licenseId}` | `get_features_by_license_by_license_id` | `licenseId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the features included in a license (`GET /Features/ByLicense/{licenseId}`). |
| `GET` | `/Features/Search/{query}` | `get_features_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find features by name with `GET /Features/Search/{query}`. |
| `POST` | `/Features/{id}/restore` | `post_features_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted feature with `POST /Features/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-licenses`
- `api-feature-fields`
