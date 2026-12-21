---
name: Verschoon API - Zakwisselingen
description: "Werk met Verschoon Zakwisselingen (BagChangesController, 7 endpoints) via de Verschoon MCP-server: Registraties van zakken die in een emmer zijn vervangen."
---

# Verschoon API - Zakwisselingen

Registraties van zakken die in een emmer zijn vervangen.

- **Controller:** `BagChangesController`
- **Basisroute:** `/BagChanges`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/BagChanges` | `get_bag_changes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle zakwisselingen op die je mag zien met `GET /BagChanges`. |
| `POST` | `/BagChanges` | `post_bag_changes` | - | `BagChange` (verplicht: `diaperCount`, `pailId`) | Aanmaken voeg een nieuwe zakwisseling toe met `POST /BagChanges`. |
| `PUT` | `/BagChanges` | `put_bag_changes` | - | `BagChange` (verplicht: `diaperCount`, `pailId`) | Wijzigen sla wijzigingen aan een bestaande zakwisseling op met `PUT /BagChanges`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/BagChanges/ByPail/{pailId}` | `get_bag_changes_by_pail_by_pail_id` | `pailId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de zakwisselingen van een emmer (`GET /BagChanges/ByPail/{pailId}`). |
| `GET` | `/BagChanges/{id}` | `get_bag_changes_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één zakwisseling op aan de hand van het id met `GET /BagChanges/{id}`. Bestaat de zakwisseling niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/BagChanges/{id}` | `delete_bag_changes_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een zakwisseling met `DELETE /BagChanges/{id}`. Hiervoor heb je verwijderrechten nodig. Als zakwisselingen dat ondersteunen, wordt de zakwisseling alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `POST` | `/BagChanges/{id}/restore` | `post_bag_changes_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde zakwisseling terug met `POST /BagChanges/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-bag-requests`
- `api-pails`
- `api-pail-events`
