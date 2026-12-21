---
name: Verschoon API - Projects
description: "Work with Verschoon Projects (ProjectsController, 10 endpoints) via the Verschoon MCP server: Projects."
---

# Verschoon API - Projects

Projects.

- **Controller:** `ProjectsController`
- **Base route:** `/Projects`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Projects` | `get_projects` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all projects you are allowed to see with `GET /Projects`. |
| `POST` | `/Projects` | `post_projects` | - | `Project` (required: `name`) | Create add a new project with `POST /Projects`. |
| `PUT` | `/Projects` | `put_projects` | - | `Project` (required: `name`) | Update save changes to an existing project with `PUT /Projects`. You need write access. |
| `GET` | `/Projects/{id}` | `get_projects_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single project by its id with `GET /Projects/{id}`. If the project does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Projects/{id}` | `delete_projects_by_id` | `id` (path, required) | - | Delete remove a project with `DELETE /Projects/{id}`. You need delete access. Where projects support it, the project is only marked as deleted and can be restored later. |
| `GET` | `/Projects/Search/{query}` | `get_projects_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find projects by name with `GET /Projects/Search/{query}`. |
| `GET` | `/Projects/{id}/locations` | `get_projects_by_id_locations` | `id` (path, required) | - | The locations linked to this project (ProjectLocation) that you are allowed to see. Deleted locations are excluded. |
| `PUT` | `/Projects/{id}/locations/{locationId}` | `put_projects_by_id_locations_by_location_id` | `id` (path, required), `locationId` (path, required) | `OwnerRelationRequest` | Links a location to this project or changes whether the project owns the location (administrators only). (ProjectLocation) |
| `DELETE` | `/Projects/{id}/locations/{locationId}` | `delete_projects_by_id_locations_by_location_id` | `id` (path, required), `locationId` (path, required) | - | Unlinks a location from this project (administrators only). (ProjectLocation) |
| `POST` | `/Projects/{id}/restore` | `post_projects_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted project with `POST /Projects/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
