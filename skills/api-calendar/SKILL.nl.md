---
name: Verschoon API - Kalender
description: "Werk met de Verschoon Kalender (CalendarController, 1 endpoint) via de Verschoon MCP-server: Feestdagen, schoolvakanties en lokale feestdagen voor de agenda."
---

# Verschoon API - Kalender

Feestdagen, schoolvakanties en lokale feestdagen voor de agenda.

- **Controller:** `CalendarController`
- **Basisroute:** `/Calendar`
- **Scopes & autorisatie:** `api.read` (`GET`). Beschikbaar voor ingelogde gebruikers.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Calendar/holidays` | `calendar_get_holidays` | `from` (query), `to` (query), `countryCode` (query), `city` (query), `region` (query), `includeSchoolHolidays` (query) | - | Haalt de feestdagen (`PublicHolidayDto`) op tussen twee dagen (inclusief): nationale feestdagen van het land, lokale feestdagen van de opgegeven plaatsen en optioneel schoolvakanties (optioneel van één regio). |

## Velden (`PublicHolidayDto`)

- `countryCode` (ISO 3166-1 alpha-2, bijv. `NL`), `region` (bijv. `Noord`, `Midden`, `Zuid` voor schoolvakanties), `city` (bij een lokale feestdag).
- `type`: `NationalHoliday`, `SchoolHoliday` of `LocalHoliday`.
- `startDate` en `endDate` (inclusief), `name`, `providerName` (de bron) en `isOfficialDayOff`.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-trips`
- `api-pickup-overrides`
- `api-locations`
