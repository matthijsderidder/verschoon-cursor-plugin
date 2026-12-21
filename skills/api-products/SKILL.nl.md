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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Products` | `get_products` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle producten op die je mag zien met `GET /Products`. |
| `POST` | `/Products` | `post_products` | - | `Product` (verplicht: `name`, `productGroupId`) | Aanmaken voeg een nieuw product toe met `POST /Products`. |
| `PUT` | `/Products` | `put_products` | - | `Product` (verplicht: `name`, `productGroupId`) | Wijzigen sla wijzigingen aan een bestaand product op met `PUT /Products`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Products/ByGroup/{groupId}` | `get_products_by_group_by_group_id` | `groupId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de producten van een groep (`GET /Products/ByGroup/{groupId}`). |
| `GET` | `/Products/{id}` | `get_products_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één product op aan de hand van het id met `GET /Products/{id}`. Bestaat het product niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Products/{id}` | `delete_products_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een product met `DELETE /Products/{id}`. Hiervoor heb je verwijderrechten nodig. Als producten dat ondersteunen, wordt het product alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/Products/Search/{query}` | `get_products_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek producten op naam met `GET /Products/Search/{query}`. |
| `POST` | `/Products/{id}/restore` | `post_products_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd product terug met `POST /Products/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-product-groups`
- `api-stock-parts`
