---
name: Verschoon API - Emmeraanvragen
description: "Werk met Verschoon Emmeraanvragen (PailRequestsController, 6 endpoints) via de Verschoon MCP-server: Aanvragen voor een nieuwe emmer of om een bestaande emmer op een locatie te wisselen."
---

# Verschoon API - Emmeraanvragen

Aanvragen voor een nieuwe emmer of om een bestaande emmer op een locatie te wisselen.

- **Controller:** `PailRequestsController`
- **Basisroute:** `/PailRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PailRequests` | `pail_requests_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Emmeraanvragen die je mag zien. |
| `POST` | `/PailRequests` | `pail_requests_create` | - | `PailRequest` (verplicht: `locationId`) | Vraagt een nieuwe emmer aan voor een locatie, of wisselt een bestaande emmer als `existingPailId` is opgegeven (hiervoor heb je schrijfrechten op de locatie nodig). Beheerders krijgen een melding. |
| `PUT` | `/PailRequests` | `pail_requests_update` | - | `PailRequest` (verplicht: `locationId`) | Wijzigt een emmeraanvraag (hiervoor heb je schrijfrechten op de locatie nodig). Alleen beheerders kunnen de status wijzigen. |
| `GET` | `/PailRequests/{id}` | `pail_requests_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één emmeraanvraag op aan de hand van het id met `GET /PailRequests/{id}`. Bestaat de emmeraanvraag niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PailRequests/{id}` | `pail_requests_delete` | `id` (path, verplicht) | - | Verwijdert een emmeraanvraag (soft delete; hiervoor heb je verwijderrechten op de locatie nodig). |
| `POST` | `/PailRequests/{id}/restore` | `pail_requests_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde emmeraanvraag terug met `POST /PailRequests/{id}/restore`. |

## Velden (`PailRequest`)

- `locationId`: de locatie van de aanvraag.
- `existingPailId`: de emmer die wordt gewisseld; leeg voor een nieuwe emmer.
- `desiredCapacity`: de gewenste luiercapaciteit.
- `placement` (`PailPlacement`): `Indoor`, `Damp` of `Outdoor`.
- `notes`; `state` (`RequestState`): `NotSet`, `New`, `Paused`, `Accepted`, `Rejected`, `InProgress`, `Completed`; alleen beheerders kunnen de status wijzigen.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-locations`
- `api-move-requests`
- `api-bag-requests`
