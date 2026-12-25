---
name: Verschoon API - Licenties
description: "Werk met Verschoon Licenties (LicensesController, 16 endpoints) via de Verschoon MCP-server: Licenties van groepen; een licentie bepaalt welke features beschikbaar zijn."
---

# Verschoon API - Licenties

Licenties van groepen; een licentie bepaalt welke features beschikbaar zijn.

- **Controller:** `LicensesController`
- **Basisroute:** `/Licenses`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Licenses` | `get_licenses` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle licenties op die je mag zien met `GET /Licenses`. |
| `POST` | `/Licenses` | `post_licenses` | - | `License` (verplicht: `name`, `groupId`) | Aanmaken voeg een nieuwe licentie toe met `POST /Licenses`. |
| `PUT` | `/Licenses` | `put_licenses` | - | `License` (verplicht: `name`, `groupId`) | Wijzigen sla wijzigingen aan een bestaande licentie op met `PUT /Licenses`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Licenses/ByFeature/{featureId}` | `get_licenses_by_feature_by_feature_id` | `featureId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de licenties die een bepaalde feature bevatten (`GET /Licenses/ByFeature/{featureId}`) of van een groep (`GET /Licenses/ByGroup/{groupId}`) of die voor een persoon gelden, via de groepen waar de persoon bij hoort (`GET /Licenses/ByPerson/{personId}`). |
| `GET` | `/Licenses/ByGroup/{groupId}` | `get_licenses_by_group_by_group_id` | `groupId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter licenties van een groep die je mag zien. |
| `GET` | `/Licenses/ByPerson/{personId}` | `get_licenses_by_person_by_person_id` | `personId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter licenties van een persoon (via de groepen waar de persoon lid van is). |
| `GET` | `/Licenses/{id}` | `get_licenses_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één licentie op aan de hand van het id met `GET /Licenses/{id}`. Bestaat de licentie niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Licenses/{id}` | `delete_licenses_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een licentie met `DELETE /Licenses/{id}`. Hiervoor heb je verwijderrechten nodig. Als licenties dat ondersteunen, wordt de licentie alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Licenses/Search/{query}` | `get_licenses_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek licenties op naam met `GET /Licenses/Search/{query}`. |
| `GET` | `/Licenses/{id}/features` | `get_licenses_by_id_features` | `id` (path, verplicht) | - | Lijst van features gekoppeld aan deze licentie (LicenseFeature), exclusief verwijderde features. |
| `PUT` | `/Licenses/{id}/features/{featureId}` | `put_licenses_by_id_features_by_feature_id` | `id` (path, verplicht), `featureId` (path, verplicht) | `OwnerRelationRequest` | Koppel een feature aan deze licentie of wijzig het eigendom (alleen beheerders). |
| `DELETE` | `/Licenses/{id}/features/{featureId}` | `delete_licenses_by_id_features_by_feature_id` | `id` (path, verplicht), `featureId` (path, verplicht) | - | Ontkoppel een feature van deze licentie (alleen beheerders). |
| `GET` | `/Licenses/my` | `get_licenses_my` | - | - | De licenties die van toepassing zijn op je eigen groepen, direct of geërfd van een bovenliggende groep, met hun features (`MyLicense`). Bevat ook licenties die (nog) niet actief zijn; `canManage` geeft aan of je ze mag activeren met `POST /Licenses/{id}/activate`. |
| `POST` | `/Licenses/{id}/activate` | `post_licenses_by_id_activate` | `id` (path, verplicht) | - | Activeert een selfservicelicentie van een groep waarvan je eigenaar bent; beheerders kunnen elke licentie activeren. Beheerders krijgen een melding, er wordt niets betaald. |
| `POST` | `/Licenses/{id}/deactivate` | `post_licenses_by_id_deactivate` | `id` (path, verplicht) | - | Deactiveert een selfservicelicentie van een groep waarvan je eigenaar bent; beheerders kunnen elke licentie deactiveren. Beheerders krijgen een melding. |
| `POST` | `/Licenses/{id}/restore` | `post_licenses_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde licentie terug met `POST /Licenses/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-features`
- `api-groups`
- `api-persons`
