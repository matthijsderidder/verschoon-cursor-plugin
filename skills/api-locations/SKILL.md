---
name: Verschoon API - Locations
description: "Work with Verschoon Locations (LocationsController, 15 endpoints) via the Verschoon MCP server: Locations, for example of a daycare or a family, and the users who have access to them."
---

# Verschoon API - Locations

Locations, for example of a daycare or a family, and the users who have access to them.

- **Controller:** `LocationsController`
- **Base route:** `/Locations`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **Convenience MCP tool:** `list_locations` (convenience read-only summary of accessible non-deleted locations).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.
- **Postcodes:** Dutch postcodes are stored in compact form, without a space and in upper case (for example `1234AB`). The API and MCP normalize postcodes and return them as stored. Show them to the user as `1234 AB`.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Locations/{id}/users` | `locations_get_users` | `id` (path, required) | - | Members `GET /Locations/{id}/users` lists the users of a location and their access rights. `PUT /Locations/{id}/users/{userId}` changes the access of a user, and `DELETE /Locations/{id}/users/{userId}` removes a user. The last owner cannot be demoted or removed. |
| `PUT` | `/Locations/{id}/users/{userId}` | `locations_put_user` | `id` (path, required), `userId` (path, required) | `RelationAccess` | Changes the access of a user (requires ManageMembers; granting or removing Owner requires Owner). The last owner can not be demoted (400). Administrators can also add a user directly. (Location) |
| `DELETE` | `/Locations/{id}/users/{userId}` | `locations_delete_user` | `id` (path, required), `userId` (path, required) | - | Removes a user (requires ManageMembers, or the user himself; removing an owner requires Owner). The last owner can not be removed (400). (Location) |
| `GET` | `/Locations/ByGroup/{groupId}` | `locations_get_by_group` | `groupId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the locations of a group (`GET /Locations/ByGroup/{groupId}`), or of a project (`GET /Locations/ByProject/{projectId}`), or that a user has access to (`GET /Locations/ByUser/{userId}`). |
| `GET` | `/Locations/ByProject/{projectId}` | `locations_get_by_project` | `projectId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The locations (Location) of a project that you are allowed to see. When skip or take is given, the total number of matching locations is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Locations/ByUser/{userId}` | `locations_get_by_user` | `userId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | The locations (Location) a user has access to that you are allowed to see. When skip or take is given, the total number of matching locations is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Locations/{id}` | `locations_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single location by its id with `GET /Locations/{id}`. If the location does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Locations/{id}` | `locations_delete` | `id` (path, required) | - | Delete remove a location with `DELETE /Locations/{id}`. You need delete access. Where locations support it, the location is only marked as deleted and can be restored later. |
| `GET` | `/Locations/ByGeo` | `locations_by_geo` | `latitude` (query), `longitude` (query) | - | Looks up the addresses near a GPS coordinate (Verschoon locations within 50 m, otherwise PDOK reverse), and checks each address against the existing locations. Privacy-safe: see LocationLookupItem. |
| `GET` | `/Locations/ByZipCode` | `locations_by_zip_code` | `zipCode` (query), `number` (query), `addition` (query) | - | Looks up an address by zip code and house number (Locations, LocationCache, PDOK, PostcodeApi). Without an addition all additions of the house number are returned. Privacy-safe: see LocationLookupItem. |
| `GET` | `/Locations/Search/{query}` | `locations_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find locations by name with `GET /Locations/Search/{query}`. |
| `POST` | `/Locations` | `locations_create` | - | `Location` (required: `name`, `addressStreet`, `addressNumber`, `zipCode`, `city`) | Create add a new location with `POST /Locations`. You become the owner of the new location. |
| `PUT` | `/Locations` | `locations_update` | - | `Location` (required: `name`, `addressStreet`, `addressNumber`, `zipCode`, `city`) | Update save changes to an existing location with `PUT /Locations`. You need write access. |
| `GET` | `/Locations` | `locations_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all locations you are allowed to see with `GET /Locations`. |
| `POST` | `/Locations/{id}/restore` | `locations_restore` | `id` (path, required) | - | Restore bring back a deleted location with `POST /Locations/{id}/restore`. |

## Fields

- **`overridePickupDay`** and **`overridePickupState`**: whether the location overrides the pickup day and pickup state of its collection area.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `account-link-and-migrate`
- `api-groups`
- `api-pails`
- `api-location-cache`
- `api-projects`
- `api-routes`
- `api-move-requests`
- `api-pail-requests`
- `api-pickup-overrides`
- `api-calendar`
