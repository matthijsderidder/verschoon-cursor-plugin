---
name: Verschoon API - Synchronisatie
description: "Werk met Verschoon Synchronisatie (SyncController, 1 endpoints) via de Verschoon MCP-server: Haal nog niet verlopen synchronisatiegebeurtenissen op voor de ingelogde gebruiker na een opgegeven volgnummer."
---

# Verschoon API - Synchronisatie

Haal nog niet verlopen synchronisatiegebeurtenissen op voor de ingelogde gebruiker na een opgegeven volgnummer.

- **Controller:** `SyncController`
- **Basisroute:** `/Sync`
- **Scopes & autorisatie:** `api.read` (`GET`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Sync` | `sync_get_events` | `after` (query), `take` (query) | - | Haal nog niet verlopen synchronisatiegebeurtenissen op voor de ingelogde gebruiker na het opgegeven volgnummer (`after`). |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-users`
- `api-notifications`
