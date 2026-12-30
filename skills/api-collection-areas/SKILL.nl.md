---
name: Verschoon API - Ophaalgebieden
description: "Werk met Verschoon Ophaalgebieden (CollectionAreasController, 7 endpoints) via de Verschoon MCP-server: De gebieden waarin zakken worden opgehaald."
---

# Verschoon API - Ophaalgebieden

De gebieden waarin zakken worden opgehaald.

- **Controller:** `CollectionAreasController`
- **Basisroute:** `/CollectionAreas`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/CollectionAreas` | `collection_areas_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle ophaalgebieden op die je mag zien met `GET /CollectionAreas`. |
| `POST` | `/CollectionAreas` | `collection_areas_create` | - | `CollectionArea` (verplicht: `name`, `zipCodeNumbers`, `city`) | Aanmaken voeg een nieuw ophaalgebied toe met `POST /CollectionAreas`. |
| `PUT` | `/CollectionAreas` | `collection_areas_update` | - | `CollectionArea` (verplicht: `name`, `zipCodeNumbers`, `city`) | Wijzigen sla wijzigingen aan een bestaand ophaalgebied op met `PUT /CollectionAreas`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/CollectionAreas/{id}` | `collection_areas_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één ophaalgebied op aan de hand van het id met `GET /CollectionAreas/{id}`. Bestaat het ophaalgebied niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/CollectionAreas/{id}` | `collection_areas_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een ophaalgebied met `DELETE /CollectionAreas/{id}`. Hiervoor heb je verwijderrechten nodig. Als ophaalgebieden dat ondersteunen, wordt het ophaalgebied alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/CollectionAreas/Search/{query}` | `collection_areas_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek ophaalgebieden op naam met `GET /CollectionAreas/Search/{query}`. |
| `POST` | `/CollectionAreas/{id}/restore` | `collection_areas_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd ophaalgebied terug met `POST /CollectionAreas/{id}/restore`. |

## Velden

- **municipalityName**: de gemeente van het ophaalgebied (optioneel).

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-routes`
- `api-locations`
