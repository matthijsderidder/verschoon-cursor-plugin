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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PersonGoals` | `get_person_goals` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Doelen die je mag zien. |
| `POST` | `/PersonGoals` | `post_person_goals` | - | `PersonGoal` (verplicht: `personId`, `title`) | Maakt een doel aan voor een persoon (hiervoor heb je schrijfrechten op de persoon nodig). `startedAt` is standaard nu. |
| `PUT` | `/PersonGoals` | `put_person_goals` | - | `PersonGoal` (verplicht: `personId`, `title`) | Wijzigt een doel (hiervoor heb je schrijfrechten op de persoon nodig). |
| `GET` | `/PersonGoals/ByPerson/{personId}` | `get_person_goals_by_person_by_person_id` | `personId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Doelen van een persoon die je mag zien. |
| `GET` | `/PersonGoals/{id}` | `get_person_goals_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één doel op aan de hand van het id met `GET /PersonGoals/{id}`. Bestaat het doel niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PersonGoals/{id}` | `delete_person_goals_by_id` | `id` (path, verplicht) | - | Verwijdert een doel (soft delete; hiervoor heb je schrijfrechten op de persoon nodig). |
| `POST` | `/PersonGoals/{id}/complete` | `post_person_goals_by_id_complete` | `id` (path, verplicht), `completed` (query) | - | Markeert een doel als voltooid (nu), of als niet voltooid; in dat laatste geval wordt ook de geclaimde beloning gewist. Hiervoor heb je schrijfrechten op de persoon nodig. |
| `POST` | `/PersonGoals/{id}/claim-reward` | `post_person_goals_by_id_claim_reward` | `id` (path, verplicht), `claimed` (query) | - | Markeert de beloning van een voltooid doel als gegeven (nu), of als niet gegeven. Hiervoor heb je schrijfrechten op de persoon nodig. |
| `POST` | `/PersonGoals/{id}/restore` | `post_person_goals_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd doel terug met `POST /PersonGoals/{id}/restore`. |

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
