---
name: Verschoon API - Meldingsvoorkeuren per emmer
description: "Werk met Verschoon Meldingsvoorkeuren per emmer (PailNotificationPreferencesController, 3 endpoints) via de Verschoon MCP-server: Welke meldingen de ingelogde gebruiker voor een bepaalde emmer wil ontvangen, en wat er moet gebeuren als het deksel verandert."
---

# Verschoon API - Meldingsvoorkeuren per emmer

Welke meldingen de ingelogde gebruiker voor een bepaalde emmer wil ontvangen, en wat er moet gebeuren als het deksel verandert.

- **Controller:** `PailNotificationPreferencesController`
- **Basisroute:** `/Pails/{pailId}/notification-preferences`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Pails/{pailId}/notification-preferences` | `pail_notification_preferences_get` | `pailId` (path, verplicht) | - | Bekijken `GET /Pails/{pailId}/notification-preferences` geeft je voorkeuren voor een emmer terug. |
| `PUT` | `/Pails/{pailId}/notification-preferences` | `pail_notification_preferences_put` | `pailId` (path, verplicht) | `NotificationPreferenceUpdate[]` | Wijzigen met `PUT /Pails/{pailId}/notification-preferences` stel je in welke soorten meldingen je wilt ontvangen. Meldingen over features kun je alleen inschakelen als er een actieve licentie voor die feature is; anders wordt er niets opgeslagen en geeft de API 403 terug. |
| `PUT` | `/Pails/{pailId}/notification-preferences/lid-change-action` | `pail_notification_preferences_put_lid_change_action` | `pailId` (path, verplicht) | `LidChangeActionUpdate` (verplicht: `lidChangeAction`) | Dekselwijziging met `PUT /Pails/{pailId}/notification-preferences/lid-change-action` stel je in wat er moet gebeuren als het deksel verandert. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-notifications`
