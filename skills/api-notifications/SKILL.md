---
name: Verschoon API - Notifications
description: "Work with Verschoon Notifications (NotificationsController, 4 endpoints) via the Verschoon MCP server: The notifications of the signed-in user."
---

# Verschoon API - Notifications

The notifications of the signed-in user.

- **Controller:** `NotificationsController`
- **Base route:** `/Notifications`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Notifications` | `notifications_list` | `unreadOnly` (query), `take` (query), `skip` (query), `path` (query) | - | List `GET /Notifications` returns your notifications, newest first. Use `unreadOnly=true` to see only unread notifications, and `path` to limit the list to one path, for example the notifications of one pail. |
| `POST` | `/Notifications/{notificationId}/read` | `notifications_mark_read` | `notificationId` (path, required) | - | Mark as read `POST /Notifications/{notificationId}/read` marks one notification as read, and `POST /Notifications/read-all` marks all of them as read. |
| `DELETE` | `/Notifications/{notificationId}` | `notifications_delete` | `notificationId` (path, required) | - | Remove `DELETE /Notifications/{notificationId}` removes a notification from your own list; other users keep theirs. |
| `POST` | `/Notifications/read-all` | `notifications_mark_all_read` | - | - | Marks all notifications (UserNotification) of the signed-in user as read. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pail-notification-preferences`
- `api-message-templates`
