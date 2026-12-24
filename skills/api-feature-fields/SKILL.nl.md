---
name: Verschoon API - Featurevelden
description: "Werk met Verschoon Featurevelden (FeatureFieldsController, 7 endpoints) via de Verschoon MCP-server: Featurevelden: de gedeelde vragen (velden) die in featureformulieren worden gebruikt."
---

# Verschoon API - Featurevelden

Featurevelden: de gedeelde vragen (velden) die in featureformulieren worden gebruikt.

- **Controller:** `FeatureFieldsController`
- **Basisroute:** `/FeatureFields`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Backofficegegevens: alleen beheerders (Administrators) kunnen deze records zien of wijzigen; andere gebruikers krijgen een lege lijst of 403/404. Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/FeatureFields` | `get_feature_fields` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle featurevelden op die je mag zien met `GET /FeatureFields`. |
| `POST` | `/FeatureFields` | `post_feature_fields` | - | `FeatureField` (verplicht: `key`, `name`) | Aanmaken voeg een nieuw featureveld toe met `POST /FeatureFields`. |
| `PUT` | `/FeatureFields` | `put_feature_fields` | - | `FeatureField` (verplicht: `key`, `name`) | Wijzigen sla wijzigingen aan een bestaand featureveld op met `PUT /FeatureFields`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/FeatureFields/Search/{query}` | `get_feature_fields_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek featurevelden op naam of sleutel met `GET /FeatureFields/Search/{query}`. |
| `GET` | `/FeatureFields/{id}` | `get_feature_fields_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één featureveld op aan de hand van het id met `GET /FeatureFields/{id}`. Bestaat het featureveld niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/FeatureFields/{id}` | `delete_feature_fields_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een featureveld met `DELETE /FeatureFields/{id}`. Hiervoor heb je verwijderrechten nodig. Als featurevelden dat ondersteunen, wordt het featureveld alleen als verwijderd gemarkeerd en kun je deze later herstellen. |
| `POST` | `/FeatureFields/{id}/restore` | `post_feature_fields_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde featureveld terug met `POST /FeatureFields/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-features`
- `api-diaper-changes`
