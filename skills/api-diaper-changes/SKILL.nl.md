---
name: Verschoon API - Verschoningen
description: "Werk met Verschoon Verschoningen (DiaperChangesController, 7 endpoints) via de Verschoon MCP-server: Geregistreerde verschoningen, inclusief hun details."
---

# Verschoon API - Verschoningen

Geregistreerde verschoningen, inclusief hun details.

- **Controller:** `DiaperChangesController`
- **Basisroute:** `/DiaperChanges`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperChanges` | `get_diaper_changes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle verschoningen op die je mag zien met `GET /DiaperChanges`. |
| `POST` | `/DiaperChanges` | `post_diaper_changes` | - | `DiaperChange` (verplicht: `pailId`) | Aanmaken voeg een nieuwe verschoning toe met `POST /DiaperChanges`. |
| `PUT` | `/DiaperChanges` | `put_diaper_changes` | - | `DiaperChange` (verplicht: `pailId`) | Wijzigen sla wijzigingen aan een bestaande verschoning op met `PUT /DiaperChanges`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/DiaperChanges/ByPail/{pailId}` | `get_diaper_changes_by_pail_by_pail_id` | `pailId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de verschoningen van een emmer (`GET /DiaperChanges/ByPail/{pailId}`). |
| `GET` | `/DiaperChanges/{id}` | `get_diaper_changes_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één verschoning op aan de hand van het id met `GET /DiaperChanges/{id}`. Bestaat de verschoning niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/DiaperChanges/{id}` | `delete_diaper_changes_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een verschoning met `DELETE /DiaperChanges/{id}`. Hiervoor heb je verwijderrechten nodig. Als verschoningen dat ondersteunen, wordt de verschoning alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `POST` | `/DiaperChanges/{id}/restore` | `post_diaper_changes_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde verschoning terug met `POST /DiaperChanges/{id}/restore`. |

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
