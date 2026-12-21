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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/BagRequests` | `get_bag_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle zakaanvragen op die je mag zien met `GET /BagRequests`. |
| `POST` | `/BagRequests` | `post_bag_requests` | - | `BagRequest` (verplicht: `locationId`) | Aanmaken voeg een nieuwe zakaanvraag toe met `POST /BagRequests`. |
| `PUT` | `/BagRequests` | `put_bag_requests` | - | `BagRequest` (verplicht: `locationId`) | Wijzigen sla wijzigingen aan een bestaande zakaanvraag op met `PUT /BagRequests`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/BagRequests/{id}` | `get_bag_requests_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één zakaanvraag op aan de hand van het id met `GET /BagRequests/{id}`. Bestaat de zakaanvraag niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/BagRequests/{id}` | `delete_bag_requests_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een zakaanvraag met `DELETE /BagRequests/{id}`. Hiervoor heb je verwijderrechten nodig. Als zakaanvragen dat ondersteunen, wordt de zakaanvraag alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/BagRequests/Search/{query}` | `get_bag_requests_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek zakaanvragen op notities met `GET /BagRequests/Search/{query}`. |
| `POST` | `/BagRequests/{id}/restore` | `post_bag_requests_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde zakaanvraag terug met `POST /BagRequests/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-bag-changes`
- `api-pickup-requests`
- `api-locations`
