---
name: Verschoon API - Features
description: "Werk met Verschoon Features (FeaturesController, 8 endpoints) via de Verschoon MCP-server: Features die een licentie kan vrijgeven."
---

# Verschoon API - Features

Features die een licentie kan vrijgeven.

- **Controller:** `FeaturesController`
- **Basisroute:** `/Features`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Features` | `features_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle features op die je mag zien met `GET /Features`. |
| `POST` | `/Features` | `features_create` | - | `Feature` (verplicht: `name`) | Aanmaken voeg een nieuwe feature toe met `POST /Features`. |
| `PUT` | `/Features` | `features_update` | - | `Feature` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaande feature op met `PUT /Features`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Features/{id}` | `features_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één feature op aan de hand van het id met `GET /Features/{id}`. Bestaat de feature niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Features/{id}` | `features_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een feature met `DELETE /Features/{id}`. Hiervoor heb je verwijderrechten nodig. Als features dat ondersteunen, wordt de feature alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Features/ByLicense/{licenseId}` | `features_get_by_license` | `licenseId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de features die bij een licentie horen (`GET /Features/ByLicense/{licenseId}`). |
| `GET` | `/Features/Search/{query}` | `features_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek features op naam met `GET /Features/Search/{query}`. |
| `POST` | `/Features/{id}/restore` | `features_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde feature terug met `POST /Features/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-licenses`
- `api-feature-fields`
