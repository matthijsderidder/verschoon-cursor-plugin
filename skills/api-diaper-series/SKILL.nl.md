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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperSeries` | `get_diaper_series` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle luierseries op die je mag zien met `GET /DiaperSeries`. |
| `POST` | `/DiaperSeries` | `post_diaper_series` | - | `DiaperSeries` (verplicht: `name`, `diaperBrandId`) | Aanmaken voeg een nieuwe luierserie toe met `POST /DiaperSeries`. |
| `PUT` | `/DiaperSeries` | `put_diaper_series` | - | `DiaperSeries` (verplicht: `name`, `diaperBrandId`) | Wijzigen sla wijzigingen aan een bestaande luierserie op met `PUT /DiaperSeries`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/DiaperSeries/ByBrand/{brandId}` | `get_diaper_series_by_brand_by_brand_id` | `brandId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de luierseries van een luiermerk (`GET /DiaperSeries/ByBrand/{brandId}`). |
| `GET` | `/DiaperSeries/Search/{query}` | `get_diaper_series_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek luierseries op naam of sleutel met `GET /DiaperSeries/Search/{query}`. |
| `GET` | `/DiaperSeries/{id}` | `get_diaper_series_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één luierserie op aan de hand van het id met `GET /DiaperSeries/{id}`. Bestaat de luierserie niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/DiaperSeries/{id}` | `delete_diaper_series_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een luierserie met `DELETE /DiaperSeries/{id}`. Hiervoor heb je verwijderrechten nodig. Als luierseries dat ondersteunen, wordt de luierserie alleen als verwijderd gemarkeerd en kun je deze later herstellen. |
| `POST` | `/DiaperSeries/{id}/restore` | `post_diaper_series_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde luierserie terug met `POST /DiaperSeries/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diaper-brands`
- `api-diapers`
- `api-diaper-barcodes`
