---
name: Verschoon API - Chat conversations
description: "Work with Verschoon Chat conversations (ChatThreadsController, 7 endpoints) via the Verschoon MCP server: Chat conversations (threads) and their topic."
---

# Verschoon API - Chat conversations

Chat conversations (threads) and their topic.

- **Controller:** `ChatThreadsController`
- **Base route:** `/ChatThreads`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ChatThreads` | `chat_threads_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all conversations you are allowed to see with `GET /ChatThreads`. |
| `POST` | `/ChatThreads` | `chat_threads_create` | - | `ChatThread` (required: `topic`) | Create add a new conversation with `POST /ChatThreads`. |
| `PUT` | `/ChatThreads` | `chat_threads_update` | - | `ChatThread` (required: `topic`) | Update save changes to an existing conversation with `PUT /ChatThreads`. You need write access. |
| `GET` | `/ChatThreads/{id}` | `chat_threads_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single conversation by its id with `GET /ChatThreads/{id}`. If the conversation does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ChatThreads/{id}` | `chat_threads_delete` | `id` (path, required) | - | Delete remove a conversation with `DELETE /ChatThreads/{id}`. You need delete access. Where conversations support it, the conversation is only marked as deleted and can be restored later. |
| `GET` | `/ChatThreads/Search/{query}` | `chat_threads_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find conversations by topic with `GET /ChatThreads/Search/{query}`. |
| `POST` | `/ChatThreads/{id}/restore` | `chat_threads_restore` | `id` (path, required) | - | Restore bring back a deleted conversation with `POST /ChatThreads/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-chat-messages`
- `api-chat-participants`
- `api-chat-attachments`
