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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ChatThreads` | `get_chat_threads` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all conversations you are allowed to see with `GET /ChatThreads`. |
| `POST` | `/ChatThreads` | `post_chat_threads` | - | `ChatThread` (required: `topic`) | Create add a new conversation with `POST /ChatThreads`. |
| `PUT` | `/ChatThreads` | `put_chat_threads` | - | `ChatThread` (required: `topic`) | Update save changes to an existing conversation with `PUT /ChatThreads`. You need write access. |
| `GET` | `/ChatThreads/{id}` | `get_chat_threads_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single conversation by its id with `GET /ChatThreads/{id}`. If the conversation does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ChatThreads/{id}` | `delete_chat_threads_by_id` | `id` (path, required) | - | Delete remove a conversation with `DELETE /ChatThreads/{id}`. You need delete access. Where conversations support it, the conversation is only marked as deleted and can be restored later. |
| `GET` | `/ChatThreads/Search/{query}` | `get_chat_threads_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find conversations by topic with `GET /ChatThreads/Search/{query}`. |
| `POST` | `/ChatThreads/{id}/restore` | `post_chat_threads_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted conversation with `POST /ChatThreads/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-chat-messages`
- `api-chat-participants`
- `api-chat-attachments`
