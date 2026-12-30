---
name: Verschoon API - Luierseries
description: "Werk met Verschoon Luierseries (DiaperSeriesController, 8 endpoints) via de Verschoon MCP-server: Luierseries, elk horend bij een luiermerk en met de luiers (maten) van die serie."
---

# Verschoon API - Luierseries

Luierseries, elk horend bij een luiermerk en met de luiers (maten) van die serie.

- **Controller:** `DiaperSeriesController`
- **Basisroute:** `/DiaperSeries`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperSeries` | `diaper_series_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle luierseries op die je mag zien met `GET /DiaperSeries`. |
| `POST` | `/DiaperSeries` | `diaper_series_create` | - | `DiaperSeries` (verplicht: `name`, `diaperBrandId`) | Aanmaken voeg een nieuwe luierserie toe met `POST /DiaperSeries`. |
| `PUT` | `/DiaperSeries` | `diaper_series_update` | - | `DiaperSeries` (verplicht: `name`, `diaperBrandId`) | Wijzigen sla wijzigingen aan een bestaande luierserie op met `PUT /DiaperSeries`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/DiaperSeries/ByBrand/{brandId}` | `diaper_series_get_by_brand` | `brandId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de luierseries van een luiermerk (`GET /DiaperSeries/ByBrand/{brandId}`). |
| `GET` | `/DiaperSeries/Search/{query}` | `diaper_series_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek luierseries op naam of sleutel met `GET /DiaperSeries/Search/{query}`. |
| `GET` | `/DiaperSeries/{id}` | `diaper_series_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één luierserie op aan de hand van het id met `GET /DiaperSeries/{id}`. Bestaat de luierserie niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/DiaperSeries/{id}` | `diaper_series_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een luierserie met `DELETE /DiaperSeries/{id}`. Hiervoor heb je verwijderrechten nodig. Als luierseries dat ondersteunen, wordt de luierserie alleen als verwijderd gemarkeerd en kun je deze later herstellen. |
| `POST` | `/DiaperSeries/{id}/restore` | `diaper_series_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde luierserie terug met `POST /DiaperSeries/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diaper-brands`
- `api-diapers`
- `api-diaper-barcodes`
