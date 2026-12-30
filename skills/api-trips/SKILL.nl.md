---
name: Verschoon API - Ritten
description: "Werk met Verschoon Ritten (TripsController, 20 endpoints) via de Verschoon MCP-server: Ophaalritten: ritten plannen, starten, afronden, annuleren en ritstops beheren."
---

# Verschoon API - Ritten

Ophaalritten: ritten plannen, starten, afronden, annuleren en ritstops beheren.

- **Controller:** `TripsController`
- **Basisroute:** `/Trips`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Trips` | `trips_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst van alle ritten die je mag zien. |
| `POST` | `/Trips` | `trips_create` | - | `Trip` (verplicht: `name`, `status`, `plannedStart`, `vehicleId`, `driverId`, `bagCapacity`) | Maak een nieuwe rit aan. |
| `PUT` | `/Trips` | `trips_update` | - | `Trip` (verplicht: `name`, `status`, `plannedStart`, `vehicleId`, `driverId`, `bagCapacity`) | Werk een bestaande rit bij (vereist schrijfrechten). |
| `GET` | `/Trips/{id}` | `trips_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Haal één rit op aan de hand van het id (404 als niet gevonden of geen toegang). |
| `DELETE` | `/Trips/{id}` | `trips_delete` | `id` (path, verplicht) | - | Verwijder een rit (soft delete, vereist verwijderrechten). |
| `GET` | `/Trips/Search/{query}` | `trips_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoek ritten op zoektekst. |
| `GET` | `/Trips/Driver/{personId}` | `trips_get_by_driver` | `personId` (path, verplicht), `from` (query), `to` (query), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter ritten van een specifieke chauffeur (persoon). |
| `GET` | `/Trips/Vehicle/{vehicleId}` | `trips_get_by_vehicle` | `vehicleId` (path, verplicht), `from` (query), `to` (query), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter ritten van een specifiek voertuig. |
| `POST` | `/Trips/{id}/restore` | `trips_restore` | `id` (path, verplicht) | - | Herstel een verwijderde rit. |
| `POST` | `/Trips/Plan` | `trips_plan` | - | `TripPlanRequest` | Plan een nieuwe rit op basis van een route of planning. |
| `POST` | `/Trips/{id}/Start` | `trips_start` | `id` (path, verplicht) | - | Markeer een rit als gestart. |
| `POST` | `/Trips/{id}/Finish` | `trips_finish` | `id` (path, verplicht) | - | Markeer een rit als afgerond. |
| `POST` | `/Trips/{id}/Cancel` | `trips_cancel` | `id` (path, verplicht) | - | Annuleer een rit. |
| `GET` | `/Trips/{id}/Stops` | `trips_get_stops` | `id` (path, verplicht) | - | Lijst van alle stops van een rit. |
| `POST` | `/Trips/{id}/Stops` | `trips_add_stop` | `id` (path, verplicht) | `TripStop` (verplicht: `tripId`, `locationId`, `sortOrder`, `type`, `status`, `plannedBags`...) | Voeg een stop toe aan een rit. |
| `PUT` | `/Trips/{id}/Stops/{stopId}` | `trips_update_stop` | `id` (path, verplicht), `stopId` (path, verplicht) | `TripStop` (verplicht: `tripId`, `locationId`, `sortOrder`, `type`, `status`, `plannedBags`...) | Werk een stop van een rit bij. |
| `DELETE` | `/Trips/{id}/Stops/{stopId}` | `trips_delete_stop` | `id` (path, verplicht), `stopId` (path, verplicht) | - | Verwijder een stop van een rit. |
| `POST` | `/Trips/{id}/Stops/{stopId}/Complete` | `trips_complete_stop` | `id` (path, verplicht), `stopId` (path, verplicht) | JSON body | Markeer een ritstop als voltooid. |
| `GET` | `/Trips/my-stops` | `trips_get_my_stops` | `from` (query), `to` (query), `locationId` (query), `skip` (query), `take` (query) | - | Geplande en eerdere ophalingen (ritstops, `TripPickup`) op je eigen locaties, voor een agenda. Bevat niet de chauffeur of de andere stops van de rit. |
| `GET` | `/Trips/my-pickup-days` | `trips_get_my_pickup_days` | `from` (query), `to` (query), `locationId` (query) | - | De ophaaldagen (`PickupDay`) op je eigen locaties tussen twee datums (beide inclusief): geprojecteerd uit het ophaalschema (ophaalgebied, locatie-overrides, interval), ingepland door een rit, of extra ophalingen die voor een dag zijn aangevraagd, met afwezigheden, ophaalkeuzes en aankondigingen. Zonder datums wordt de huidige maand teruggegeven. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-routes`
- `api-vehicles`
- `api-persons`
- `api-locations`
- `api-pickup-overrides`
- `api-calendar`
