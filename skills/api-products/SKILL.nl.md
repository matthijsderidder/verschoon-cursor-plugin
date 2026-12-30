---
name: Verschoon API - Producten
description: "Werk met Verschoon Producten (ProductsController, 8 endpoints) via de Verschoon MCP-server: Producten, elk horend bij een productgroep."
---

# Verschoon API - Producten

Producten, elk horend bij een productgroep.

- **Controller:** `ProductsController`
- **Basisroute:** `/Products`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Products` | `products_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle producten op die je mag zien met `GET /Products`. |
| `POST` | `/Products` | `products_create` | - | `Product` (verplicht: `name`, `productGroupId`) | Aanmaken voeg een nieuw product toe met `POST /Products`. |
| `PUT` | `/Products` | `products_update` | - | `Product` (verplicht: `name`, `productGroupId`) | Wijzigen sla wijzigingen aan een bestaand product op met `PUT /Products`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Products/ByGroup/{groupId}` | `products_get_by_brand` | `groupId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de producten van een groep (`GET /Products/ByGroup/{groupId}`). |
| `GET` | `/Products/{id}` | `products_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één product op aan de hand van het id met `GET /Products/{id}`. Bestaat het product niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Products/{id}` | `products_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een product met `DELETE /Products/{id}`. Hiervoor heb je verwijderrechten nodig. Als producten dat ondersteunen, wordt het product alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/Products/Search/{query}` | `products_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek producten op naam met `GET /Products/Search/{query}`. |
| `POST` | `/Products/{id}/restore` | `products_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd product terug met `POST /Products/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-product-groups`
- `api-stock-parts`
