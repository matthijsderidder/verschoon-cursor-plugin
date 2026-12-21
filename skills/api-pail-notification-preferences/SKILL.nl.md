---
name: Verschoon API - Meldingsvoorkeuren per emmer
description: "Werk met Verschoon Meldingsvoorkeuren per emmer (PailNotificationPreferencesController, 3 endpoints) via de Verschoon MCP-server: Welke meldingen de ingelogde gebruiker voor een bepaalde emmer wil ontvangen, en wat er moet gebeuren als het deksel verandert."
---

# Verschoon API - Meldingsvoorkeuren per emmer

Welke meldingen de ingelogde gebruiker voor een bepaalde emmer wil ontvangen, en wat er moet gebeuren als het deksel verandert.

- **Controller:** `PailNotificationPreferencesController`
- **Basisroute:** `/Pails/{pailId}/notification-preferences`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Pails/{pailId}/notification-preferences` | `get_pails_by_pail_id_notification_preferences` | `pailId` (path, verplicht) | - | Bekijken `GET /Pails/{pailId}/notification-preferences` geeft je voorkeuren voor een emmer terug. |
| `PUT` | `/Pails/{pailId}/notification-preferences` | `put_pails_by_pail_id_notification_preferences` | `pailId` (path, verplicht) | `NotificationPreferenceUpdate[]` | Wijzigen met `PUT /Pails/{pailId}/notification-preferences` stel je in welke soorten meldingen je wilt ontvangen. Meldingen over features kun je alleen inschakelen als er een actieve licentie voor die feature is; anders wordt er niets opgeslagen en geeft de API 403 terug. |
| `PUT` | `/Pails/{pailId}/notification-preferences/lid-change-action` | `put_pails_by_pail_id_notification_preferences_lid_change_action` | `pailId` (path, verplicht) | `LidChangeActionUpdate` (verplicht: `lidChangeAction`) | Dekselwijziging met `PUT /Pails/{pailId}/notification-preferences/lid-change-action` stel je in wat er moet gebeuren als het deksel verandert. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-notifications`
