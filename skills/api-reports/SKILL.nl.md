---
name: Verschoon API - Rapporten
description: "Werk met Verschoon Rapporten (ReportsController, 7 endpoints) via de Verschoon MCP-server: Rapporten over personen, luieremmers en locaties (bijvoorbeeld verschoningen per persoon, voortgang, de zindelijkheidsposter, de plaskalender, verschoningen per luieremmer, onderhoud luieremmer en het locatieoverzicht), als gegevens, als PDF- of CSV-bestand, of per e-mail."
---

# Verschoon API - Rapporten

Rapporten over personen, luieremmers en locaties, bijvoorbeeld verschoningen per persoon (`person.period`), voortgang (`person.progress`), de zindelijkheidsposter (`person.potty-poster`), de maandelijkse plaskalender (bedplassen) (`person.bedwetting-chart`), verschoningen per luieremmer (`pail.changes`), onderhoud luieremmer (`pail.maintenance`) en het locatieoverzicht (`location.overview`). Een rapport kan als gegevens worden bekeken, als PDF- of CSV-bestand worden gemaakt, of per e-mail worden verstuurd. Rapporten kunnen ook op de achtergrond worden gemaakt; je krijgt een melding wanneer een rapport klaar is en kunt het downloaden uit de geschiedenis.

- **Controller:** `ReportsController`
- **Basisroute:** `/Reports`
- **Scopes & autorisatie:** `api.read`. Een rapport bevat alleen personen, luieremmers en locaties die je mag zien; welke rapporten je mag gebruiken hangt ook af van de features van je licenties (bijvoorbeeld `Reports.Person`, `Reports.Pail`, `Reports.Location` en `Reports.Export`).
- **Geschiedenis:** achtergrondrapporten zijn persoonlijk: de geschiedenis-, download- en verwijder-endpoints geven alleen je eigen rapporten terug. Rapporten worden na een tijd automatisch verwijderd (zie `expires`).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Reports/Capabilities` | `reports_capabilities` | `culture` (query) | - | De rapporten, sjablonen, personen, luieremmers en locaties die voor jou beschikbaar zijn. |
| `POST` | `/Reports/Preview` | `reports_preview` | - | `ReportRequest` | Een rapport als gegevens: secties om op een scherm te tonen en een getypeerde payload voor gebruik in een ander systeem. |
| `POST` | `/Reports/Generate` | `reports_generate` | - | `ReportRequest` | Een rapport als bestand (PDF of CSV). Met `async` wordt het rapport op de achtergrond gemaakt: je krijgt een melding wanneer het klaar is en kunt het downloaden uit de geschiedenis. |
| `POST` | `/Reports/Email` | `reports_email` | - | `ReportRequest` | Maakt een rapport op de achtergrond en mailt het als bijlage. Zonder adressen wordt het naar je eigen bevestigde adres gestuurd. |
| `GET` | `/Reports/History` | `reports_history` | - | - | Je achtergrondrapporten, nieuwste eerst. Rapporten worden na een tijd verwijderd; zie `expires`. |
| `GET` | `/Reports/{id}/Download` | `reports_download` | `id` (path, verplicht) | - | Het bestand van een van je achtergrondrapporten. |
| `DELETE` | `/Reports/{id}` | `reports_delete` | `id` (path, verplicht) | - | Verwijdert een van je achtergrondrapporten en het bijbehorende bestand. |

## Request (`ReportRequest`)

- `reportKey` (het rapport, zie `GET /Reports/Capabilities`), `format` (`Json`, `Pdf` of `Csv`), `templateId` (optioneel sjabloon), `culture` (taal, bijvoorbeeld `nl-NL` of `en`).
- Periode: `periodPreset` (`Day`, `Week`, `Month` of `Custom`) of `fromUtc` en `toUtc`; voor maandgrafieken `year` en `month`, en `firstDayOfWeek`.
- Doelen: `personIds`, `pailIds` en `locationIds`.
- Opties: `includePottyTraining`, `includePottyChart`, `pottyPosterMode`, `showWeights`, `background` (`None`, `Space`, `Path`, `Wood` of `Nursery`, voor de PDF van de plaskalender), `includeExtraFeatures`, `includeCaregiver`, `includePersonName`, `includeContents`, `includeTimestamp`, `anonymizeNames`, `paperSize`.
- Aflevering: `async` (het rapport op de achtergrond maken) en `emailTo` (adressen voor `POST /Reports/Email`).

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints en `POST /Reports/Preview` mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat voordat je een rapport op de achtergrond maakt, een rapport mailt of een achtergrondrapport verwijdert de geplande actie samen (rapport, periode, doelen, ontvangers) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-persons`
- `api-pails`
- `api-locations`
- `api-diaper-changes`
