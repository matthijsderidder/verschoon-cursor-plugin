---
name: Verschoon API - Deelnameaanvragen
description: "Werk met Verschoon Deelnameaanvragen (JoinRequestsController, 7 endpoints) via de Verschoon MCP-server: Aanvragen om deel te nemen."
---

# Verschoon API - Deelnameaanvragen

Aanvragen om deel te nemen.

- **Controller:** `JoinRequestsController`
- **Basisroute:** `/JoinRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/JoinRequests` | `get_join_requests` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle deelnameaanvragen op die je mag zien met `GET /JoinRequests`. |
| `POST` | `/JoinRequests` | `post_join_requests` | - | `JoinRequest` (verplicht: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Aanmaken voeg een nieuwe deelnameaanvraag toe met `POST /JoinRequests`. |
| `PUT` | `/JoinRequests` | `put_join_requests` | - | `JoinRequest` (verplicht: `name`, `zipCode`, `addressNumber`, `phoneNumber`, `locationId`) | Wijzigen sla wijzigingen aan een bestaande deelnameaanvraag op met `PUT /JoinRequests`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/JoinRequests/{id}` | `get_join_requests_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één deelnameaanvraag op aan de hand van het id met `GET /JoinRequests/{id}`. Bestaat de deelnameaanvraag niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/JoinRequests/{id}` | `delete_join_requests_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een deelnameaanvraag met `DELETE /JoinRequests/{id}`. Hiervoor heb je verwijderrechten nodig. Als deelnameaanvragen dat ondersteunen, wordt de deelnameaanvraag alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/JoinRequests/Search/{query}` | `get_join_requests_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek deelnameaanvragen op naam met `GET /JoinRequests/Search/{query}`. |
| `POST` | `/JoinRequests/{id}/restore` | `post_join_requests_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde deelnameaanvraag terug met `POST /JoinRequests/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-groups`
- `api-share-invitations`
