---
name: Verschoon API - Leads
description: "Work with Verschoon Leads (LeadsController, 6 endpoints) via the Verschoon MCP server: Leads: visits to the public website with their source and campaign information."
---

# Verschoon API - Leads

Leads: visits to the public website with their source and campaign information.

- **Controller:** `LeadsController`
- **Base route:** `/Leads`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Backoffice data: only Administrators can see or change these records; other callers get an empty list or 403/404. Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Leads` | `leads_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all leads you are allowed to see with `GET /Leads`. |
| `POST` | `/Leads` | `leads_create` | - | `Lead` (required: `url`) | Create add a new lead with `POST /Leads`. |
| `PUT` | `/Leads` | `leads_update` | - | `Lead` (required: `url`) | Update save changes to an existing lead with `PUT /Leads`. You need write access. |
| `GET` | `/Leads/{id}` | `leads_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single lead by its id with `GET /Leads/{id}`. If the lead does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/Leads/{id}` | `leads_delete` | `id` (path, required) | - | Delete remove a lead with `DELETE /Leads/{id}`. You need delete access. Where leads support it, the lead is only marked as deleted and can be restored later. |
| `POST` | `/Leads/{id}/restore` | `leads_restore` | `id` (path, required) | - | Restore bring back a deleted lead with `POST /Leads/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.
