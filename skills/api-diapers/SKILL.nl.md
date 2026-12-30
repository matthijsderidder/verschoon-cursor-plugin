---
name: Verschoon API - Luiers
description: "Werk met Verschoon Luiers (DiapersController, 8 endpoints) via de Verschoon MCP-server: Luiers, elk horend bij een luiermerk."
---

# Verschoon API - Luiers

Luiers, elk horend bij een luiermerk.

- **Controller:** `DiapersController`
- **Basisroute:** `/Diapers`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Diapers` | `diapers_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle luiers op die je mag zien met `GET /Diapers`. |
| `POST` | `/Diapers` | `diapers_create` | - | `Diaper` (verplicht: `name`, `diaperBrandId`) | Aanmaken voeg een nieuwe luier toe met `POST /Diapers`. |
| `PUT` | `/Diapers` | `diapers_update` | - | `Diaper` (verplicht: `name`, `diaperBrandId`) | Wijzigen sla wijzigingen aan een bestaande luier op met `PUT /Diapers`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Diapers/ByBrand/{brandId}` | `diapers_get_by_brand` | `brandId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de luiers van een luiermerk (`GET /Diapers/ByBrand/{brandId}`). |
| `GET` | `/Diapers/{id}` | `diapers_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één luier op aan de hand van het id met `GET /Diapers/{id}`. Bestaat de luier niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Diapers/{id}` | `diapers_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een luier met `DELETE /Diapers/{id}`. Hiervoor heb je verwijderrechten nodig. Als luiers dat ondersteunen, wordt de luier alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Diapers/Search/{query}` | `diapers_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek luiers op naam met `GET /Diapers/Search/{query}`. |
| `POST` | `/Diapers/{id}/restore` | `diapers_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde luier terug met `POST /Diapers/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diaper-brands`
- `api-diaper-changes`
- `api-diaper-series`
- `api-diaper-barcodes`
