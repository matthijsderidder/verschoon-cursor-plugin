---
name: Verschoon API - Luiermerken
description: "Werk met Verschoon Luiermerken (DiaperBrandsController, 7 endpoints) via de Verschoon MCP-server: De merken van luiers."
---

# Verschoon API - Luiermerken

De merken van luiers.

- **Controller:** `DiaperBrandsController`
- **Basisroute:** `/DiaperBrands`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperBrands` | `diaper_brands_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle luiermerken op die je mag zien met `GET /DiaperBrands`. |
| `POST` | `/DiaperBrands` | `diaper_brands_create` | - | `DiaperBrand` (verplicht: `name`) | Aanmaken voeg een nieuw luiermerk toe met `POST /DiaperBrands`. |
| `PUT` | `/DiaperBrands` | `diaper_brands_update` | - | `DiaperBrand` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaand luiermerk op met `PUT /DiaperBrands`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/DiaperBrands/{id}` | `diaper_brands_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één luiermerk op aan de hand van het id met `GET /DiaperBrands/{id}`. Bestaat het luiermerk niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/DiaperBrands/{id}` | `diaper_brands_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een luiermerk met `DELETE /DiaperBrands/{id}`. Hiervoor heb je verwijderrechten nodig. Als luiermerken dat ondersteunen, wordt het luiermerk alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/DiaperBrands/Search/{query}` | `diaper_brands_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek luiermerken op naam met `GET /DiaperBrands/Search/{query}`. |
| `POST` | `/DiaperBrands/{id}/restore` | `diaper_brands_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd luiermerk terug met `POST /DiaperBrands/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diapers`
- `api-diaper-changes`
- `api-diaper-series`
- `api-diaper-barcodes`
