---
name: Verschoon API - Chat attachments
description: "Work with Verschoon Chat attachments (ChatAttachmentsController, 7 endpoints) via the Verschoon MCP server: Files attached to chat messages."
---

# Verschoon API - Chat attachments

Files attached to chat messages.

- **Controller:** `ChatAttachmentsController`
- **Base route:** `/ChatAttachments`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ChatAttachments` | `chat_attachments_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all chat attachments you are allowed to see with `GET /ChatAttachments`. |
| `POST` | `/ChatAttachments` | `chat_attachments_create` | - | `ChatAttachment` (required: `mimeType`, `fileName`, `fileSize`, `fileUrl`, `previewUrl`, `messageId`) | Create add a new chat attachment with `POST /ChatAttachments`. |
| `PUT` | `/ChatAttachments` | `chat_attachments_update` | - | `ChatAttachment` (required: `mimeType`, `fileName`, `fileSize`, `fileUrl`, `previewUrl`, `messageId`) | Update save changes to an existing chat attachment with `PUT /ChatAttachments`. You need write access. |
| `GET` | `/ChatAttachments/{id}` | `chat_attachments_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single chat attachment by its id with `GET /ChatAttachments/{id}`. If the chat attachment does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/ChatAttachments/{id}` | `chat_attachments_delete` | `id` (path, required) | - | Delete remove a chat attachment with `DELETE /ChatAttachments/{id}`. You need delete access. Where chat attachments support it, the chat attachment is only marked as deleted and can be restored later. |
| `GET` | `/ChatAttachments/Search/{query}` | `chat_attachments_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find chat attachments by file name with `GET /ChatAttachments/Search/{query}`. |
| `POST` | `/ChatAttachments/{id}/restore` | `chat_attachments_restore` | `id` (path, required) | - | Restore bring back a deleted chat attachment with `POST /ChatAttachments/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-chat-threads`
- `api-chat-messages`
