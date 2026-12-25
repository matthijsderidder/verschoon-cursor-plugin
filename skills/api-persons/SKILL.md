---
name: Verschoon API - People
description: "Work with Verschoon People (PersonsController, 8 endpoints) via the Verschoon MCP server: People, such as children, caregivers and drivers."
---

# Verschoon API - People

People, such as children, caregivers and drivers.

- **Controller:** `PersonsController`
- **Base route:** `/Persons`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **Convenience MCP tool:** `list_persons` (convenience read-only summary of accessible non-deleted persons).

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Persons/ByUser/{userId}` | `get_persons_by_user_by_user_id` | `userId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | People (Person) linked to the user with the given id (own person or shared through a group the user has read access to), filtered to those you are allowed to see. When skip or take is given, the total number of matching people is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `GET` | `/Persons/{id}` | `get_persons_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single person by its id with `GET /Persons/{id}`. If the person does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Persons/{id}` | `delete_persons_by_id` | `id` (path, required) | - | Delete remove a person with `DELETE /Persons/{id}`. You need delete access. Where people support it, the person is only marked as deleted and can be restored later. |
| `GET` | `/Persons/Search/{query}` | `get_persons_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find people by name with `GET /Persons/Search/{query}`. |
| `POST` | `/Persons` | `post_persons` | - | `Person` (required: `name`, `birthDay`, `gender`) | Create add a new person with `POST /Persons`. |
| `PUT` | `/Persons` | `put_persons` | - | `Person` (required: `name`, `birthDay`, `gender`) | Update save changes to an existing person with `PUT /Persons`. You need write access. |
| `GET` | `/Persons` | `get_persons` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all people you are allowed to see with `GET /Persons`. |
| `POST` | `/Persons/{id}/restore` | `post_persons_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted person with `POST /Persons/{id}/restore`. |

## Fields

- **`isSelfChanging`**: the person changes their own diaper.
- **`pottyStatus`** (`PottyStatus` flags): `None`, `Pee`, `Poo`, `Daytime`, `Nap`, `OnTheGo`, `Night`, `Fully`; describes how far the person is with potty training.
- **`ownerGroupId`**: the group the person was created for. A person that is not linked to any group yet can be linked by a manager of that group (or its root group) via `PUT /Groups/{id}/persons/{personId}`; otherwise only an Administrator can link it directly, and others use a ShareInvitation.
- **`externalReference`**: an optional external reference of the person.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `account-link-and-migrate`
- `api-users`
- `api-groups`
- `api-diaper-changes`
- `api-absences`
- `api-person-diapers`
- `api-person-goals`
- `api-pairing-requests`
