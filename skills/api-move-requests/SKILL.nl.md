---
name: Verschoon API - Verhuisaanvragen
description: "Werk met Verschoon Verhuisaanvragen (MoveRequestsController, 7 endpoints) via de Verschoon MCP-server: Aanvragen om een locatie naar een nieuw adres te verhuizen."
---

# Verschoon API - Verhuisaanvragen

Aanvragen om een locatie naar een nieuw adres te verhuizen.

- **Controller:** `MoveRequestsController`
- **Basisroute:** `/MoveRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.
- **Postcodes:** Nederlandse postcodes worden compact opgeslagen, zonder spatie en met hoofdletters (bijvoorbeeld `1234AB`). De API en MCP normaliseren postcodes en geven ze terug zoals ze zijn opgeslagen. Gebruik voor weergave aan de gebruiker `1234 AB`.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/MoveRequests` | `move_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Verhuisaanvragen die je mag zien. |
| `POST` | `/MoveRequests` | `move_requests_create` | - | `MoveRequest` (verplicht: `currentLocationId`, `moveDate`, `zipCode`) | Vraagt aan om een locatie naar een nieuw adres te verhuizen (hiervoor heb je schrijfrechten op de huidige locatie nodig). De server controleert het ophaalgebied en beheerders krijgen een melding. |
| `PUT` | `/MoveRequests` | `move_requests_update` | - | `MoveRequest` (verplicht: `currentLocationId`, `moveDate`, `zipCode`) | Wijzigt een verhuisaanvraag (hiervoor heb je schrijfrechten op de huidige locatie nodig). Het ophaalgebied wordt opnieuw gecontroleerd; alleen beheerders kunnen de status en de nieuwe locatie wijzigen. |
| `GET` | `/MoveRequests/check-address` | `move_requests_check_address` | `zipCode` (query), `addressNumber` (query), `addressAddition` (query) | - | Zoekt een adres op en controleert of het in een actief ophaalgebied ligt (`AddressCheckResult`: `resolved`, `street`, `city`, `inCollectionArea`, `collectionAreaName`). |
| `GET` | `/MoveRequests/{id}` | `move_requests_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één verhuisaanvraag op aan de hand van het id met `GET /MoveRequests/{id}`. Bestaat de verhuisaanvraag niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/MoveRequests/{id}` | `move_requests_delete` | `id` (path, verplicht) | - | Verwijdert een verhuisaanvraag (soft delete; hiervoor heb je verwijderrechten op de locatie nodig). |
| `POST` | `/MoveRequests/{id}/restore` | `move_requests_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde verhuisaanvraag terug met `POST /MoveRequests/{id}/restore`. |

## Velden (`MoveRequest`)

- `currentLocationId`, `moveDate`, `zipCode`, `addressNumber`, `addressAddition`, `addressStreet`, `city`.
- `newLocationId`: de nieuwe locatie, ingesteld door beheerders.
- `inCollectionArea`: of het nieuwe adres in een actief ophaalgebied ligt (gecontroleerd door de server).
- `movePail`: of de emmer meeverhuist; `notes`.
- `state` (`RequestState`): `NotSet`, `New`, `Paused`, `Accepted`, `Rejected`, `InProgress`, `Completed`; alleen beheerders kunnen dit wijzigen.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-locations`
- `api-collection-areas`
- `api-pail-requests`
