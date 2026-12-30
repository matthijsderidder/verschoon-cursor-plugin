---
name: Verschoon API - Chat messages
description: "Work with Verschoon Chat messages (ChatMessagesController, 7 endpoints) via the Verschoon MCP server: The messages in chat conversations."
---

# Verschoon API - Chat messages

The messages in chat conversations.

- **Controller:** `ChatMessagesController`
- **Base route:** `/ChatMessages`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ChatMessages` | `chat_messages_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all chat messages you are allowed to see with `GET /ChatMessages`. |
| `POST` | `/ChatMessages` | `chat_messages_create` | - | `ChatMessage` (required: `version`, `content`, `initiatorId`, `threadId`) | Create add a new chat message with `POST /ChatMessages`. |
| `PUT` | `/ChatMessages` | `chat_messages_update` | - | `ChatMessage` (required: `version`, `content`, `initiatorId`, `threadId`) | Update save changes to an existing chat message with `PUT /ChatMessages`. You need write access. |
| `GET` | `/ChatMessages/{id}` | `chat_messages_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single chat message by its id with `GET /ChatMessages/{id}`. If the chat message does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ChatMessages/{id}` | `chat_messages_delete` | `id` (path, required) | - | Delete remove a chat message with `DELETE /ChatMessages/{id}`. You need delete access. Where chat messages support it, the chat message is only marked as deleted and can be restored later. |
| `GET` | `/ChatMessages/Search/{query}` | `chat_messages_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find chat messages by content with `GET /ChatMessages/Search/{query}`. |
| `POST` | `/ChatMessages/{id}/restore` | `chat_messages_restore` | `id` (path, required) | - | Restore bring back a deleted chat message with `POST /ChatMessages/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-chat-threads`
- `api-chat-attachments`
- `api-chat-participants`
