---
name: Verschoon API - Productgroepen
description: "Werk met Verschoon Productgroepen (ProductGroupsController, 7 endpoints) via de Verschoon MCP-server: Groepen van producten."
---

# Verschoon API - Productgroepen

Groepen van producten.

- **Controller:** `ProductGroupsController`
- **Basisroute:** `/ProductGroups`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ProductGroups` | `product_groups_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle productgroepen op die je mag zien met `GET /ProductGroups`. |
| `POST` | `/ProductGroups` | `product_groups_create` | - | `ProductGroup` (verplicht: `name`) | Aanmaken voeg een nieuwe productgroep toe met `POST /ProductGroups`. |
| `PUT` | `/ProductGroups` | `product_groups_update` | - | `ProductGroup` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaande productgroep op met `PUT /ProductGroups`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ProductGroups/{id}` | `product_groups_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één productgroep op aan de hand van het id met `GET /ProductGroups/{id}`. Bestaat de productgroep niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ProductGroups/{id}` | `product_groups_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een productgroep met `DELETE /ProductGroups/{id}`. Hiervoor heb je verwijderrechten nodig. Als productgroepen dat ondersteunen, wordt de productgroep alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/ProductGroups/Search/{query}` | `product_groups_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek productgroepen op naam met `GET /ProductGroups/Search/{query}`. |
| `POST` | `/ProductGroups/{id}/restore` | `product_groups_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde productgroep terug met `POST /ProductGroups/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-products`
