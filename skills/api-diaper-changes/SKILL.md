---
name: Verschoon API - Diaper changes
description: "Work with Verschoon Diaper changes (DiaperChangesController, 10 endpoints) via the Verschoon MCP server: Registered diaper changes, including their details."
---

# Verschoon API - Diaper changes

Registered diaper changes, including their details.

- **Controller:** `DiaperChangesController`
- **Base route:** `/DiaperChanges`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/DiaperChanges` | `diaper_changes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all diaper changes you are allowed to see with `GET /DiaperChanges`. |
| `POST` | `/DiaperChanges` | `diaper_changes_create` | - | `DiaperChange` (`pailId` optional: required only when `disposal` is `InPail`) | Create add a new diaper change with `POST /DiaperChanges`. |
| `PUT` | `/DiaperChanges` | `diaper_changes_update` | - | `DiaperChange` (`pailId` optional: required only when `disposal` is `InPail`) | Update save changes to an existing diaper change with `PUT /DiaperChanges`. You need write access. |
| `GET` | `/DiaperChanges/ByPail/{pailId}` | `diaper_changes_get_by_pail` | `pailId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter list only the diaper changes of a pail (`GET /DiaperChanges/ByPail/{pailId}`). |
| `GET` | `/DiaperChanges/{id}` | `diaper_changes_get` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single diaper change by its id with `GET /DiaperChanges/{id}`. If the diaper change does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/DiaperChanges/{id}` | `diaper_changes_delete` | `id` (path, required) | - | Delete remove a diaper change with `DELETE /DiaperChanges/{id}`. You need delete access. Where diaper changes support it, the diaper change is only marked as deleted and can be restored later. |
| `POST` | `/DiaperChanges/dispose` | `diaper_changes_dispose` | - | `DisposeDiaperChangesRequest` (required: `pailId`, `diaperChangeIds`; optional: `disposedAt`) | Dispose link one or more pending on-the-go diaper changes to a pail (`POST /DiaperChanges/dispose`, batch disposal). You need write access to the pail and to each diaper change. |
| `POST` | `/DiaperChanges/{id}/restore` | `diaper_changes_restore` | `id` (path, required) | - | Restore bring back a deleted diaper change with `POST /DiaperChanges/{id}/restore`. |
| `GET` | `/DiaperChanges/{id}/features` | `diaper_changes_get_features` | `id` (path, required), `change` (query), `changedPersonId` (query) | - | Returns the enabled features, deduplicated fields, and saved detail values that apply to a diaper change. Respects active licenses, FeatureMode `GroupFeature.Mode` (Ask, Optional, Skip), and FeatureTrigger `Feature.TriggerOn` (including Dry). `change` and `changedPersonId` optionally override the change type and the changed person while editing before saving. |
| `PUT` | `/DiaperChanges/{id}/details` | `diaper_changes_put_details` | `id` (path, required) | `DiaperChangeDetailUpdate[]` | Saves extra feature field answers (`DiaperChangeDetail`) for a diaper change. You need write access. Base columns (fields with a `FeatureField.ColumnName`) are ignored here because they are stored on `DiaperChange`. Empty values remove the stored detail row. |

## Pail and disposal (on the go)

- **`pailId`** is optional. It is required only when `disposal` is `InPail` (the default). For a diaper change on the go, leave `pailId` empty (`null`).
- **`disposal`** (`DisposalStatus`): `InPail` (0, default; the diaper is in the pail), `DisposedElsewhere` (1, disposed on location, e.g. a bin on the go) or `Pending` (2, dispose later; the diaper is taken home and linked to a pail later).
- **`disposedAt`**: when the diaper was disposed (UTC). It is `null` while `disposal` is `Pending`. `timestamp` always stays the actual moment of the diaper change.
- With a `pailId`, `disposal` is always set to `InPail`. Without a `pailId`, `InPail` becomes `DisposedElsewhere`, and a diaper change without pail requires `changedPersonId` or `changingPersonId`.
- **`POST /DiaperChanges/dispose`** links pending on-the-go diaper changes to a pail: body `{ "pailId": "...", "diaperChangeIds": ["..."], "disposedAt": null }`. Each newly linked change gets the pail, `InPail` and `disposedAt` (default UTC now) and keeps its original `timestamp`; `diaperCount` of the pail increases by the number of newly linked changes (+N), and a smart pail receives the new count (SETCURRCOUNT). The response contains `linkedCount`, `diaperCount`, `linkedIds` and `skippedIds` (changes that were not pending disposal or not accessible).
- A pail has `type` (`PailType`: `Disposable` = 0 or `Reusable` = 1 for cloth diapers) and `allowBatchDisposal` (whether several diapers may be disposed in this pail at once).

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-diapers`
- `api-diaper-brands`
- `api-persons`
- `api-pails`
- `api-person-diapers`
