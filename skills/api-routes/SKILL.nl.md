---
name: Verschoon API - Routes
description: "Werk met Verschoon Routes (RoutesController, 13 endpoints) via de Verschoon MCP-server: Routes die worden gebruikt voor het ophalen van zakken."
---

# Verschoon API - Routes

Routes die worden gebruikt voor het ophalen van zakken.

- **Controller:** `RoutesController`
- **Basisroute:** `/Routes`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Routes` | `routes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle routes op die je mag zien met `GET /Routes`. |
| `POST` | `/Routes` | `routes_create` | - | `Route` (verplicht: `name`) | Aanmaken voeg een nieuwe route toe met `POST /Routes`. |
| `PUT` | `/Routes` | `routes_update` | - | `Route` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaande route op met `PUT /Routes`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Routes/{id}` | `routes_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één route op aan de hand van het id met `GET /Routes/{id}`. Bestaat de route niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Routes/{id}` | `routes_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een route met `DELETE /Routes/{id}`. Hiervoor heb je verwijderrechten nodig. Als routes dat ondersteunen, wordt de route alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Routes/Search/{query}` | `routes_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek routes op naam met `GET /Routes/Search/{query}`. |
| `GET` | `/Routes/{id}/locations` | `routes_get_locations` | `id` (path, verplicht) | - | Lijst van locaties van deze route (RouteLocation), gesorteerd op SortOrder. |
| `PUT` | `/Routes/{id}/locations/{locationId}` | `routes_put_location` | `id` (path, verplicht), `locationId` (path, verplicht) | `RouteLocationRelationRequest` | Voeg een locatie toe aan deze route of wijzig de positie in de route (alleen beheerders). |
| `DELETE` | `/Routes/{id}/locations/{locationId}` | `routes_delete_location` | `id` (path, verplicht), `locationId` (path, verplicht) | - | Verwijder een locatie uit deze route (alleen beheerders). |
| `GET` | `/Routes/{id}/vehicles` | `routes_get_vehicles` | `id` (path, verplicht) | - | Lijst van voertuigen van deze route (RouteVehicle). |
| `PUT` | `/Routes/{id}/vehicles/{vehicleId}` | `routes_put_vehicle` | `id` (path, verplicht), `vehicleId` (path, verplicht) | - | Koppel een voertuig aan deze route; doet niets als de koppeling al bestaat (alleen beheerders). |
| `DELETE` | `/Routes/{id}/vehicles/{vehicleId}` | `routes_delete_vehicle` | `id` (path, verplicht), `vehicleId` (path, verplicht) | - | Ontkoppel een voertuig van deze route (alleen beheerders). |
| `POST` | `/Routes/{id}/restore` | `routes_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde route terug met `POST /Routes/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-trips`
- `api-vehicles`
- `api-locations`
- `api-collection-areas`
