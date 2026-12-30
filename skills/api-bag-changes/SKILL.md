---
name: Verschoon API - Bag changes
description: "Work with Verschoon Bag changes (BagChangesController, 7 endpoints) via the Verschoon MCP server: Records of bags that were replaced in a pail."
---

# Verschoon API - Bag changes

Records of bags that were replaced in a pail.

- **Controller:** `BagChangesController`
- **Base route:** `/BagChanges`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/BagChanges` | `bag_changes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all bag changes you are allowed to see with `GET /BagChanges`. |
| `POST` | `/BagChanges` | `bag_changes_create` | - | `BagChange` (required: `diaperCount`, `pailId`) | Create add a new bag change with `POST /BagChanges`. |
| `PUT` | `/BagChanges` | `bag_changes_update` | - | `BagChange` (required: `diaperCount`, `pailId`) | Update save changes to an existing bag change with `PUT /BagChanges`. You need write access. |
| `GET` | `/BagChanges/ByPail/{pailId}` | `bag_changes_get_by_pail` | `pailId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the bag changes of a pail (`GET /BagChanges/ByPail/{pailId}`). |
| `GET` | `/BagChanges/{id}` | `bag_changes_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single bag change by its id with `GET /BagChanges/{id}`. If the bag change does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/BagChanges/{id}` | `bag_changes_delete` | `id` (path, required) | - | Delete remove a bag change with `DELETE /BagChanges/{id}`. You need delete access. Where bag changes support it, the bag change is only marked as deleted and can be restored later. |
| `POST` | `/BagChanges/{id}/restore` | `bag_changes_restore` | `id` (path, required) | - | Restore bring back a deleted bag change with `POST /BagChanges/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-bag-requests`
- `api-pails`
- `api-pail-events`
