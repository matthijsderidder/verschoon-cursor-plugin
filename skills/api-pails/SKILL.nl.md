---
name: Verschoon API - Emmers
description: "Werk met Verschoon Emmers (PailsController, 15 endpoints) via de Verschoon MCP-server: Luieremmers, waaronder slimme emmers, en de gebruikers die er toegang toe hebben."
---

# Verschoon API - Emmers

Luieremmers, waaronder slimme emmers, en de gebruikers die er toegang toe hebben.

- **Controller:** `PailsController`
- **Basisroute:** `/Pails`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **Handige MCP-tool:** `list_pails` (handig read-only overzicht van toegankelijke, niet-verwijderde emmers, optioneel gefilterd op `locationId`).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Pails/{id}/users` | `pails_get_users` | `id` (path, verplicht) | - | Leden `GET /Pails/{id}/users` toont de gebruikers van een emmer en hun toegangsrechten. Met `PUT /Pails/{id}/users/{userId}` wijzig je de toegang van een gebruiker, en met `DELETE /Pails/{id}/users/{userId}` verwijder je een gebruiker. De laatste eigenaar kan niet worden gedegradeerd of verwijderd. |
| `PUT` | `/Pails/{id}/users/{userId}` | `pails_put_user` | `id` (path, verplicht), `userId` (path, verplicht) | `RelationAccess` | Wijzig de toegang van een gebruiker op deze emmer (vereist ManageMembers; Owner toekennen of intrekken vereist Owner). |
| `DELETE` | `/Pails/{id}/users/{userId}` | `pails_delete_user` | `id` (path, verplicht), `userId` (path, verplicht) | - | Verwijder een gebruiker van deze emmer (vereist ManageMembers, of de gebruiker zelf; een Owner verwijderen vereist Owner). |
| `GET` | `/Pails` | `pails_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle emmers op die je mag zien met `GET /Pails`. |
| `POST` | `/Pails` | `pails_create` | - | `Pail` (verplicht: `name`, `diaperCapacity`, `diaperCount`, `size`, `baseColor`, `accentColor`...) | Aanmaken voeg een nieuwe emmer toe met `POST /Pails`. Je wordt zelf eigenaar van de nieuwe emmer. |
| `PUT` | `/Pails` | `pails_update` | - | `Pail` (verplicht: `name`, `diaperCapacity`, `diaperCount`, `size`, `baseColor`, `accentColor`...) | Wijzigen sla wijzigingen aan een bestaande emmer op met `PUT /Pails`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Pails/ByLocation/{locationId}` | `pails_get_by_location` | `locationId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de emmers van een locatie (`GET /Pails/ByLocation/{locationId}`) of die aan een gebruiker zijn gekoppeld, direct of via een locatie of groep (`GET /Pails/ByUser/{userId}`). |
| `GET` | `/Pails/ByUser/{userId}` | `pails_get_by_user` | `userId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter emmers gekoppeld aan een gebruiker (rechtstreeks, via locatie of via groep). |
| `GET` | `/Pails/{id}` | `pails_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één emmer op aan de hand van het id met `GET /Pails/{id}`. Bestaat de emmer niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Pails/{id}` | `pails_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een emmer met `DELETE /Pails/{id}`. Hiervoor heb je verwijderrechten nodig. Als emmers dat ondersteunen, wordt de emmer alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Pails/HardwareId/{thingId}` | `pails_get_get` | `thingId` (path, verplicht), `includeDeleted` (query) | - | Haal een emmer op aan de hand van het hardware-id (404 als niet gevonden of geen toegang). |
| `GET` | `/Pails/DeviceId/{thingId}` | `pails_get_get_2` | `thingId` (path, verplicht), `includeDeleted` (query) | - | Opzoeken op apparaat `GET /Pails/DeviceId/{thingId}` en `GET /Pails/ThingId/{thingId}` geven de emmer met een bepaald apparaat-id (chip-id) terug. |
| `GET` | `/Pails/ThingId/{thingId}` | `pails_get_get_3` | `thingId` (path, verplicht), `includeDeleted` (query) | - | Haal een emmer op aan de hand van het thing-/hardware-id (404 als niet gevonden of geen toegang). |
| `GET` | `/Pails/Search/{query}` | `pails_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek emmers op naam met `GET /Pails/Search/{query}`. |
| `POST` | `/Pails/{id}/restore` | `pails_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde emmer terug met `POST /Pails/{id}/restore`. |

## Velden

- **`type`** (`PailType`): `Disposable` (0) of `Reusable` (1, voor wasbare luiers).
- **`allowBatchDisposal`**: of er meerdere luiers tegelijk in deze emmer mogen worden gegooid (zie `POST /DiaperChanges/dispose` in `api-diaper-changes`).

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pail-commands`
- `api-pail-events`
- `api-pail-broadcasts`
- `api-pail-notification-preferences`
- `api-locations`
- `api-pail-requests`
- `api-pairing-requests`
