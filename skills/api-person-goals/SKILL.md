---
name: Verschoon API - Person goals
description: "Work with Verschoon Person goals (PersonGoalsController, 9 endpoints) via the Verschoon MCP server: Goals of a person, for example for potty training, with completion and rewards."
---

# Verschoon API - Person goals

Goals of a person, for example for potty training, with completion and rewards.

- **Controller:** `PersonGoalsController`
- **Base route:** `/PersonGoals`
- **Scopes & authorization:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **Paging:** list/search/filter endpoints accept optional `skip` and `take` query parameters (default 100, max 500; total count returned in `X-Total-Count`).
- **Soft delete & restore:** deleting marks an item as deleted; pass `includeDeleted=true` where supported to include deleted items, and use the `/restore` endpoint to bring one back.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/PersonGoals` | `get_person_goals` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Goals you are allowed to see. |
| `POST` | `/PersonGoals` | `post_person_goals` | - | `PersonGoal` (required: `personId`, `title`) | Creates a goal for a person (requires write access to the person). `startedAt` defaults to now. |
| `PUT` | `/PersonGoals` | `put_person_goals` | - | `PersonGoal` (required: `personId`, `title`) | Updates a goal (requires write access to the person). |
| `GET` | `/PersonGoals/ByPerson/{personId}` | `get_person_goals_by_person_by_person_id` | `personId` (path, required), `includeDeleted` (query), `skip` (query), `take` (query) | - | Goals of a person that you are allowed to see. |
| `GET` | `/PersonGoals/{id}` | `get_person_goals_by_id` | `id` (path, required), `includeDeleted` (query) | - | Get fetch a single goal by its id with `GET /PersonGoals/{id}`. If the goal does not exist or you may not see it, the API returns 404. |
| `DELETE` | `/PersonGoals/{id}` | `delete_person_goals_by_id` | `id` (path, required) | - | Deletes a goal (soft delete; requires write access to the person). |
| `POST` | `/PersonGoals/{id}/complete` | `post_person_goals_by_id_complete` | `id` (path, required), `completed` (query) | - | Marks a goal as completed (now), or as not completed; the latter also clears the claimed reward. Requires write access to the person. |
| `POST` | `/PersonGoals/{id}/claim-reward` | `post_person_goals_by_id_claim_reward` | `id` (path, required), `claimed` (query) | - | Marks the reward of a completed goal as given (now), or as not given. Requires write access to the person. |
| `POST` | `/PersonGoals/{id}/restore` | `post_person_goals_by_id_restore` | `id` (path, required) | - | Restore bring back a deleted goal with `POST /PersonGoals/{id}/restore`. |

## Fields (`PersonGoal`)

- `personId`, `title`, `targetCount`, `startedAt`, `isActive`.
- `type` (`GoalType`): `DryStreak`, `DryTotal`, `PottySuccess` or `Custom`.
- `scope` (`PottyStatus` flags): `None`, `Pee`, `Poo`, `Daytime`, `Nap`, `OnTheGo`, `Night`, `Fully`.
- `rewardTitle`, `rewardIcon`; `completedAt` and `rewardClaimedAt` are set by the complete and claim-reward endpoints.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-persons`
- `api-diaper-changes`
