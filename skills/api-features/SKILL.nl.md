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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Features` | `get_features` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle features op die je mag zien met `GET /Features`. |
| `POST` | `/Features` | `post_features` | - | `Feature` (verplicht: `name`) | Aanmaken voeg een nieuwe feature toe met `POST /Features`. |
| `PUT` | `/Features` | `put_features` | - | `Feature` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaande feature op met `PUT /Features`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Features/{id}` | `get_features_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één feature op aan de hand van het id met `GET /Features/{id}`. Bestaat de feature niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Features/{id}` | `delete_features_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een feature met `DELETE /Features/{id}`. Hiervoor heb je verwijderrechten nodig. Als features dat ondersteunen, wordt de feature alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Features/ByLicense/{licenseId}` | `get_features_by_license_by_license_id` | `licenseId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de features die bij een licentie horen (`GET /Features/ByLicense/{licenseId}`). |
| `GET` | `/Features/Search/{query}` | `get_features_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek features op naam met `GET /Features/Search/{query}`. |
| `POST` | `/Features/{id}/restore` | `post_features_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde feature terug met `POST /Features/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-licenses`
- `api-feature-fields`
