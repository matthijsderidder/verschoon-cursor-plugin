---
name: Verschoon API - Reports
description: "Work with Verschoon Reports (ReportsController, 7 endpoints) via the Verschoon MCP server: Reports about persons, pails and locations (for example changes per person, progress, the potty training poster, the bedwetting chart, changes per pail, pail maintenance and the location overview), as data, as a PDF or CSV file, or by email."
---

# Verschoon API - Reports

Reports about persons, pails and locations, for example changes per person (`person.period`), progress (`person.progress`), the potty training poster (`person.potty-poster`), the monthly bedwetting chart (`person.bedwetting-chart`), changes per pail (`pail.changes`), pail maintenance (`pail.maintenance`) and the location overview (`location.overview`). A report can be previewed as data, generated as a PDF or CSV file, or emailed. Reports can also be made in the background; you get a notification when one is ready and can download it from the history.

- **Controller:** `ReportsController`
- **Base route:** `/Reports`
- **Scopes & authorization:** `api.read`. A report only contains persons, pails and locations you are allowed to see; which reports you may use also depends on the features of your licenses (for example `Reports.Person`, `Reports.Pail`, `Reports.Location` and `Reports.Export`).
- **History:** background reports are personal: the history, download and delete endpoints only return your own reports. Reports are removed automatically after a while (see `expires`).
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `GET` | `/Reports/Capabilities` | `reports_capabilities` | `culture` (query) | - | The reports, templates, persons, pails and locations that are available to you. |
| `POST` | `/Reports/Preview` | `reports_preview` | - | `ReportRequest` | A report as data: sections to show on a screen and a typed payload for use in another system. |
| `POST` | `/Reports/Generate` | `reports_generate` | - | `ReportRequest` | A report as a file (PDF or CSV). With `async` the report is made in the background: you get a notification when it is ready and can download it from the history. |
| `POST` | `/Reports/Email` | `reports_email` | - | `ReportRequest` | Makes a report in the background and emails it as an attachment. Without addresses it is sent to your own confirmed address. |
| `GET` | `/Reports/History` | `reports_history` | - | - | Your background reports, newest first. Reports are removed after a while; see `expires`. |
| `GET` | `/Reports/{id}/Download` | `reports_download` | `id` (path, required) | - | The file of one of your background reports. |
| `DELETE` | `/Reports/{id}` | `reports_delete` | `id` (path, required) | - | Deletes one of your background reports and its file. |

## Request (`ReportRequest`)

- `reportKey` (the report, see `GET /Reports/Capabilities`), `format` (`Json`, `Pdf` or `Csv`), `templateId` (optional template), `culture` (language, for example `nl-NL` or `en`).
- Period: `periodPreset` (`Day`, `Week`, `Month` or `Custom`) or `fromUtc` and `toUtc`; for monthly charts `year` and `month`, and `firstDayOfWeek`.
- Targets: `personIds`, `pailIds` and `locationIds`.
- Options: `includePottyTraining`, `includePottyChart`, `pottyPosterMode`, `showWeights`, `background` (`None`, `Space`, `Path`, `Wood` or `Nursery`, for the bedwetting chart PDF), `includeExtraFeatures`, `includeCaregiver`, `includePersonName`, `includeContents`, `includeTimestamp`, `anonymizeNames`, `paperSize`.
- Delivery: `async` (make the report in the background) and `emailTo` (addresses for `POST /Reports/Email`).

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints and `POST /Reports/Preview` directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before generating a report in the background, emailing a report, or deleting a background report, summarize the planned action (report, period, targets, recipients) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-persons`
- `api-pails`
- `api-locations`
- `api-diaper-changes`
