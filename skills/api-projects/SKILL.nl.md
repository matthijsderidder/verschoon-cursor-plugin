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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Projects` | `get_projects` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle projecten op die je mag zien met `GET /Projects`. |
| `POST` | `/Projects` | `post_projects` | - | `Project` (verplicht: `name`) | Aanmaken voeg een nieuw project toe met `POST /Projects`. |
| `PUT` | `/Projects` | `put_projects` | - | `Project` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaand project op met `PUT /Projects`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Projects/{id}` | `get_projects_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één project op aan de hand van het id met `GET /Projects/{id}`. Bestaat het project niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Projects/{id}` | `delete_projects_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een project met `DELETE /Projects/{id}`. Hiervoor heb je verwijderrechten nodig. Als projecten dat ondersteunen, wordt het project alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/Projects/Search/{query}` | `get_projects_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek projecten op naam met `GET /Projects/Search/{query}`. |
| `GET` | `/Projects/{id}/locations` | `get_projects_by_id_locations` | `id` (path, verplicht) | - | Lijst van locaties gekoppeld aan dit project (ProjectLocation) die je mag zien. |
| `PUT` | `/Projects/{id}/locations/{locationId}` | `put_projects_by_id_locations_by_location_id` | `id` (path, verplicht), `locationId` (path, verplicht) | `OwnerRelationRequest` | Koppel een locatie aan dit project of wijzig het eigendom (alleen beheerders). |
| `DELETE` | `/Projects/{id}/locations/{locationId}` | `delete_projects_by_id_locations_by_location_id` | `id` (path, verplicht), `locationId` (path, verplicht) | - | Ontkoppel een locatie van dit project (alleen beheerders). |
| `POST` | `/Projects/{id}/restore` | `post_projects_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd project terug met `POST /Projects/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-locations`
