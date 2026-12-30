---
name: Verschoon API - Contactaanvragen
description: "Werk met Verschoon Contactaanvragen (ContactRequestsController, 7 endpoints) via de Verschoon MCP-server: Aanvragen die via het contactformulier zijn verstuurd."
---

# Verschoon API - Contactaanvragen

Aanvragen die via het contactformulier zijn verstuurd.

- **Controller:** `ContactRequestsController`
- **Basisroute:** `/ContactRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.
- **Nieuwe verzoeken:** `POST /ContactRequests` staat zowel anonieme als ingelogde bezoekers toe een nieuw verzoek in te dienen. Lezen, wijzigen en verwijderen vereist nog steeds toegang. Deze plugin gebruikt MCP met het ingelogde account.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ContactRequests` | `contact_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle contactaanvragen op die je mag zien met `GET /ContactRequests`. |
| `POST` | `/ContactRequests` | `contact_requests_create` | - | `ContactRequest` (verplicht: `name`, `email`, `subject`) | Aanmaken voeg een nieuwe contactaanvraag toe met `POST /ContactRequests`. |
| `PUT` | `/ContactRequests` | `contact_requests_update` | - | `ContactRequest` (verplicht: `name`, `email`, `subject`) | Wijzigen sla wijzigingen aan een bestaande contactaanvraag op met `PUT /ContactRequests`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ContactRequests/{id}` | `contact_requests_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één contactaanvraag op aan de hand van het id met `GET /ContactRequests/{id}`. Bestaat de contactaanvraag niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ContactRequests/{id}` | `contact_requests_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een contactaanvraag met `DELETE /ContactRequests/{id}`. Hiervoor heb je verwijderrechten nodig. Als contactaanvragen dat ondersteunen, wordt de contactaanvraag alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/ContactRequests/Search/{query}` | `contact_requests_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek contactaanvragen op naam met `GET /ContactRequests/Search/{query}`. |
| `POST` | `/ContactRequests/{id}/restore` | `contact_requests_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde contactaanvraag terug met `POST /ContactRequests/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-locations`
