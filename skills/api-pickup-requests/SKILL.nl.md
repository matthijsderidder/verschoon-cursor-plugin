---
name: Verschoon API - Ophaalaanvragen
description: "Werk met Verschoon Ophaalaanvragen (PickupRequestsController, 7 endpoints) via de Verschoon MCP-server: Aanvragen om zakken te laten ophalen."
---

# Verschoon API - Ophaalaanvragen

Aanvragen om zakken te laten ophalen.

- **Controller:** `PickupRequestsController`
- **Basisroute:** `/PickupRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PickupRequests` | `get_pickup_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle ophaalaanvragen op die je mag zien met `GET /PickupRequests`. |
| `POST` | `/PickupRequests` | `post_pickup_requests` | - | `PickupRequest` (verplicht: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Aanmaken voeg een nieuwe ophaalaanvraag toe met `POST /PickupRequests`. |
| `PUT` | `/PickupRequests` | `put_pickup_requests` | - | `PickupRequest` (verplicht: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Wijzigen sla wijzigingen aan een bestaande ophaalaanvraag op met `PUT /PickupRequests`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/PickupRequests/{id}` | `get_pickup_requests_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één ophaalaanvraag op aan de hand van het id met `GET /PickupRequests/{id}`. Bestaat de ophaalaanvraag niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PickupRequests/{id}` | `delete_pickup_requests_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een ophaalaanvraag met `DELETE /PickupRequests/{id}`. Hiervoor heb je verwijderrechten nodig. Als ophaalaanvragen dat ondersteunen, wordt de ophaalaanvraag alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/PickupRequests/Search/{query}` | `get_pickup_requests_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek ophaalaanvragen op naam met `GET /PickupRequests/Search/{query}`. |
| `POST` | `/PickupRequests/{id}/restore` | `post_pickup_requests_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde ophaalaanvraag terug met `POST /PickupRequests/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-bag-requests`
- `api-routes`
- `api-trips`
- `api-locations`
- `api-pickup-overrides`
