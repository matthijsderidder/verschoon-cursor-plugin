---
name: Verschoon API - Users
description: "Work with Verschoon Users (UsersController, 10 endpoints) via the Verschoon MCP server: Verschoon user accounts: inspect your own profile and language preference, and (as Administrator) search, create, update, soft-delete, and restore user accounts."
---

# Verschoon API - Users

Verschoon user accounts: inspect your own profile and language preference, and (as Administrator) search, create, update, soft-delete, and restore user accounts.

- **Controller:** `UsersController`
- **Base route:** `/Users`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **Convenience MCP tool:** `get_current_user` (convenience read-only summary of the signed-in user's name and token claims).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Users/me` | `users_get_me` | - | - | The user of the current access token. |
| `PUT` | `/Users/me` | `users_update_me` | - | `UpdateMyProfileRequest` | Updates your own profile (`firstName`, `middleName`, `lastName`, `phoneNumber`, `icon`). Omitted (null) fields are left unchanged; an empty middle name, phone number or icon clears it. The language is changed with `PUT /Users/me/language`. |
| `GET` | `/Users/{id}` | `users_get` | `id` (path, required), `includeDeleted` (query) | - | The user with the given id: yourself, or any user when you are an Administrator. |
| `PUT` | `/Users/{id}` | `users_update` | `id` (path, required) | `UpdateUserRequest` | Updates a user through the Identity user manager: yourself, or any user when you are an Administrator. Omitted (null) fields are left unchanged. Users may change their own user name, first, middle and last name, phone number and icon; email address, user type, linked Person and the confirmed flags can only be changed by an Administrator. Changing the email address does not change the user name. A deleted user can not be updated (404) until it is restored. |
| `DELETE` | `/Users/{id}` | `users_delete` | `id` (path, required) | - | Soft deletes a user (Deleted = UTC now), locks the account (LockoutEnd = maximum) and renews the security stamp so the user can no longer sign in (Administrators only). Use restore to bring the user back. |
| `GET` | `/Users/Search/{query}` | `users_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Users whose email address, user name, first name, middle name or last name contains the search text (Administrators only). When skip or take is given, the total number of matching users is returned in the X-Total-Count response header and one page is returned (take defaults to 100, limited to 1..500). |
| `POST` | `/Users` | `users_create` | - | `CreateUserRequest` (required: `email`, `firstName`, `lastName`) | Creates a user through the Identity user manager (Administrators only). The user name defaults to the email address when not given. When no password is given, a strong temporary password is generated and returned once in the response. When the email address is not confirmed, a confirmation email with a link to Verschoon Identity is sent. |
| `POST` | `/Users/{id}/restore` | `users_restore` | `id` (path, required) | - | Restores a deleted user (Deleted = null), removes the lockout (LockoutEnd = null) and renews the security stamp (Administrators only). |
| `GET` | `/Users/me/language` | `users_get_my_language` | - | - | Gets the preferred language of the signed-in user. |
| `PUT` | `/Users/me/language` | `users_update_my_language` | - | `UpdateMyLanguageRequest` (required: `language`) | Updates the preferred language of the signed-in user. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `account-link-and-migrate`
- `api-persons`
- `api-groups`
- `api-locations`
