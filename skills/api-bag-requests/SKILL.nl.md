---
name: Verschoon API - Zakaanvragen
description: "Werk met Verschoon Zakaanvragen (BagRequestsController, 7 endpoints) via de Verschoon MCP-server: Aanvragen voor nieuwe zakken."
---

# Verschoon API - Zakaanvragen

Aanvragen voor nieuwe zakken.

- **Controller:** `BagRequestsController`
- **Basisroute:** `/BagRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/BagRequests` | `bag_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle zakaanvragen op die je mag zien met `GET /BagRequests`. |
| `POST` | `/BagRequests` | `bag_requests_create` | - | `BagRequest` (verplicht: `locationId`) | Aanmaken voeg een nieuwe zakaanvraag toe met `POST /BagRequests`. |
| `PUT` | `/BagRequests` | `bag_requests_update` | - | `BagRequest` (verplicht: `locationId`) | Wijzigen sla wijzigingen aan een bestaande zakaanvraag op met `PUT /BagRequests`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/BagRequests/{id}` | `bag_requests_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één zakaanvraag op aan de hand van het id met `GET /BagRequests/{id}`. Bestaat de zakaanvraag niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/BagRequests/{id}` | `bag_requests_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een zakaanvraag met `DELETE /BagRequests/{id}`. Hiervoor heb je verwijderrechten nodig. Als zakaanvragen dat ondersteunen, wordt de zakaanvraag alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/BagRequests/Search/{query}` | `bag_requests_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek zakaanvragen op notities met `GET /BagRequests/Search/{query}`. |
| `POST` | `/BagRequests/{id}/restore` | `bag_requests_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde zakaanvraag terug met `POST /BagRequests/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-bag-changes`
- `api-pickup-requests`
- `api-locations`
