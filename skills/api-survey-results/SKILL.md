---
name: Verschoon API - Survey results
description: "Work with Verschoon Survey results (SurveyResultsController, 6 endpoints) via the Verschoon MCP server: Results of surveys."
---

# Verschoon API - Survey results

Results of surveys.

- **Controller:** `SurveyResultsController`
- **Base route:** `/SurveyResults`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/SurveyResults/{id}` | `get_survey_results_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single survey result by its id with `GET /SurveyResults/{id}`. If the survey result does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/SurveyResults/{id}` | `delete_survey_results_by_id` | `id` (path, required) | - | Delete remove a survey result with `DELETE /SurveyResults/{id}`. You need delete access. Where survey results support it, the survey result is only marked as deleted and can be restored later. |
| `POST` | `/SurveyResults` | `post_survey_results` | - | `SurveyResult` (required: `name`, `zipCode`, `addressNumber`, `weeklyDiaperAmount`) | Create add a new survey result with `POST /SurveyResults`. |
| `PUT` | `/SurveyResults` | `put_survey_results` | - | `SurveyResult` (required: `name`, `zipCode`, `addressNumber`, `weeklyDiaperAmount`) | Update save changes to an existing survey result with `PUT /SurveyResults`. You need write access. |
| `GET` | `/SurveyResults` | `get_survey_results` | `includeDeleted` (query), `skip` (query), `take` (query) | - | List get all survey results you are allowed to see with `GET /SurveyResults`. |
| `POST` | `/SurveyResults/{id}/restore` | `post_survey_results_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted survey result with `POST /SurveyResults/{id}/restore`. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-survey-details`
