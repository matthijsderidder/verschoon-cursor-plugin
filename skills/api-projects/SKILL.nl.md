---
name: Verschoon API - Projecten
description: "Werk met Verschoon Projecten (ProjectsController, 10 endpoints) via de Verschoon MCP-server: Projecten."
---

# Verschoon API - Projecten

Projecten.

- **Controller:** `ProjectsController`
- **Basisroute:** `/Projects`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Projects` | `projects_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle projecten op die je mag zien met `GET /Projects`. |
| `POST` | `/Projects` | `projects_create` | - | `Project` (verplicht: `name`) | Aanmaken voeg een nieuw project toe met `POST /Projects`. |
| `PUT` | `/Projects` | `projects_update` | - | `Project` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaand project op met `PUT /Projects`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Projects/{id}` | `projects_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één project op aan de hand van het id met `GET /Projects/{id}`. Bestaat het project niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Projects/{id}` | `projects_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een project met `DELETE /Projects/{id}`. Hiervoor heb je verwijderrechten nodig. Als projecten dat ondersteunen, wordt het project alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/Projects/Search/{query}` | `projects_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek projecten op naam met `GET /Projects/Search/{query}`. |
| `GET` | `/Projects/{id}/locations` | `projects_get_locations` | `id` (path, verplicht) | - | Lijst van locaties gekoppeld aan dit project (ProjectLocation) die je mag zien. |
| `PUT` | `/Projects/{id}/locations/{locationId}` | `projects_put_location` | `id` (path, verplicht), `locationId` (path, verplicht) | - | Koppel een locatie aan dit project; doet niets als de koppeling al bestaat (alleen beheerders). |
| `DELETE` | `/Projects/{id}/locations/{locationId}` | `projects_delete_location` | `id` (path, verplicht), `locationId` (path, verplicht) | - | Ontkoppel een locatie van dit project (alleen beheerders). |
| `POST` | `/Projects/{id}/restore` | `projects_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd project terug met `POST /Projects/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-locations`
