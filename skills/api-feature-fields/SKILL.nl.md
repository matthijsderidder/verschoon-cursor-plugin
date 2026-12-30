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
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/FeatureFields` | `feature_fields_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle featurevelden op die je mag zien met `GET /FeatureFields`. |
| `POST` | `/FeatureFields` | `feature_fields_create` | - | `FeatureField` (verplicht: `key`, `name`) | Aanmaken voeg een nieuw featureveld toe met `POST /FeatureFields`. |
| `PUT` | `/FeatureFields` | `feature_fields_update` | - | `FeatureField` (verplicht: `key`, `name`) | Wijzigen sla wijzigingen aan een bestaand featureveld op met `PUT /FeatureFields`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/FeatureFields/Search/{query}` | `feature_fields_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek featurevelden op naam of sleutel met `GET /FeatureFields/Search/{query}`. |
| `GET` | `/FeatureFields/{id}` | `feature_fields_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één featureveld op aan de hand van het id met `GET /FeatureFields/{id}`. Bestaat het featureveld niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/FeatureFields/{id}` | `feature_fields_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een featureveld met `DELETE /FeatureFields/{id}`. Hiervoor heb je verwijderrechten nodig. Als featurevelden dat ondersteunen, wordt het featureveld alleen als verwijderd gemarkeerd en kun je deze later herstellen. |
| `POST` | `/FeatureFields/{id}/restore` | `feature_fields_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde featureveld terug met `POST /FeatureFields/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-features`
- `api-diaper-changes`
