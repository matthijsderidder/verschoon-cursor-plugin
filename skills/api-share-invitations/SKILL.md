---
name: Verschoon API - Share invitations
description: "Work with Verschoon Share invitations (ShareInvitationsController, 6 endpoints) via the Verschoon MCP server: Sharing with mutual consent. Instead of adding someone directly, the owner sends an invitation to share a group, location, pail, person or chat conversation, and the invited user accepts or declines it."
---

# Verschoon API - Share invitations

Sharing with mutual consent. Instead of adding someone directly, the owner sends an invitation to share a group, location, pail, person or chat conversation, and the invited user accepts or declines it.

- **Controller:** `ShareInvitationsController`
- **Base route:** `/ShareInvitations`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/ShareInvitations` | `share_invitations_list` | `status` (query), `skip` (query), `take` (query) | - | List and view `GET /ShareInvitations` lists the invitations you sent and received (administrators see all invitations), and `GET /ShareInvitations/{id}` returns one of them. |
| `POST` | `/ShareInvitations` | `share_invitations_create` | - | `CreateShareInvitation` (required: `targetType`, `targetId`, `secondaryTargetId`, `invitedUserId`, `invitedEmail`, `requestedAccess`...) | Invite `POST /ShareInvitations` creates an invitation. Depending on what is shared, you need permission to manage members or sharing. |
| `GET` | `/ShareInvitations/{id}` | `share_invitations_get` | `id` (path, required) | - | One invitation (ShareInvitation) of the signed-in user (incoming or outgoing). |
| `POST` | `/ShareInvitations/{id}/accept` | `share_invitations_accept` | `id` (path, required) | - | Respond the invited user accepts with `POST /ShareInvitations/{id}/accept`, which creates the access that was offered, or declines with `POST /ShareInvitations/{id}/decline`. |
| `POST` | `/ShareInvitations/{id}/decline` | `share_invitations_decline` | `id` (path, required) | - | The invited user declines. |
| `POST` | `/ShareInvitations/{id}/revoke` | `share_invitations_revoke` | `id` (path, required) | - | Revoke `POST /ShareInvitations/{id}/revoke` lets the sender (or an administrator) withdraw an invitation that has not been answered yet. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-groups`
- `api-locations`
- `api-pails`
- `api-join-requests`
- `api-pairing-requests`
