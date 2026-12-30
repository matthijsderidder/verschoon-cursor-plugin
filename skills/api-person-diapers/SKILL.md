---
name: Verschoon API - Person diapers
description: "Work with Verschoon Person diapers (PersonDiapersController, 7 endpoints) via the Verschoon MCP server: Diapers assigned to a person, from the catalog or as a custom entry."
---

# Verschoon API - Person diapers

Diapers assigned to a person, from the catalog or as a custom entry.

- **Controller:** `PersonDiapersController`
- **Base route:** `/PersonDiapers`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PersonDiapers` | `person_diapers_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Diapers of persons you are allowed to see. |
| `POST` | `/PersonDiapers` | `person_diapers_create` | - | `PersonDiaper` (required: `personId`) | Assigns a diaper to a person: from the catalog (`diaperId`) or as a custom entry (requires write access to the person). With `isDefault` the other diapers of the person are no longer the default. |
| `PUT` | `/PersonDiapers` | `person_diapers_update` | - | `PersonDiaper` (required: `personId`) | Updates an assigned diaper (requires write access to the person). With `isDefault` the other diapers of the person are no longer the default. |
| `GET` | `/PersonDiapers/ByPerson/{personId}` | `person_diapers_get_by_person` | `personId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Diapers of a person that you are allowed to see. |
| `GET` | `/PersonDiapers/{id}` | `person_diapers_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single assigned diaper by its id with `GET /PersonDiapers/{id}`. If it does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PersonDiapers/{id}` | `person_diapers_delete` | `id` (path, required) | - | Deletes a diaper of a person (soft delete; requires write access to the person). |
| `POST` | `/PersonDiapers/{id}/restore` | `person_diapers_restore` | `id` (path, required) | - | Restore bring back a deleted assigned diaper with `POST /PersonDiapers/{id}/restore`. |

## Fields (`PersonDiaper`)

- `personId`: the person.
- `diaperId`: a diaper from the catalog; or a custom entry with `customBrand`, `customSeries`, `customName` and `customWeight`.
- `isReusable`: a reusable (cloth) diaper; `label`: an optional label; `isDefault`: the default diaper of the person.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-persons`
- `api-diapers`
- `api-diaper-changes`
