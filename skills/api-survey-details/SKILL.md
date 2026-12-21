---
name: Verschoon API - Survey details
description: "Work with Verschoon Survey details (SurveyDetailsController, 6 endpoints) via the Verschoon MCP server: The individual answers that belong to a survey result."
---

# Verschoon API - Survey details

The individual answers that belong to a survey result.

- **Controller:** `SurveyDetailsController`
- **Base route:** `/SurveyDetails`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/SurveyDetails/{id}` | `get_survey_details_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single survey detail by its id with `GET /SurveyDetails/{id}`. If the survey detail does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/SurveyDetails/{id}` | `delete_survey_details_by_id` | `id` (path, required) | - | Delete remove a survey detail with `DELETE /SurveyDetails/{id}`. You need delete access. Where survey details support it, the survey detail is only marked as deleted and can be restored later. |
| `POST` | `/SurveyDetails` | `post_survey_details` | - | `SurveyDetail` (required: `childBirthDay`, `childGender`, `dailyDiaperAmount`, `dailyDiaperType`, `dailyDiaperBrand`, `dailyDiaperSize`...) | Create add a new survey detail with `POST /SurveyDetails`. |
| `PUT` | `/SurveyDetails` | `put_survey_details` | - | `SurveyDetail` (required: `childBirthDay`, `childGender`, `dailyDiaperAmount`, `dailyDiaperType`, `dailyDiaperBrand`, `dailyDiaperSize`...) | Update save changes to an existing survey detail with `PUT /SurveyDetails`. You need write access. |
| `GET` | `/SurveyDetails` | `get_survey_details` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all survey details you are allowed to see with `GET /SurveyDetails`. |
| `POST` | `/SurveyDetails/{id}/restore` | `post_survey_details_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted survey detail with `POST /SurveyDetails/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-survey-results`
