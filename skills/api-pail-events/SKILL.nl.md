---
name: Verschoon API - Emmergebeurtenissen
description: "Werk met Verschoon Emmergebeurtenissen (PailEventsController, 7 endpoints) via de Verschoon MCP-server: Gebeurtenissen die door emmers zijn gemeld of voor emmers zijn vastgelegd."
---

# Verschoon API - Emmergebeurtenissen

Gebeurtenissen die door emmers zijn gemeld of voor emmers zijn vastgelegd.

- **Controller:** `PailEventsController`
- **Basisroute:** `/PailEvents`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **Handige MCP-tool:** `get_pail_events` (handige read-only lijst met recente gebeurtenissen van één emmer, nieuwste eerst; let op dat de OpenAPI-tool voor `GET /PailEvents` `pail_events_list` heet).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PailEvents` | `pail_events_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle emmergebeurtenissen op die je mag zien met `GET /PailEvents`. |
| `POST` | `/PailEvents` | `pail_events_create` | - | `PailEvent` (verplicht: `pailId`) | Aanmaken voeg een nieuwe emmergebeurtenis toe met `POST /PailEvents`. |
| `PUT` | `/PailEvents` | `pail_events_update` | - | `PailEvent` (verplicht: `pailId`) | Wijzigen sla wijzigingen aan een bestaande emmergebeurtenis op met `PUT /PailEvents`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/PailEvents/ByPail/{pailId}` | `pail_events_get_by_pail` | `pailId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de emmergebeurtenissen van een emmer (`GET /PailEvents/ByPail/{pailId}`). |
| `GET` | `/PailEvents/{id}` | `pail_events_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één emmergebeurtenis op aan de hand van het id met `GET /PailEvents/{id}`. Bestaat de emmergebeurtenis niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PailEvents/{id}` | `pail_events_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een emmergebeurtenis met `DELETE /PailEvents/{id}`. Hiervoor heb je verwijderrechten nodig. Als emmergebeurtenissen dat ondersteunen, wordt de emmergebeurtenis alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `POST` | `/PailEvents/{id}/restore` | `pail_events_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde emmergebeurtenis terug met `POST /PailEvents/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-pail-commands`
- `api-bag-changes`
