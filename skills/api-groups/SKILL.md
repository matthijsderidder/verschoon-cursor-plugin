---
name: Verschoon API - Groups
description: "Work with Verschoon Groups (GroupsController, 19 endpoints) via the Verschoon MCP server: Groups such as families, organisations and daycares, together with their members."
---

# Verschoon API - Groups

Groups such as families, organisations and daycares, together with their members.

- **Controller:** `GroupsController`
- **Base route:** `/Groups`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Groups/{id}/users` | `groups_get_users` | `id` (path, required) | - | Members `GET /Groups/{id}/users` lists the users of a group and their access rights. `PUT /Groups/{id}/users/{userId}` changes the access of a user, and `DELETE /Groups/{id}/users/{userId}` removes a user. The last owner cannot be demoted or removed. |
| `PUT` | `/Groups/{id}/users/{userId}` | `groups_put_user` | `id` (path, required), `userId` (path, required) | `RelationAccess` | Changes the access of a user (requires ManageMembers; granting or removing Owner requires Owner). The last owner can not be demoted (400). Administrators can also add a user directly. (Group) |
| `DELETE` | `/Groups/{id}/users/{userId}` | `groups_delete_user` | `id` (path, required), `userId` (path, required) | - | Removes a user (requires ManageMembers, or the user himself; removing an owner requires Owner). The last owner can not be removed (400). (Group) |
| `GET` | `/Groups/{id}/persons` | `groups_get_persons` | `id` (path, required) | - | People `GET /Groups/{id}/persons` lists the people who belong to a group, together with the access the group has to each of them. |
| `PUT` | `/Groups/{id}/persons/{personId}` | `groups_put_person` | `id` (path, required), `personId` (path, required) | `PersonGroupRelationRequest` | Links a person to this group or changes the access of the group on the person (requires ManageMembers on the group; granting or removing Owner requires Owner on the group). A person that is not linked yet can only be linked directly by an Administrator; others share the person with a ShareInvitation. The last owning group of a person can not be demoted (400). (PersonGroup) |
| `DELETE` | `/Groups/{id}/persons/{personId}` | `groups_delete_person` | `id` (path, required), `personId` (path, required) | - | Unlinks a person from this group (requires ManageMembers on the group; unlinking an owning group requires Owner on the group). The last owning group of a person can not be unlinked (400). (PersonGroup) |
| `GET` | `/Groups/{id}/locations` | `groups_get_locations` | `id` (path, required) | - | The locations linked to this group (LocationGroup) (requires Read on the group). Only locations you are allowed to see are returned; deleted locations are excluded. |
| `PUT` | `/Groups/{id}/locations/{locationId}` | `groups_put_location` | `id` (path, required), `locationId` (path, required) | `RelationAccess` | Links a location to this group or changes the access of the group on the location (requires ManageMembers on the group and Write on the location; granting or removing Owner requires Owner on the group). (LocationGroup) |
| `DELETE` | `/Groups/{id}/locations/{locationId}` | `groups_delete_location` | `id` (path, required), `locationId` (path, required) | - | Unlinks a location from this group (requires ManageMembers on the group and Write on the location; unlinking an owning group requires Owner on the group). (LocationGroup) |
| `GET` | `/Groups/ByLocation/{locationId}` | `groups_get_by_location` | `locationId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the groups of a location (`GET /Groups/ByLocation/{locationId}`), or that a person is a member of (`GET /Groups/ByPerson/{personId}`), or that a user is a member of (`GET /Groups/ByUser/{userId}`). |
| `GET` | `/Groups/ByPerson/{personId}` | `groups_get_by_person` | `personId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The groups (Group) a person is a member of that you are allowed to see. When skip or take is given, the total number of matching groups is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Groups/ByUser/{userId}` | `groups_get_by_user` | `userId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The groups (Group) a user is a member of that you are allowed to see. When skip or take is given, the total number of matching groups is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Groups/{id}` | `groups_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single group by its id with `GET /Groups/{id}`. If the group does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Groups/{id}` | `groups_delete` | `id` (path, required) | - | Delete remove a group with `DELETE /Groups/{id}`. You need delete access. Where groups support it, the group is only marked as deleted and can be restored later. |
| `GET` | `/Groups/Search/{query}` | `groups_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find groups by name with `GET /Groups/Search/{query}`. |
| `POST` | `/Groups` | `groups_create` | - | `Group` (required: `name`) | Create add a new group with `POST /Groups`. You become the owner of the new group. |
| `PUT` | `/Groups` | `groups_update` | - | `Group` (required: `name`) | Update save changes to an existing group with `PUT /Groups`. You need write access. |
| `GET` | `/Groups` | `groups_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all groups you are allowed to see with `GET /Groups`. |
| `POST` | `/Groups/{id}/restore` | `groups_restore` | `id` (path, required) | - | Restore bring back a deleted group with `POST /Groups/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `account-link-and-migrate`
- `api-users`
- `api-persons`
- `api-locations`
- `api-licenses`
- `api-join-requests`
- `api-share-invitations`
