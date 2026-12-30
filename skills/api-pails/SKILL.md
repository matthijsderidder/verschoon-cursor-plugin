---
name: Verschoon API - Pails
description: "Work with Verschoon Pails (PailsController, 15 endpoints) via the Verschoon MCP server: Diaper pails, including smart pails, and the users who have access to them."
---

# Verschoon API - Pails

Diaper pails, including smart pails, and the users who have access to them.

- **Controller:** `PailsController`
- **Base route:** `/Pails`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **Convenience MCP tool:** `list_pails` (convenience read-only summary of accessible non-deleted pails, optionally filtered by `locationId`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Pails/{id}/users` | `pails_get_users` | `id` (path, required) | - | Members `GET /Pails/{id}/users` lists the users of a pail and their access rights. `PUT /Pails/{id}/users/{userId}` changes the access of a user, and `DELETE /Pails/{id}/users/{userId}` removes a user. The last owner cannot be demoted or removed. |
| `PUT` | `/Pails/{id}/users/{userId}` | `pails_put_user` | `id` (path, required), `userId` (path, required) | `RelationAccess` | Changes the access of a user (requires ManageMembers; granting or removing Owner requires Owner). The last owner can not be demoted (400). Administrators can also add a user directly. (Pail) |
| `DELETE` | `/Pails/{id}/users/{userId}` | `pails_delete_user` | `id` (path, required), `userId` (path, required) | - | Removes a user (requires ManageMembers, or the user himself; removing an owner requires Owner). The last owner can not be removed (400). (Pail) |
| `GET` | `/Pails` | `pails_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all pails you are allowed to see with `GET /Pails`. |
| `POST` | `/Pails` | `pails_create` | - | `Pail` (required: `name`, `diaperCapacity`, `diaperCount`, `size`, `baseColor`, `accentColor`...) | Create add a new pail with `POST /Pails`. You become the owner of the new pail. |
| `PUT` | `/Pails` | `pails_update` | - | `Pail` (required: `name`, `diaperCapacity`, `diaperCount`, `size`, `baseColor`, `accentColor`...) | Update save changes to an existing pail with `PUT /Pails`. You need write access. |
| `GET` | `/Pails/ByLocation/{locationId}` | `pails_get_by_location` | `locationId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the pails of a location (`GET /Pails/ByLocation/{locationId}`), or linked to a user, directly or through a location or group (`GET /Pails/ByUser/{userId}`). |
| `GET` | `/Pails/ByUser/{userId}` | `pails_get_by_user` | `userId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The pails (Pail) linked to a user: directly (UserPails), through a location (UserLocations) or through a group of a location (UserGroups + LocationGroups), each with Read access. Roles are not a link, so an administrator also gets only his own pails for his own id. Includes the Location of each pail. TODO: only the user himself (sub claim) or a caller with full access should be allowed to ask for a user. |
| `GET` | `/Pails/{id}` | `pails_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pail by its id with `GET /Pails/{id}`. If the pail does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Pails/{id}` | `pails_delete` | `id` (path, required) | - | Delete remove a pail with `DELETE /Pails/{id}`. You need delete access. Where pails support it, the pail is only marked as deleted and can be restored later. |
| `GET` | `/Pails/HardwareId/{thingId}` | `pails_get_get` | `thingId` (path, required), `includeDeleted` (query) | - | The pail (Pail) with the given hardware id, if you are allowed to see it (404 otherwise). Translates the hardware id of a thing (e.g. during onboarding) to the id (Guid) of the pail, which the API uses everywhere else. |
| `GET` | `/Pails/DeviceId/{thingId}` | `pails_get_get_2` | `thingId` (path, required), `includeDeleted` (query) | - | Look up by device `GET /Pails/DeviceId/{thingId}` and `GET /Pails/ThingId/{thingId}` return the pail with a given device id (chip id). |
| `GET` | `/Pails/ThingId/{thingId}` | `pails_get_get_3` | `thingId` (path, required), `includeDeleted` (query) | - | The pail (Pail) with the given hardware id, if you are allowed to see it (404 otherwise). Translates the hardware id of a thing (e.g. during onboarding) to the id (Guid) of the pail, which the API uses everywhere else. |
| `GET` | `/Pails/Search/{query}` | `pails_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find pails by name with `GET /Pails/Search/{query}`. |
| `POST` | `/Pails/{id}/restore` | `pails_restore` | `id` (path, required) | - | Restore bring back a deleted pail with `POST /Pails/{id}/restore`. |

## Fields

- **`type`** (`PailType`): `Disposable` (0) or `Reusable` (1, for cloth diapers).
- **`allowBatchDisposal`**: whether several diapers may be disposed in this pail at once (see `POST /DiaperChanges/dispose` in `api-diaper-changes`).

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pail-commands`
- `api-pail-events`
- `api-pail-broadcasts`
- `api-pail-notification-preferences`
- `api-locations`
- `api-pail-requests`
- `api-pairing-requests`
