---
name: Verschoon API - Bestellingen
description: "Werk met Verschoon Bestellingen (OrdersController, 6 endpoints) via de Verschoon MCP-server: Bestellingen."
---

# Verschoon API - Bestellingen

Bestellingen.

- **Controller:** `OrdersController`
- **Basisroute:** `/Orders`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Backofficegegevens: alleen beheerders (Administrators) kunnen deze records zien of wijzigen; andere gebruikers krijgen een lege lijst of 403/404. Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Orders` | `orders_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle bestellingen op die je mag zien met `GET /Orders`. |
| `POST` | `/Orders` | `orders_create` | - | `Order` | Aanmaken voeg een nieuwe bestelling toe met `POST /Orders`. |
| `PUT` | `/Orders` | `orders_update` | - | `Order` | Wijzigen sla wijzigingen aan een bestaande bestelling op met `PUT /Orders`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Orders/{id}` | `orders_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één bestelling op aan de hand van het id met `GET /Orders/{id}`. Bestaat de bestelling niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Orders/{id}` | `orders_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een bestelling met `DELETE /Orders/{id}`. Hiervoor heb je verwijderrechten nodig. Als bestellingen dat ondersteunen, wordt de bestelling alleen als verwijderd gemarkeerd en kun je deze later herstellen. |
| `POST` | `/Orders/{id}/restore` | `orders_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde bestelling terug met `POST /Orders/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.
