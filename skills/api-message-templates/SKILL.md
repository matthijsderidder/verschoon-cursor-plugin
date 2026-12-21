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

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/MessageTemplates` | `get_message_templates` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all message templates you are allowed to see with `GET /MessageTemplates`. |
| `POST` | `/MessageTemplates` | `post_message_templates` | - | `MessageTemplate` (required: `name`) | Create add a new message template with `POST /MessageTemplates`. |
| `PUT` | `/MessageTemplates` | `put_message_templates` | - | `MessageTemplate` (required: `name`) | Update save changes to an existing message template with `PUT /MessageTemplates`. You need write access. |
| `GET` | `/MessageTemplates/{id}` | `get_message_templates_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single message template by its id with `GET /MessageTemplates/{id}`. If the message template does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/MessageTemplates/{id}` | `delete_message_templates_by_id` | `id` (path, required) | - | Delete remove a message template with `DELETE /MessageTemplates/{id}`. You need delete access. Where message templates support it, the message template is only marked as deleted and can be restored later. |
| `GET` | `/MessageTemplates/Search/{query}` | `get_message_templates_search_by_query` | `query` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Search find message templates by name with `GET /MessageTemplates/Search/{query}`. |
| `POST` | `/MessageTemplates/{id}/restore` | `post_message_templates_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted message template with `POST /MessageTemplates/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-notifications`
- `api-announcements`
