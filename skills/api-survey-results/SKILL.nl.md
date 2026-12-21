---
name: Verschoon API - Enquêteresultaten
description: "Werk met Verschoon Enquêteresultaten (SurveyResultsController, 6 endpoints) via de Verschoon MCP-server: Resultaten van enquêtes."
---

# Verschoon API - Enquêteresultaten

Resultaten van enquêtes.

- **Controller:** `SurveyResultsController`
- **Basisroute:** `/SurveyResults`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/SurveyResults/{id}` | `get_survey_results_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één enquêteresultaat op aan de hand van het id met `GET /SurveyResults/{id}`. Bestaat het enquêteresultaat niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/SurveyResults/{id}` | `delete_survey_results_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een enquêteresultaat met `DELETE /SurveyResults/{id}`. Hiervoor heb je verwijderrechten nodig. Als enquêteresultaten dat ondersteunen, wordt het enquêteresultaat alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `POST` | `/SurveyResults` | `post_survey_results` | - | `SurveyResult` (verplicht: `name`, `zipCode`, `addressNumber`, `weeklyDiaperAmount`) | Aanmaken voeg een nieuw enquêteresultaat toe met `POST /SurveyResults`. |
| `PUT` | `/SurveyResults` | `put_survey_results` | - | `SurveyResult` (verplicht: `name`, `zipCode`, `addressNumber`, `weeklyDiaperAmount`) | Wijzigen sla wijzigingen aan een bestaand enquêteresultaat op met `PUT /SurveyResults`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/SurveyResults` | `get_survey_results` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle enquêteresultaten op die je mag zien met `GET /SurveyResults`. |
| `POST` | `/SurveyResults/{id}/restore` | `post_survey_results_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd enquêteresultaat terug met `POST /SurveyResults/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-survey-details`
