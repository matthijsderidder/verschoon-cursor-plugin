---
name: Verschoon API - Pairing requests
description: "Work with Verschoon Pairing requests (PairingRequestsController, 9 endpoints) via the Verschoon MCP server: Mutual-consent pairing with a QR code or pairing code to share persons, groups, locations or pails, including access expiry, extension and revocation."
---

# Verschoon API - Pairing requests

Mutual-consent pairing with a QR code or pairing code to share persons, groups, locations or pails, including access expiry, extension and revocation.

- **Controller:** `PairingRequestsController`
- **Base route:** `/PairingRequests`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PairingRequests` | `pairing_requests_list` | `status` (query), `skip` (query), `take` (query) | - | The pairing requests of the signed-in user, as initiator and as counterparty (newest first). |
| `POST` | `/PairingRequests` | `pairing_requests_create` | - | `CreatePairingRequest` (required: `items`) | User 1 creates a pairing request. For every item the initiator must be allowed to share the target: Group/Location/Pail require ManageMembers (Owner to grant Owner); Person requires ManageSharing (Owner to grant Owner). |
| `POST` | `/PairingRequests/claim` | `pairing_requests_claim` | - | `ClaimPairingRequest` (`id` from the QR code, or `pairingCode`) | User 2 claims a pending pairing request by id (QR code) or pairing code. The initiator can not claim its own request. Claiming again by the same counterparty returns the summary. |
| `GET` | `/PairingRequests/{id}` | `pairing_requests_get` | `id` (path, required) | - | One pairing request with its summary. Visible to the initiator and the counterparty; a pending request that is not claimed yet is also visible to any signed-in user that knows its id (e.g. after scanning the QR code). |
| `POST` | `/PairingRequests/{id}/confirm` | `pairing_requests_confirm` | `id` (path, required) | `ConfirmPairingRequest` (optional: `items`) | User 1 or User 2 confirms the summary. The counterparty can choose its groups for items with LinkKind CounterpartyGroup and no GroupId. When both have confirmed, the permissions of the initiator are checked again, the links are created or updated in one transaction and the status becomes Completed. |
| `POST` | `/PairingRequests/{id}/cancel` | `pairing_requests_cancel` | `id` (path, required) | - | The initiator cancels a pending or awaiting pairing request. |
| `POST` | `/PairingRequests/{id}/reject` | `pairing_requests_reject` | `id` (path, required) | - | The counterparty rejects an awaiting pairing request. |
| `POST` | `/PairingRequests/{id}/extend` | `pairing_requests_extend` | `id` (path, required) | `ExtendPairingRequest` (`accessExpiresAt`; null = unlimited) | The initiator changes the end of the access of a completed pairing (a new date, or null = unlimited). An expired pairing is restored. Resets the expiry reminders. |
| `POST` | `/PairingRequests/{id}/revoke` | `pairing_requests_revoke` | `id` (path, required) | - | The initiator withdraws the access of a completed pairing, also when it has no end date (GDPR). Only the links granted by this pairing to the counterparty are removed. |

## Flow and fields

1. The initiator creates the request (`POST /PairingRequests`) with `items` (each: `targetType` Person, Group, Location or Pail; `targetId`; `requestedAccess`; optional `linkKind` and `groupId`), optional `expiresInMinutes` (1..10080, default 15), optional `accessExpiresAt` (end of the granted access, e.g. for a babysitter) and an optional `note`. The response contains the `pairingCode` and `qrPayload` (`verschoon://pairing/{id}`), only for the initiator.
2. The counterparty claims it (`POST /PairingRequests/claim`) and both review the summary.
3. Both confirm (`POST /PairingRequests/{id}/confirm`); the counterparty passes chosen groups in `items` (`itemId`, `groupId`) when `requiresGroupSelection` is true.
- `status` (`PairingRequestStatus`): `Pending`, `AwaitingConfirmation`, `Completed`, `Cancelled`, `Rejected`, `Expired`, `Revoked`, `AccessExpired`.
- Show the summary to the user and ask for confirmation before claiming, confirming, cancelling, rejecting, extending or revoking.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-share-invitations`
- `api-persons`
- `api-groups`
- `api-locations`
- `api-pails`
