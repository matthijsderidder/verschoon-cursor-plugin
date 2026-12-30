---
name: Verschoon API - Slugs
description: "Werk met Verschoon Slugs (SlugsController, 7 endpoints) via de Verschoon MCP-server: Slugs: korte, leesbare namen die in URL's worden gebruikt."
---

# Verschoon API - Slugs

Slugs: korte, leesbare namen die in URL's worden gebruikt.

- **Controller:** `SlugsController`
- **Basisroute:** `/Slugs`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Slugs` | `slugs_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle slugs op die je mag zien met `GET /Slugs`. |
| `POST` | `/Slugs` | `slugs_create` | - | `Slug` (verplicht: `name`, `path`, `url`) | Aanmaken voeg een nieuwe slug toe met `POST /Slugs`. |
| `PUT` | `/Slugs` | `slugs_update` | - | `Slug` (verplicht: `name`, `path`, `url`) | Wijzigen sla wijzigingen aan een bestaande slug op met `PUT /Slugs`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Slugs/{id}` | `slugs_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één slug op aan de hand van het id met `GET /Slugs/{id}`. Bestaat de slug niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Slugs/{id}` | `slugs_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een slug met `DELETE /Slugs/{id}`. Hiervoor heb je verwijderrechten nodig. Als slugs dat ondersteunen, wordt de slug alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Slugs/Search/{query}` | `slugs_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek slugs op naam met `GET /Slugs/Search/{query}`. |
| `POST` | `/Slugs/{id}/restore` | `slugs_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde slug terug met `POST /Slugs/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-locations`
- `api-projects`
