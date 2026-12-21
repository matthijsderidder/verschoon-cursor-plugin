---
name: Verschoon API - Pail notification preferences
description: "Work with Verschoon Pail notification preferences (PailNotificationPreferencesController, 3 endpoints) via the Verschoon MCP server: Which notifications the signed-in user wants to receive for a particular pail, and what should happen when the lid changes."
---

# Verschoon API - Pail notification preferences

Which notifications the signed-in user wants to receive for a particular pail, and what should happen when the lid changes.

- **Controller:** `PailNotificationPreferencesController`
- **Base route:** `/Pails/{pailId}/notification-preferences`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Pails/{pailId}/notification-preferences` | `get_pails_by_pail_id_notification_preferences` | `pailId` (path, required) | - | View `GET /Pails/{pailId}/notification-preferences` returns your preferences for a pail. |
| `PUT` | `/Pails/{pailId}/notification-preferences` | `put_pails_by_pail_id_notification_preferences` | `pailId` (path, required) | `NotificationPreferenceUpdate[]` | Change `PUT /Pails/{pailId}/notification-preferences` updates which notification types you want to receive. Notifications about features can only be enabled if there is an active license for that feature; otherwise nothing is saved and the API returns 403. |
| `PUT` | `/Pails/{pailId}/notification-preferences/lid-change-action` | `put_pails_by_pail_id_notification_preferences_lid_change_action` | `pailId` (path, required) | `LidChangeActionUpdate` (required: `lidChangeAction`) | Lid change `PUT /Pails/{pailId}/notification-preferences/lid-change-action` sets what should happen when the lid changes. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pails`
- `api-notifications`
