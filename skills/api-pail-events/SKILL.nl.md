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
- **Handige MCP-tool:** `get_pail_events` (handige read-only lijst met recente gebeurtenissen van één emmer, nieuwste eerst; let op dat de OpenAPI-tool voor `GET /PailEvents` `api_get_pail_events` heet).

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PailEvents` | `api_get_pail_events` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle emmergebeurtenissen op die je mag zien met `GET /PailEvents`. |
| `POST` | `/PailEvents` | `post_pail_events` | - | `PailEvent` (verplicht: `pailId`) | Aanmaken voeg een nieuwe emmergebeurtenis toe met `POST /PailEvents`. |
| `PUT` | `/PailEvents` | `put_pail_events` | - | `PailEvent` (verplicht: `pailId`) | Wijzigen sla wijzigingen aan een bestaande emmergebeurtenis op met `PUT /PailEvents`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/PailEvents/ByPail/{pailId}` | `get_pail_events_by_pail_by_pail_id` | `pailId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de emmergebeurtenissen van een emmer (`GET /PailEvents/ByPail/{pailId}`). |
| `GET` | `/PailEvents/{id}` | `get_pail_events_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één emmergebeurtenis op aan de hand van het id met `GET /PailEvents/{id}`. Bestaat de emmergebeurtenis niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PailEvents/{id}` | `delete_pail_events_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een emmergebeurtenis met `DELETE /PailEvents/{id}`. Hiervoor heb je verwijderrechten nodig. Als emmergebeurtenissen dat ondersteunen, wordt de emmergebeurtenis alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `POST` | `/PailEvents/{id}/restore` | `post_pail_events_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde emmergebeurtenis terug met `POST /PailEvents/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-pail-commands`
- `api-bag-changes`
