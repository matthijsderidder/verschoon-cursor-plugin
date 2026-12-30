---
name: Verschoon API - Voorraadonderdelen
description: "Werk met Verschoon Voorraadonderdelen (StockPartsController, 7 endpoints) via de Verschoon MCP-server: Onderdelen die op voorraad liggen."
---

# Verschoon API - Voorraadonderdelen

Onderdelen die op voorraad liggen.

- **Controller:** `StockPartsController`
- **Basisroute:** `/StockParts`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/StockParts/{id}` | `stock_parts_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één voorraadonderdeel op aan de hand van het id met `GET /StockParts/{id}`. Bestaat het voorraadonderdeel niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/StockParts/{id}` | `stock_parts_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een voorraadonderdeel met `DELETE /StockParts/{id}`. Hiervoor heb je verwijderrechten nodig. Als voorraadonderdelen dat ondersteunen, wordt het voorraadonderdeel alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/StockParts/Search/{query}` | `stock_parts_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek voorraadonderdelen op naam met `GET /StockParts/Search/{query}`. |
| `POST` | `/StockParts` | `stock_parts_create` | - | `StockPart` (verplicht: `name`, `size`, `baseColor`, `accentColor`, `footColor`, `count`) | Aanmaken voeg een nieuw voorraadonderdeel toe met `POST /StockParts`. |
| `PUT` | `/StockParts` | `stock_parts_update` | - | `StockPart` (verplicht: `name`, `size`, `baseColor`, `accentColor`, `footColor`, `count`) | Wijzigen sla wijzigingen aan een bestaand voorraadonderdeel op met `PUT /StockParts`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/StockParts` | `stock_parts_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle voorraadonderdelen op die je mag zien met `GET /StockParts`. |
| `POST` | `/StockParts/{id}/restore` | `stock_parts_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd voorraadonderdeel terug met `POST /StockParts/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-products`
