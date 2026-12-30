---
name: Verschoon API - Enquêtedetails
description: "Werk met Verschoon Enquêtedetails (SurveyDetailsController, 6 endpoints) via de Verschoon MCP-server: De afzonderlijke antwoorden die bij een enquêteresultaat horen."
---

# Verschoon API - Enquêtedetails

De afzonderlijke antwoorden die bij een enquêteresultaat horen.

- **Controller:** `SurveyDetailsController`
- **Basisroute:** `/SurveyDetails`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/SurveyDetails/{id}` | `survey_details_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één enquêtedetail op aan de hand van het id met `GET /SurveyDetails/{id}`. Bestaat het enquêtedetail niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/SurveyDetails/{id}` | `survey_details_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een enquêtedetail met `DELETE /SurveyDetails/{id}`. Hiervoor heb je verwijderrechten nodig. Als enquêtedetails dat ondersteunen, wordt het enquêtedetail alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `POST` | `/SurveyDetails` | `survey_details_create` | - | `SurveyDetail` (verplicht: `childBirthDay`, `childGender`, `dailyDiaperAmount`, `dailyDiaperType`, `dailyDiaperBrand`, `dailyDiaperSize`...) | Aanmaken voeg een nieuw enquêtedetail toe met `POST /SurveyDetails`. |
| `PUT` | `/SurveyDetails` | `survey_details_update` | - | `SurveyDetail` (verplicht: `childBirthDay`, `childGender`, `dailyDiaperAmount`, `dailyDiaperType`, `dailyDiaperBrand`, `dailyDiaperSize`...) | Wijzigen sla wijzigingen aan een bestaand enquêtedetail op met `PUT /SurveyDetails`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/SurveyDetails` | `survey_details_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle enquêtedetails op die je mag zien met `GET /SurveyDetails`. |
| `POST` | `/SurveyDetails/{id}/restore` | `survey_details_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd enquêtedetail terug met `POST /SurveyDetails/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-survey-results`
