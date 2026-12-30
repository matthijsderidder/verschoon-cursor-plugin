---
name: Verschoon API - Licenses
description: "Work with Verschoon Licenses (LicensesController, 16 endpoints) via the Verschoon MCP server: Licenses of groups; a license determines which features are available."
---

# Verschoon API - Licenses

Licenses of groups; a license determines which features are available.

- **Controller:** `LicensesController`
- **Base route:** `/Licenses`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Licenses` | `licenses_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all licenses you are allowed to see with `GET /Licenses`. |
| `POST` | `/Licenses` | `licenses_create` | - | `License` (required: `name`, `groupId`) | Create add a new license with `POST /Licenses`. |
| `PUT` | `/Licenses` | `licenses_update` | - | `License` (required: `name`, `groupId`) | Update save changes to an existing license with `PUT /Licenses`. You need write access. |
| `GET` | `/Licenses/ByFeature/{featureId}` | `licenses_get_by_feature` | `featureId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the licenses that include a feature (`GET /Licenses/ByFeature/{featureId}`), or of a group (`GET /Licenses/ByGroup/{groupId}`), or that apply to a person, through the groups the person belongs to (`GET /Licenses/ByPerson/{personId}`). |
| `GET` | `/Licenses/ByGroup/{groupId}` | `licenses_get_by_group` | `groupId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The licenses (License) of a group that you are allowed to see. When skip or take is given, the total number of matching licenses is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Licenses/ByPerson/{personId}` | `licenses_get_by_person` | `personId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The licenses (License) of a person: the licenses of the groups the person is a member of (PersonGroups) and of the person's owner group, including the licenses of the groups above those groups (a license applies to the subgroups of its group). A license is always assigned to a group. |
| `GET` | `/Licenses/{id}` | `licenses_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single license by its id with `GET /Licenses/{id}`. If the license does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Licenses/{id}` | `licenses_delete` | `id` (path, required) | - | Delete remove a license with `DELETE /Licenses/{id}`. You need delete access. Where licenses support it, the license is only marked as deleted and can be restored later. |
| `GET` | `/Licenses/Search/{query}` | `licenses_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find licenses by name with `GET /Licenses/Search/{query}`. |
| `GET` | `/Licenses/{id}/features` | `licenses_get_features` | `id` (path, required) | - | The features of this license (LicenseFeature). Deleted features are excluded. |
| `PUT` | `/Licenses/{id}/features/{featureId}` | `licenses_put_feature` | `id` (path, required), `featureId` (path, required) | - | Links a feature to this license; does nothing when it is already linked (administrators only). (LicenseFeature) |
| `DELETE` | `/Licenses/{id}/features/{featureId}` | `licenses_delete_feature` | `id` (path, required), `featureId` (path, required) | - | Unlinks a feature from this license (administrators only). (LicenseFeature) |
| `GET` | `/Licenses/my` | `licenses_get_my` | - | - | The licenses that apply to your own groups, directly or inherited from a parent group, with their features (`MyLicense`). Also contains licenses that are not active (yet); `canManage` tells whether you may activate them with `POST /Licenses/{id}/activate`. |
| `POST` | `/Licenses/{id}/activate` | `licenses_activate` | `id` (path, required) | - | Activates a self-service license of a group you own; administrators can activate every license. Administrators are notified, no payment is made. |
| `POST` | `/Licenses/{id}/deactivate` | `licenses_deactivate` | `id` (path, required) | - | Deactivates a self-service license of a group you own; administrators can deactivate every license. Administrators are notified. |
| `POST` | `/Licenses/{id}/restore` | `licenses_restore` | `id` (path, required) | - | Restore bring back a deleted license with `POST /Licenses/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-features`
- `api-groups`
- `api-persons`
