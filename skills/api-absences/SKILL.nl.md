---
name: Verschoon API - Afwezigheden
description: "Werk met Verschoon Afwezigheden (AbsencesController, 8 endpoints) via de Verschoon MCP-server: Afwezigheden die voor een locatie zijn vastgelegd."
---

# Verschoon API - Afwezigheden

Afwezigheden die voor een locatie zijn vastgelegd.

- **Controller:** `AbsencesController`
- **Basisroute:** `/Absences`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Absences` | `absences_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle afwezigheden op die je mag zien met `GET /Absences`. |
| `POST` | `/Absences` | `absences_create` | - | `Absence` (verplicht: `name`, `locationId`) | Aanmaken voeg een nieuwe afwezigheid toe met `POST /Absences`. |
| `PUT` | `/Absences` | `absences_update` | - | `Absence` (verplicht: `name`, `locationId`) | Wijzigen sla wijzigingen aan een bestaande afwezigheid op met `PUT /Absences`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Absences/ByLocation/{locationId}` | `absences_get_by_location` | `locationId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de afwezigheden van een locatie (`GET /Absences/ByLocation/{locationId}`). |
| `GET` | `/Absences/{id}` | `absences_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één afwezigheid op aan de hand van het id met `GET /Absences/{id}`. Bestaat de afwezigheid niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Absences/{id}` | `absences_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een afwezigheid met `DELETE /Absences/{id}`. Hiervoor heb je verwijderrechten nodig. Als afwezigheden dat ondersteunen, wordt de afwezigheid alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Absences/Search/{query}` | `absences_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek afwezigheden op naam met `GET /Absences/Search/{query}`. |
| `POST` | `/Absences/{id}/restore` | `absences_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde afwezigheid terug met `POST /Absences/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-persons`
- `api-locations`
