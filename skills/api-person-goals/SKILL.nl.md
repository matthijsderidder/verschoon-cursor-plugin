---
name: Verschoon API - Doelen per persoon
description: "Werk met Verschoon Doelen per persoon (PersonGoalsController, 9 endpoints) via de Verschoon MCP-server: Doelen van een persoon, bijvoorbeeld voor zindelijkheid, met voltooiing en beloningen."
---

# Verschoon API - Doelen per persoon

Doelen van een persoon, bijvoorbeeld voor zindelijkheid, met voltooiing en beloningen.

- **Controller:** `PersonGoalsController`
- **Basisroute:** `/PersonGoals`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PersonGoals` | `person_goals_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Doelen die je mag zien. |
| `POST` | `/PersonGoals` | `person_goals_create` | - | `PersonGoal` (verplicht: `personId`, `title`) | Maakt een doel aan voor een persoon (hiervoor heb je schrijfrechten op de persoon nodig). `startedAt` is standaard nu. |
| `PUT` | `/PersonGoals` | `person_goals_update` | - | `PersonGoal` (verplicht: `personId`, `title`) | Wijzigt een doel (hiervoor heb je schrijfrechten op de persoon nodig). |
| `GET` | `/PersonGoals/ByPerson/{personId}` | `person_goals_get_by_person` | `personId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Doelen van een persoon die je mag zien. |
| `GET` | `/PersonGoals/{id}` | `person_goals_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één doel op aan de hand van het id met `GET /PersonGoals/{id}`. Bestaat het doel niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PersonGoals/{id}` | `person_goals_delete` | `id` (path, verplicht) | - | Verwijdert een doel (soft delete; hiervoor heb je schrijfrechten op de persoon nodig). |
| `POST` | `/PersonGoals/{id}/complete` | `person_goals_complete` | `id` (path, verplicht), `completed` (query) | - | Markeert een doel als voltooid (nu), of als niet voltooid; in dat laatste geval wordt ook de geclaimde beloning gewist. Hiervoor heb je schrijfrechten op de persoon nodig. |
| `POST` | `/PersonGoals/{id}/claim-reward` | `person_goals_claim_reward` | `id` (path, verplicht), `claimed` (query) | - | Markeert de beloning van een voltooid doel als gegeven (nu), of als niet gegeven. Hiervoor heb je schrijfrechten op de persoon nodig. |
| `POST` | `/PersonGoals/{id}/restore` | `person_goals_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd doel terug met `POST /PersonGoals/{id}/restore`. |

## Velden (`PersonGoal`)

- `personId`, `title`, `targetCount`, `startedAt`, `isActive`.
- `type` (`GoalType`): `DryStreak`, `DryTotal`, `PottySuccess` of `Custom`.
- `scope` (`PottyStatus`-vlaggen): `None`, `Pee`, `Poo`, `Daytime`, `Nap`, `OnTheGo`, `Night`, `Fully`.
- `rewardTitle`, `rewardIcon`; `completedAt` en `rewardClaimedAt` worden ingesteld door de endpoints voor voltooien en beloning claimen.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-persons`
- `api-diaper-changes`
