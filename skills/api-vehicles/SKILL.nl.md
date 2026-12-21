---
name: Verschoon API - Voertuigen
description: "Werk met Verschoon Voertuigen (VehiclesController, 7 endpoints) via de Verschoon MCP-server: Voertuigen die worden gebruikt voor het ophalen van zakken."
---

# Verschoon API - Voertuigen

Voertuigen die worden gebruikt voor het ophalen van zakken.

- **Controller:** `VehiclesController`
- **Basisroute:** `/Vehicles`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Vehicles` | `get_vehicles` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle voertuigen op die je mag zien met `GET /Vehicles`. |
| `POST` | `/Vehicles` | `post_vehicles` | - | `Vehicle` (verplicht: `name`, `bagCapacity`, `type`, `ownership`) | Aanmaken voeg een nieuw voertuig toe met `POST /Vehicles`. |
| `PUT` | `/Vehicles` | `put_vehicles` | - | `Vehicle` (verplicht: `name`, `bagCapacity`, `type`, `ownership`) | Wijzigen sla wijzigingen aan een bestaand voertuig op met `PUT /Vehicles`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Vehicles/{id}` | `get_vehicles_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één voertuig op aan de hand van het id met `GET /Vehicles/{id}`. Bestaat het voertuig niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Vehicles/{id}` | `delete_vehicles_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een voertuig met `DELETE /Vehicles/{id}`. Hiervoor heb je verwijderrechten nodig. Als voertuigen dat ondersteunen, wordt het voertuig alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/Vehicles/Search/{query}` | `get_vehicles_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek voertuigen op naam met `GET /Vehicles/Search/{query}`. |
| `POST` | `/Vehicles/{id}/restore` | `post_vehicles_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd voertuig terug met `POST /Vehicles/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-routes`
- `api-trips`
