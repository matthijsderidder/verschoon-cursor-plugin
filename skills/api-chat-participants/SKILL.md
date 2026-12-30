---
name: Verschoon API - Chat participants
description: "Work with Verschoon Chat participants (ChatParticipantsController, 7 endpoints) via the Verschoon MCP server: The people taking part in chat conversations."
---

# Verschoon API - Chat participants

The people taking part in chat conversations.

- **Controller:** `ChatParticipantsController`
- **Base route:** `/ChatParticipants`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ChatParticipants` | `chat_participants_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all chat participants you are allowed to see with `GET /ChatParticipants`. |
| `POST` | `/ChatParticipants` | `chat_participants_create` | - | `ChatParticipant` (required: `displayName`, `type`, `threadId`) | Create add a new chat participant with `POST /ChatParticipants`. |
| `PUT` | `/ChatParticipants` | `chat_participants_update` | - | `ChatParticipant` (required: `displayName`, `type`, `threadId`) | Update save changes to an existing chat participant with `PUT /ChatParticipants`. You need write access. |
| `GET` | `/ChatParticipants/{id}` | `chat_participants_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single chat participant by its id with `GET /ChatParticipants/{id}`. If the chat participant does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ChatParticipants/{id}` | `chat_participants_delete` | `id` (path, required) | - | Delete remove a chat participant with `DELETE /ChatParticipants/{id}`. You need delete access. Where chat participants support it, the chat participant is only marked as deleted and can be restored later. |
| `GET` | `/ChatParticipants/Search/{query}` | `chat_participants_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find chat participants by display name with `GET /ChatParticipants/Search/{query}`. |
| `POST` | `/ChatParticipants/{id}/restore` | `chat_participants_restore` | `id` (path, required) | - | Restore bring back a deleted chat participant with `POST /ChatParticipants/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-chat-threads`
- `api-chat-messages`
- `api-users`
