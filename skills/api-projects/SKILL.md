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
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Projects` | `projects_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all projects you are allowed to see with `GET /Projects`. |
| `POST` | `/Projects` | `projects_create` | - | `Project` (required: `name`) | Create add a new project with `POST /Projects`. |
| `PUT` | `/Projects` | `projects_update` | - | `Project` (required: `name`) | Update save changes to an existing project with `PUT /Projects`. You need write access. |
| `GET` | `/Projects/{id}` | `projects_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single project by its id with `GET /Projects/{id}`. If the project does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Projects/{id}` | `projects_delete` | `id` (path, required) | - | Delete remove a project with `DELETE /Projects/{id}`. You need delete access. Where projects support it, the project is only marked as deleted and can be restored later. |
| `GET` | `/Projects/Search/{query}` | `projects_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find projects by name with `GET /Projects/Search/{query}`. |
| `GET` | `/Projects/{id}/locations` | `projects_get_locations` | `id` (path, required) | - | The locations linked to this project (ProjectLocation) that you are allowed to see. Deleted locations are excluded. |
| `PUT` | `/Projects/{id}/locations/{locationId}` | `projects_put_location` | `id` (path, required), `locationId` (path, required) | - | Links a location to this project; does nothing when it is already linked (administrators only). (ProjectLocation) |
| `DELETE` | `/Projects/{id}/locations/{locationId}` | `projects_delete_location` | `id` (path, required), `locationId` (path, required) | - | Unlinks a location from this project (administrators only). (ProjectLocation) |
| `POST` | `/Projects/{id}/restore` | `projects_restore` | `id` (path, required) | - | Restore bring back a deleted project with `POST /Projects/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-locations`
