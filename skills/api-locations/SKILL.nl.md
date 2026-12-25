---
name: Verschoon API - Locaties
description: "Werk met Verschoon Locaties (LocationsController, 15 endpoints) via de Verschoon MCP-server: Locaties, bijvoorbeeld van een kinderdagverblijf of een gezin, en de gebruikers die er toegang toe hebben."
---

# Verschoon API - Locaties

Locaties, bijvoorbeeld van een kinderdagverblijf of een gezin, en de gebruikers die er toegang toe hebben.

- **Controller:** `LocationsController`
- **Basisroute:** `/Locations`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **Handige MCP-tool:** `list_locations` (handig read-only overzicht van toegankelijke, niet-verwijderde locaties).

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Locations/{id}/users` | `get_locations_by_id_users` | `id` (path, verplicht) | - | Leden `GET /Locations/{id}/users` toont de gebruikers van een locatie en hun toegangsrechten. Met `PUT /Locations/{id}/users/{userId}` wijzig je de toegang van een gebruiker, en met `DELETE /Locations/{id}/users/{userId}` verwijder je een gebruiker. De laatste eigenaar kan niet worden gedegradeerd of verwijderd. |
| `PUT` | `/Locations/{id}/users/{userId}` | `put_locations_by_id_users_by_user_id` | `id` (path, verplicht), `userId` (path, verplicht) | `RelationAccess` | Wijzig de toegang van een gebruiker op deze locatie (vereist ManageMembers; Owner toekennen of intrekken vereist Owner). |
| `DELETE` | `/Locations/{id}/users/{userId}` | `delete_locations_by_id_users_by_user_id` | `id` (path, verplicht), `userId` (path, verplicht) | - | Verwijder een gebruiker van deze locatie (vereist ManageMembers, of de gebruiker zelf; een Owner verwijderen vereist Owner). |
| `GET` | `/Locations/ByGroup/{groupId}` | `get_locations_by_group_by_group_id` | `groupId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de locaties van een groep (`GET /Locations/ByGroup/{groupId}`) of van een project (`GET /Locations/ByProject/{projectId}`) of waartoe een gebruiker toegang heeft (`GET /Locations/ByUser/{userId}`). |
| `GET` | `/Locations/ByProject/{projectId}` | `get_locations_by_project_by_project_id` | `projectId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter locaties van een project die je mag zien. |
| `GET` | `/Locations/ByUser/{userId}` | `get_locations_by_user_by_user_id` | `userId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter locaties waar een gebruiker toegang toe heeft en die je mag zien. |
| `GET` | `/Locations/{id}` | `get_locations_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één locatie op aan de hand van het id met `GET /Locations/{id}`. Bestaat de locatie niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Locations/{id}` | `delete_locations_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een locatie met `DELETE /Locations/{id}`. Hiervoor heb je verwijderrechten nodig. Als locaties dat ondersteunen, wordt de locatie alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Locations/ByGeo` | `get_locations_by_geo` | `latitude` (query), `longitude` (query) | - | Zoek adressen in de buurt van een GPS-coördinaat (Verschoon-locaties binnen 50 m, anders PDOK). |
| `GET` | `/Locations/ByZipCode` | `get_locations_by_zip_code` | `zipCode` (query), `number` (query), `addition` (query) | - | Zoek een adres op postcode en huisnummer (Locations, LocationCache, PDOK, Postcode.nl). |
| `GET` | `/Locations/Search/{query}` | `get_locations_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek locaties op naam met `GET /Locations/Search/{query}`. |
| `POST` | `/Locations` | `post_locations` | - | `Location` (verplicht: `name`, `addressStreet`, `addressNumber`, `zipCode`, `city`) | Aanmaken voeg een nieuwe locatie toe met `POST /Locations`. Je wordt zelf eigenaar van de nieuwe locatie. |
| `PUT` | `/Locations` | `put_locations` | - | `Location` (verplicht: `name`, `addressStreet`, `addressNumber`, `zipCode`, `city`) | Wijzigen sla wijzigingen aan een bestaande locatie op met `PUT /Locations`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Locations` | `get_locations` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle locaties op die je mag zien met `GET /Locations`. |
| `POST` | `/Locations/{id}/restore` | `post_locations_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde locatie terug met `POST /Locations/{id}/restore`. |

## Velden

- **`overridePickupDay`** en **`overridePickupState`**: of de locatie de ophaaldag en de ophaalstatus van haar ophaalgebied overschrijft.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `account-link-and-migrate`
- `api-groups`
- `api-pails`
- `api-location-cache`
- `api-projects`
- `api-routes`
- `api-move-requests`
- `api-pail-requests`
- `api-pickup-overrides`
- `api-calendar`
