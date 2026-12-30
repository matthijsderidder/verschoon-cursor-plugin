---
name: Verschoon API - Groepen
description: "Werk met Verschoon Groepen (GroupsController, 19 endpoints) via de Verschoon MCP-server: Groepen zoals families, organisaties en kinderdagverblijven, samen met hun leden."
---

# Verschoon API - Groepen

Groepen zoals families, organisaties en kinderdagverblijven, samen met hun leden.

- **Controller:** `GroupsController`
- **Basisroute:** `/Groups`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Groups/{id}/users` | `groups_get_users` | `id` (path, verplicht) | - | Leden `GET /Groups/{id}/users` toont de gebruikers van een groep en hun toegangsrechten. Met `PUT /Groups/{id}/users/{userId}` wijzig je de toegang van een gebruiker, en met `DELETE /Groups/{id}/users/{userId}` verwijder je een gebruiker. De laatste eigenaar kan niet worden gedegradeerd of verwijderd. |
| `PUT` | `/Groups/{id}/users/{userId}` | `groups_put_user` | `id` (path, verplicht), `userId` (path, verplicht) | `RelationAccess` | Wijzig de toegang van een gebruiker op deze groep (vereist ManageMembers; Owner toekennen of intrekken vereist Owner). |
| `DELETE` | `/Groups/{id}/users/{userId}` | `groups_delete_user` | `id` (path, verplicht), `userId` (path, verplicht) | - | Verwijder een gebruiker uit deze groep (vereist ManageMembers, of de gebruiker zelf; een Owner verwijderen vereist Owner). |
| `GET` | `/Groups/{id}/persons` | `groups_get_persons` | `id` (path, verplicht) | - | Personen `GET /Groups/{id}/persons` toont de personen die bij een groep horen, samen met de toegang die de groep tot elk van hen heeft. |
| `PUT` | `/Groups/{id}/persons/{personId}` | `groups_put_person` | `id` (path, verplicht), `personId` (path, verplicht) | `PersonGroupRelationRequest` | Koppel een persoon aan deze groep of wijzig de toegang van de groep op de persoon (vereist ManageMembers op de groep). |
| `DELETE` | `/Groups/{id}/persons/{personId}` | `groups_delete_person` | `id` (path, verplicht), `personId` (path, verplicht) | - | Ontkoppel een persoon van deze groep (vereist ManageMembers op de groep). |
| `GET` | `/Groups/{id}/locations` | `groups_get_locations` | `id` (path, verplicht) | - | Lijst van locaties gekoppeld aan deze groep (LocationGroup) die je mag zien. |
| `PUT` | `/Groups/{id}/locations/{locationId}` | `groups_put_location` | `id` (path, verplicht), `locationId` (path, verplicht) | `RelationAccess` | Koppel een locatie aan deze groep of wijzig de toegang van de groep op de locatie (vereist ManageMembers op de groep en Write op de locatie; Owner toekennen of intrekken vereist Owner op de groep). |
| `DELETE` | `/Groups/{id}/locations/{locationId}` | `groups_delete_location` | `id` (path, verplicht), `locationId` (path, verplicht) | - | Ontkoppel een locatie van deze groep (vereist ManageMembers op de groep en Write op de locatie). |
| `GET` | `/Groups/ByLocation/{locationId}` | `groups_get_by_location` | `locationId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de groepen van een locatie (`GET /Groups/ByLocation/{locationId}`) of waarvan een persoon lid is (`GET /Groups/ByPerson/{personId}`) of waarvan een gebruiker lid is (`GET /Groups/ByUser/{userId}`). |
| `GET` | `/Groups/ByPerson/{personId}` | `groups_get_by_person` | `personId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter groepen waar een persoon lid van is en die je mag zien. |
| `GET` | `/Groups/ByUser/{userId}` | `groups_get_by_user` | `userId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter groepen waar een gebruiker lid van is en die je mag zien. |
| `GET` | `/Groups/{id}` | `groups_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één groep op aan de hand van het id met `GET /Groups/{id}`. Bestaat de groep niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Groups/{id}` | `groups_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een groep met `DELETE /Groups/{id}`. Hiervoor heb je verwijderrechten nodig. Als groepen dat ondersteunen, wordt de groep alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Groups/Search/{query}` | `groups_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek groepen op naam met `GET /Groups/Search/{query}`. |
| `POST` | `/Groups` | `groups_create` | - | `Group` (verplicht: `name`) | Aanmaken voeg een nieuwe groep toe met `POST /Groups`. Je wordt zelf eigenaar van de nieuwe groep. |
| `PUT` | `/Groups` | `groups_update` | - | `Group` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaande groep op met `PUT /Groups`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Groups` | `groups_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle groepen op die je mag zien met `GET /Groups`. |
| `POST` | `/Groups/{id}/restore` | `groups_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde groep terug met `POST /Groups/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `account-link-and-migrate`
- `api-users`
- `api-persons`
- `api-locations`
- `api-licenses`
- `api-join-requests`
- `api-share-invitations`
