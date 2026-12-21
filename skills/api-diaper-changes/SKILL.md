---
name: Verschoon API - Diaper changes
description: "Work with Verschoon Diaper changes (DiaperChangesController, 7 endpoints) via the Verschoon MCP server: Registered diaper changes, including their details."
---

# Verschoon API - Diaper changes

Registered diaper changes, including their details.

- **Controller:** `DiaperChangesController`
- **Base route:** `/DiaperChanges`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/DiaperChanges` | `get_diaper_changes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all diaper changes you are allowed to see with `GET /DiaperChanges`. |
| `POST` | `/DiaperChanges` | `post_diaper_changes` | - | `DiaperChange` (required: `pailId`) | Create add a new diaper change with `POST /DiaperChanges`. |
| `PUT` | `/DiaperChanges` | `put_diaper_changes` | - | `DiaperChange` (required: `pailId`) | Update save changes to an existing diaper change with `PUT /DiaperChanges`. You need write access. |
| `GET` | `/DiaperChanges/ByPail/{pailId}` | `get_diaper_changes_by_pail_by_pail_id` | `pailId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the diaper changes of a pail (`GET /DiaperChanges/ByPail/{pailId}`). |
| `GET` | `/DiaperChanges/{id}` | `get_diaper_changes_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single diaper change by its id with `GET /DiaperChanges/{id}`. If the diaper change does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/DiaperChanges/{id}` | `delete_diaper_changes_by_id` | `id` (path, required) | - | Delete remove a diaper change with `DELETE /DiaperChanges/{id}`. You need delete access. Where diaper changes support it, the diaper change is only marked as deleted and can be restored later. |
| `POST` | `/DiaperChanges/{id}/restore` | `post_diaper_changes_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted diaper change with `POST /DiaperChanges/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diapers`
- `api-diaper-brands`
- `api-persons`
- `api-pails`
