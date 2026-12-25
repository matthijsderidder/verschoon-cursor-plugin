---
name: Verschoon API - Calendar
description: "Work with the Verschoon Calendar (CalendarController, 1 endpoint) via the Verschoon MCP server: Public holidays, school holidays and local holidays for the agenda."
---

# Verschoon API - Calendar

Public holidays, school holidays and local holidays for the agenda.

- **Controller:** `CalendarController`
- **Base route:** `/Calendar`
- **Scopes & authorization:** `api.read` (`GET`). Available to signed-in users.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Calendar/holidays` | `get_calendar_holidays` | `from` (query), `to` (query), `countryCode` (query), `city` (query), `region` (query), `includeSchoolHolidays` (query) | - | Gets the holidays (`PublicHolidayDto`) between two days (inclusive): national holidays of the country, local holidays of the given cities, and optionally school holidays (optionally of one region). |

## Fields (`PublicHolidayDto`)

- `countryCode` (ISO 3166-1 alpha-2, e.g. `NL`), `region` (e.g. `Noord`, `Midden`, `Zuid` for school holidays), `city` (for a local holiday).
- `type`: `NationalHoliday`, `SchoolHoliday` or `LocalHoliday`.
- `startDate` and `endDate` (inclusive), `name`, `providerName` (the source) and `isOfficialDayOff`.

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-trips`
- `api-pickup-overrides`
- `api-locations`
