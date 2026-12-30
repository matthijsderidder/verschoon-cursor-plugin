---
name: Verschoon API - Berichtsjablonen
description: "Werk met Verschoon Berichtsjablonen (MessageTemplatesController, 7 endpoints) via de Verschoon MCP-server: Sjablonen die voor berichten worden gebruikt."
---

# Verschoon API - Berichtsjablonen

Sjablonen die voor berichten worden gebruikt.

- **Controller:** `MessageTemplatesController`
- **Basisroute:** `/MessageTemplates`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/MessageTemplates` | `message_templates_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle berichtsjablonen op die je mag zien met `GET /MessageTemplates`. |
| `POST` | `/MessageTemplates` | `message_templates_create` | - | `MessageTemplate` (verplicht: `name`) | Aanmaken voeg een nieuw berichtsjabloon toe met `POST /MessageTemplates`. |
| `PUT` | `/MessageTemplates` | `message_templates_update` | - | `MessageTemplate` (verplicht: `name`) | Wijzigen sla wijzigingen aan een bestaand berichtsjabloon op met `PUT /MessageTemplates`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/MessageTemplates/{id}` | `message_templates_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één berichtsjabloon op aan de hand van het id met `GET /MessageTemplates/{id}`. Bestaat het berichtsjabloon niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/MessageTemplates/{id}` | `message_templates_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een berichtsjabloon met `DELETE /MessageTemplates/{id}`. Hiervoor heb je verwijderrechten nodig. Als berichtsjablonen dat ondersteunen, wordt het berichtsjabloon alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/MessageTemplates/Search/{query}` | `message_templates_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek berichtsjablonen op naam met `GET /MessageTemplates/Search/{query}`. |
| `POST` | `/MessageTemplates/{id}/restore` | `message_templates_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd berichtsjabloon terug met `POST /MessageTemplates/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-notifications`
- `api-announcements`
