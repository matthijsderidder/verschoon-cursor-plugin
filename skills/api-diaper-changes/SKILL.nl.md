---
name: Verschoon API - Verschoningen
description: "Werk met Verschoon Verschoningen (DiaperChangesController, 10 endpoints) via de Verschoon MCP-server: Geregistreerde verschoningen, inclusief hun details."
---

# Verschoon API - Verschoningen

Geregistreerde verschoningen, inclusief hun details.

- **Controller:** `DiaperChangesController`
- **Basisroute:** `/DiaperChanges`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperChanges` | `diaper_changes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle verschoningen op die je mag zien met `GET /DiaperChanges`. |
| `POST` | `/DiaperChanges` | `diaper_changes_create` | - | `DiaperChange` (`pailId` optioneel: alleen verplicht als `disposal` `InPail` is) | Aanmaken voeg een nieuwe verschoning toe met `POST /DiaperChanges`. |
| `PUT` | `/DiaperChanges` | `diaper_changes_update` | - | `DiaperChange` (`pailId` optioneel: alleen verplicht als `disposal` `InPail` is) | Wijzigen sla wijzigingen aan een bestaande verschoning op met `PUT /DiaperChanges`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/DiaperChanges/ByPail/{pailId}` | `diaper_changes_get_by_pail` | `pailId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de verschoningen van een emmer (`GET /DiaperChanges/ByPail/{pailId}`). |
| `GET` | `/DiaperChanges/{id}` | `diaper_changes_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één verschoning op aan de hand van het id met `GET /DiaperChanges/{id}`. Bestaat de verschoning niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/DiaperChanges/{id}` | `diaper_changes_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een verschoning met `DELETE /DiaperChanges/{id}`. Hiervoor heb je verwijderrechten nodig. Als verschoningen dat ondersteunen, wordt de verschoning alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `POST` | `/DiaperChanges/dispose` | `diaper_changes_dispose` | - | `DisposeDiaperChangesRequest` (verplicht: `pailId`, `diaperChangeIds`; optioneel: `disposedAt`) | Weggooien koppel één of meer openstaande verschoningen van onderweg aan een emmer (`POST /DiaperChanges/dispose`, batchgewijs weggooien). Hiervoor heb je schrijfrechten op de emmer en op elke verschoning nodig. |
| `POST` | `/DiaperChanges/{id}/restore` | `diaper_changes_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde verschoning terug met `POST /DiaperChanges/{id}/restore`. |
| `GET` | `/DiaperChanges/{id}/features` | `diaper_changes_get_features` | `id` (path, verplicht), `change` (query), `changedPersonId` (query) | - | Geeft de ingeschakelde features, ontdubbelde velden en opgeslagen detailwaarden die van toepassing zijn op een verschoning. Houdt rekening met actieve licenties, FeatureMode `GroupFeature.Mode` (Ask, Optional, Skip) en FeatureTrigger `Feature.TriggerOn` (inclusief Dry). Met `change` en `changedPersonId` kun je het verschoontype en de verschonene persoon optioneel overschrijven tijdens het bewerken vóór het opslaan. |
| `PUT` | `/DiaperChanges/{id}/details` | `diaper_changes_put_details` | `id` (path, verplicht) | `DiaperChangeDetailUpdate[]` | Slaat extra antwoorden op featurevelden (`DiaperChangeDetail`) op voor een verschoning. Hiervoor heb je schrijfrechten nodig. Basisvelden (velden met een `FeatureField.ColumnName`) worden hier genegeerd, omdat ze op `DiaperChange` worden opgeslagen. Lege waarden verwijderen de opgeslagen detailrij. |

## Emmer en weggooien (onderweg)

- **`pailId`** is optioneel. Het is alleen verplicht als `disposal` `InPail` is (de standaard). Laat `pailId` leeg (`null`) bij een verschoning onderweg.
- **`disposal`** (`DisposalStatus`): `InPail` (0, standaard; de luier ligt in de emmer), `DisposedElsewhere` (1, op locatie weggegooid, bijv. in een prullenbak onderweg) of `Pending` (2, later weggooien; de luier gaat mee naar huis en wordt later aan een emmer gekoppeld).
- **`disposedAt`**: wanneer de luier is weggegooid (UTC). Dit is `null` zolang `disposal` `Pending` is. `timestamp` blijft altijd het daadwerkelijke verschoonmoment.
- Met een `pailId` wordt `disposal` altijd `InPail`. Zonder `pailId` wordt `InPail` omgezet naar `DisposedElsewhere`, en een verschoning zonder emmer vereist `changedPersonId` of `changingPersonId`.
- **`POST /DiaperChanges/dispose`** koppelt openstaande verschoningen van onderweg aan een emmer: body `{ "pailId": "...", "diaperChangeIds": ["..."], "disposedAt": null }`. Elke nieuw gekoppelde verschoning krijgt de emmer, `InPail` en `disposedAt` (standaard UTC nu) en behoudt zijn oorspronkelijke `timestamp`; `diaperCount` van de emmer wordt verhoogd met het aantal nieuw gekoppelde verschoningen (+N), en een slimme emmer ontvangt de nieuwe teller (SETCURRCOUNT). Het antwoord bevat `linkedCount`, `diaperCount`, `linkedIds` en `skippedIds` (verschoningen die niet op weggooien wachtten of niet toegankelijk waren).
- Een emmer heeft `type` (`PailType`: `Disposable` = 0 of `Reusable` = 1 voor wasbare luiers) en `allowBatchDisposal` (of er meerdere luiers tegelijk in deze emmer mogen worden gegooid).

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diapers`
- `api-diaper-brands`
- `api-persons`
- `api-pails`
- `api-person-diapers`
