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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Routes` | `get_routes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle routes op die je mag zien met `GET /Routes`. |
| `POST` | `/Routes` | `post_routes` | - | `Route` (verplicht: `name`) | Aanmaken voeg een nieuwe route toe met `POST /Routes`. |
| `PUT` | `/Routes` | `put_routes` | - | `Route` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaande route op met `PUT /Routes`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Routes/{id}` | `get_routes_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één route op aan de hand van het id met `GET /Routes/{id}`. Bestaat de route niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Routes/{id}` | `delete_routes_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een route met `DELETE /Routes/{id}`. Hiervoor heb je verwijderrechten nodig. Als routes dat ondersteunen, wordt de route alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Routes/Search/{query}` | `get_routes_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek routes op naam met `GET /Routes/Search/{query}`. |
| `GET` | `/Routes/{id}/locations` | `get_routes_by_id_locations` | `id` (path, verplicht) | - | Lijst van locaties van deze route (RouteLocation), gesorteerd op SortOrder. |
| `PUT` | `/Routes/{id}/locations/{locationId}` | `put_routes_by_id_locations_by_location_id` | `id` (path, verplicht), `locationId` (path, verplicht) | `RouteLocationRelationRequest` | Voeg een locatie toe aan deze route of wijzig de positie in de route (alleen beheerders). |
| `DELETE` | `/Routes/{id}/locations/{locationId}` | `delete_routes_by_id_locations_by_location_id` | `id` (path, verplicht), `locationId` (path, verplicht) | - | Verwijder een locatie uit deze route (alleen beheerders). |
| `GET` | `/Routes/{id}/vehicles` | `get_routes_by_id_vehicles` | `id` (path, verplicht) | - | Lijst van voertuigen van deze route (RouteVehicle). |
| `PUT` | `/Routes/{id}/vehicles/{vehicleId}` | `put_routes_by_id_vehicles_by_vehicle_id` | `id` (path, verplicht), `vehicleId` (path, verplicht) | `OwnerRelationRequest` | Koppel een voertuig aan deze route of wijzig het eigendom (alleen beheerders). |
| `DELETE` | `/Routes/{id}/vehicles/{vehicleId}` | `delete_routes_by_id_vehicles_by_vehicle_id` | `id` (path, verplicht), `vehicleId` (path, verplicht) | - | Ontkoppel een voertuig van deze route (alleen beheerders). |
| `POST` | `/Routes/{id}/restore` | `post_routes_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde route terug met `POST /Routes/{id}/restore`. |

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
