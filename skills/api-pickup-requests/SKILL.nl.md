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
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.
- **Postcodes:** Nederlandse postcodes worden compact opgeslagen, zonder spatie en met hoofdletters (bijvoorbeeld `1234AB`). De API en MCP normaliseren postcodes en geven ze terug zoals ze zijn opgeslagen. Gebruik voor weergave aan de gebruiker `1234 AB`.
- **Nieuwe verzoeken:** `POST /PickupRequests` staat zowel anonieme als ingelogde bezoekers toe een nieuw verzoek in te dienen. Lezen, wijzigen en verwijderen vereist nog steeds toegang. Deze plugin gebruikt MCP met het ingelogde account.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PickupRequests` | `pickup_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle ophaalaanvragen op die je mag zien met `GET /PickupRequests`. |
| `POST` | `/PickupRequests` | `pickup_requests_create` | - | `PickupRequest` (verplicht: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Aanmaken voeg een nieuwe ophaalaanvraag toe met `POST /PickupRequests`. |
| `PUT` | `/PickupRequests` | `pickup_requests_update` | - | `PickupRequest` (verplicht: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Wijzigen sla wijzigingen aan een bestaande ophaalaanvraag op met `PUT /PickupRequests`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/PickupRequests/{id}` | `pickup_requests_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één ophaalaanvraag op aan de hand van het id met `GET /PickupRequests/{id}`. Bestaat de ophaalaanvraag niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PickupRequests/{id}` | `pickup_requests_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een ophaalaanvraag met `DELETE /PickupRequests/{id}`. Hiervoor heb je verwijderrechten nodig. Als ophaalaanvragen dat ondersteunen, wordt de ophaalaanvraag alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/PickupRequests/Search/{query}` | `pickup_requests_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek ophaalaanvragen op naam met `GET /PickupRequests/Search/{query}`. |
| `POST` | `/PickupRequests/{id}/restore` | `pickup_requests_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde ophaalaanvraag terug met `POST /PickupRequests/{id}/restore`. |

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
