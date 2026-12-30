---
name: Verschoon API - Pail broadcasts
description: "Work with Verschoon Pail broadcasts (PailBroadcastsController, 5 endpoints) via the Verschoon MCP server: Send a command to multiple smart pails at once (by pail list, location, group, or all registered pails) and inspect per-pail broadcast delivery status."
---

# Verschoon API - Pail broadcasts

Send a command to multiple smart pails at once (by pail list, location, group, or all registered pails) and inspect per-pail broadcast delivery status.

- **Controller:** `PailBroadcastsController`
- **Base route:** `/PailBroadcasts`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.commands`. Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `POST` | `/PailBroadcasts/things` | `pail_broadcasts_post_things` | - | `PailBroadcastRequest` | Sends a command to the given pails. Pails the caller may not send commands to are skipped. |
| `POST` | `/PailBroadcasts/locations/{locationId}` | `pail_broadcasts_post_location` | `locationId` (path, required) | `PailBroadcastRequest` | Sends a command to all registered pails of a location. Pails the caller may not send commands to are skipped. |
| `POST` | `/PailBroadcasts/groups/{groupId}` | `pail_broadcasts_post_group` | `groupId` (path, required) | `PailBroadcastRequest` | Sends a command to all registered pails of the locations of a group. Pails the caller may not send commands to are skipped. |
| `POST` | `/PailBroadcasts/all` | `pail_broadcasts_post_all` | - | `PailBroadcastRequest` | Sends a command to all registered pails. Administrators only. |
| `GET` | `/PailBroadcasts/{broadcastId}` | `pail_broadcasts_get` | `broadcastId` (path, required) | - | The status per pail of a broadcast. Only the creator of the broadcast and administrators see the rows. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pails`
- `api-pail-commands`
- `api-locations`
- `api-groups`
