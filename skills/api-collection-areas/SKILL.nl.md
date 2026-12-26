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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/CollectionAreas` | `get_collection_areas` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle ophaalgebieden op die je mag zien met `GET /CollectionAreas`. |
| `POST` | `/CollectionAreas` | `post_collection_areas` | - | `CollectionArea` (verplicht: `name`, `zipCodeNumbers`, `city`) | Aanmaken voeg een nieuw ophaalgebied toe met `POST /CollectionAreas`. |
| `PUT` | `/CollectionAreas` | `put_collection_areas` | - | `CollectionArea` (verplicht: `name`, `zipCodeNumbers`, `city`) | Wijzigen sla wijzigingen aan een bestaand ophaalgebied op met `PUT /CollectionAreas`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/CollectionAreas/{id}` | `get_collection_areas_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één ophaalgebied op aan de hand van het id met `GET /CollectionAreas/{id}`. Bestaat het ophaalgebied niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/CollectionAreas/{id}` | `delete_collection_areas_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een ophaalgebied met `DELETE /CollectionAreas/{id}`. Hiervoor heb je verwijderrechten nodig. Als ophaalgebieden dat ondersteunen, wordt het ophaalgebied alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/CollectionAreas/Search/{query}` | `get_collection_areas_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek ophaalgebieden op naam met `GET /CollectionAreas/Search/{query}`. |
| `POST` | `/CollectionAreas/{id}/restore` | `post_collection_areas_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd ophaalgebied terug met `POST /CollectionAreas/{id}/restore`. |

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
