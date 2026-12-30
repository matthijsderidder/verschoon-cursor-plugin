---
name: Verschoon API - Message templates
description: "Work with Verschoon Message templates (MessageTemplatesController, 7 endpoints) via the Verschoon MCP server: Templates used for messages."
---

# Verschoon API - Message templates

Templates used for messages.

- **Controller:** `MessageTemplatesController`
- **Base route:** `/MessageTemplates`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/MessageTemplates` | `message_templates_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all message templates you are allowed to see with `GET /MessageTemplates`. |
| `POST` | `/MessageTemplates` | `message_templates_create` | - | `MessageTemplate` (required: `name`) | Create add a new message template with `POST /MessageTemplates`. |
| `PUT` | `/MessageTemplates` | `message_templates_update` | - | `MessageTemplate` (required: `name`) | Update save changes to an existing message template with `PUT /MessageTemplates`. You need write access. |
| `GET` | `/MessageTemplates/{id}` | `message_templates_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single message template by its id with `GET /MessageTemplates/{id}`. If the message template does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/MessageTemplates/{id}` | `message_templates_delete` | `id` (path, required) | - | Delete remove a message template with `DELETE /MessageTemplates/{id}`. You need delete access. Where message templates support it, the message template is only marked as deleted and can be restored later. |
| `GET` | `/MessageTemplates/Search/{query}` | `message_templates_search` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find message templates by name with `GET /MessageTemplates/Search/{query}`. |
| `POST` | `/MessageTemplates/{id}/restore` | `message_templates_restore` | `id` (path, required) | - | Restore bring back a deleted message template with `POST /MessageTemplates/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-notifications`
- `api-announcements`
