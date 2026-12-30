---
name: Verschoon API - Pickup overrides
description: "Work with Verschoon Pickup overrides (PickupOverridesController, 7 endpoints) via the Verschoon MCP server: The pickup choice of a location for one day (skip or come)."
---

# Verschoon API - Pickup overrides

The pickup choice of a location for one day (skip or come).

- **Controller:** `PickupOverridesController`
- **Base route:** `/PickupOverrides`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PickupOverrides` | `pickup_overrides_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Pickup overrides you are allowed to see. |
| `POST` | `/PickupOverrides` | `pickup_overrides_create` | - | `PickupOverride` (required: `locationId`, `date`) | Sets the pickup choice of a location for one day: creates it (201), or changes the existing choice of that day (200). Requires write access to the location. |
| `PUT` | `/PickupOverrides` | `pickup_overrides_update` | - | `PickupOverride` (required: `locationId`, `date`) | Sets the pickup choice of a location for one day, the same as the POST. To move a choice to another day, delete it and set the other day. |
| `GET` | `/PickupOverrides/ByLocation/{locationId}` | `pickup_overrides_get_by_location` | `locationId` (path, required), `from` (query), `to` (query), `includeDeleted` (query), `skip` (query), `take` (query) | - | Pickup overrides of a location that you are allowed to see, optionally limited to a date range. |
| `GET` | `/PickupOverrides/{id}` | `pickup_overrides_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single pickup override by its id with `GET /PickupOverrides/{id}`. If it does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PickupOverrides/{id}` | `pickup_overrides_delete` | `id` (path, required) | - | Deletes a pickup override (soft delete; requires delete access to the location). |
| `POST` | `/PickupOverrides/{id}/restore` | `pickup_overrides_restore` | `id` (path, required) | - | Restores a deleted pickup override (requires delete access to the location); 409 when the day has a newer choice. |

## Fields (`PickupOverride`)

- `locationId`, `date`: the location and the day of the choice.
- `skip`: `true` = skip the pickup on that day, `false` = come.
- `absenceId`: the absence linked to this choice, if any; `notes`.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pickup-requests`
- `api-trips`
- `api-locations`
- `api-absences`
- `api-calendar`
