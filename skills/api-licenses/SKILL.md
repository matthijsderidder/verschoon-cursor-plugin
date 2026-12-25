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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Licenses` | `get_licenses` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all licenses you are allowed to see with `GET /Licenses`. |
| `POST` | `/Licenses` | `post_licenses` | - | `License` (required: `name`, `groupId`) | Create add a new license with `POST /Licenses`. |
| `PUT` | `/Licenses` | `put_licenses` | - | `License` (required: `name`, `groupId`) | Update save changes to an existing license with `PUT /Licenses`. You need write access. |
| `GET` | `/Licenses/ByFeature/{featureId}` | `get_licenses_by_feature_by_feature_id` | `featureId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the licenses that include a feature (`GET /Licenses/ByFeature/{featureId}`), or of a group (`GET /Licenses/ByGroup/{groupId}`), or that apply to a person, through the groups the person belongs to (`GET /Licenses/ByPerson/{personId}`). |
| `GET` | `/Licenses/ByGroup/{groupId}` | `get_licenses_by_group_by_group_id` | `groupId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The licenses (License) of a group that you are allowed to see. When skip or take is given, the total number of matching licenses is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Licenses/ByPerson/{personId}` | `get_licenses_by_person_by_person_id` | `personId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The licenses (License) of a person: the licenses of the groups the person is a member of (PersonGroups) and of the person's owner group, including the licenses of the groups above those groups (a license applies to the subgroups of its group). A license is always assigned to a group. |
| `GET` | `/Licenses/{id}` | `get_licenses_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single license by its id with `GET /Licenses/{id}`. If the license does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Licenses/{id}` | `delete_licenses_by_id` | `id` (path, required) | - | Delete remove a license with `DELETE /Licenses/{id}`. You need delete access. Where licenses support it, the license is only marked as deleted and can be restored later. |
| `GET` | `/Licenses/Search/{query}` | `get_licenses_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find licenses by name with `GET /Licenses/Search/{query}`. |
| `GET` | `/Licenses/{id}/features` | `get_licenses_by_id_features` | `id` (path, required) | - | The features of this license (LicenseFeature). Deleted features are excluded. |
| `PUT` | `/Licenses/{id}/features/{featureId}` | `put_licenses_by_id_features_by_feature_id` | `id` (path, required), `featureId` (path, required) | `OwnerRelationRequest` | Links a feature to this license or changes whether the license owns the feature (administrators only). (LicenseFeature) |
| `DELETE` | `/Licenses/{id}/features/{featureId}` | `delete_licenses_by_id_features_by_feature_id` | `id` (path, required), `featureId` (path, required) | - | Unlinks a feature from this license (administrators only). (LicenseFeature) |
| `GET` | `/Licenses/my` | `get_licenses_my` | - | - | The licenses that apply to your own groups, directly or inherited from a parent group, with their features (`MyLicense`). Also contains licenses that are not active (yet); `canManage` tells whether you may activate them with `POST /Licenses/{id}/activate`. |
| `POST` | `/Licenses/{id}/activate` | `post_licenses_by_id_activate` | `id` (path, required) | - | Activates a self-service license of a group you own; administrators can activate every license. Administrators are notified, no payment is made. |
| `POST` | `/Licenses/{id}/deactivate` | `post_licenses_by_id_deactivate` | `id` (path, required) | - | Deactivates a self-service license of a group you own; administrators can deactivate every license. Administrators are notified. |
| `POST` | `/Licenses/{id}/restore` | `post_licenses_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted license with `POST /Licenses/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-features`
- `api-groups`
- `api-persons`
