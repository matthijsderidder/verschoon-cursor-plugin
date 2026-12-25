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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PersonDiapers` | `get_person_diapers` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Diapers of persons you are allowed to see. |
| `POST` | `/PersonDiapers` | `post_person_diapers` | - | `PersonDiaper` (required: `personId`) | Assigns a diaper to a person: from the catalog (`diaperId`) or as a custom entry (requires write access to the person). With `isDefault` the other diapers of the person are no longer the default. |
| `PUT` | `/PersonDiapers` | `put_person_diapers` | - | `PersonDiaper` (required: `personId`) | Updates an assigned diaper (requires write access to the person). With `isDefault` the other diapers of the person are no longer the default. |
| `GET` | `/PersonDiapers/ByPerson/{personId}` | `get_person_diapers_by_person_by_person_id` | `personId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Diapers of a person that you are allowed to see. |
| `GET` | `/PersonDiapers/{id}` | `get_person_diapers_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single assigned diaper by its id with `GET /PersonDiapers/{id}`. If it does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PersonDiapers/{id}` | `delete_person_diapers_by_id` | `id` (path, required) | - | Deletes a diaper of a person (soft delete; requires write access to the person). |
| `POST` | `/PersonDiapers/{id}/restore` | `post_person_diapers_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted assigned diaper with `POST /PersonDiapers/{id}/restore`. |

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
