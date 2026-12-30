---
name: Verschoon API - Meldingen
description: "Werk met Verschoon Meldingen (NotificationsController, 4 endpoints) via de Verschoon MCP-server: De meldingen van de ingelogde gebruiker."
---

# Verschoon API - Meldingen

De meldingen van de ingelogde gebruiker.

- **Controller:** `NotificationsController`
- **Basisroute:** `/Notifications`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Notifications` | `notifications_list` | `unreadOnly` (query), `take` (query), `skip` (query), `path` (query) | - | Lijst `GET /Notifications` geeft je meldingen terug, de nieuwste eerst. Met `unreadOnly=true` zie je alleen ongelezen meldingen, en met `path` beperk je de lijst tot één pad, bijvoorbeeld de meldingen van één emmer. |
| `POST` | `/Notifications/{notificationId}/read` | `notifications_mark_read` | `notificationId` (path, verplicht) | - | Als gelezen markeren `POST /Notifications/{notificationId}/read` markeert één melding als gelezen, en `POST /Notifications/read-all` markeert alle meldingen als gelezen. |
| `DELETE` | `/Notifications/{notificationId}` | `notifications_delete` | `notificationId` (path, verplicht) | - | Verwijderen `DELETE /Notifications/{notificationId}` verwijdert een melding uit je eigen lijst; andere gebruikers houden hun melding. |
| `POST` | `/Notifications/read-all` | `notifications_mark_all_read` | - | - | Markeer alle meldingen (UserNotification) van de ingelogde gebruiker als gelezen. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pail-notification-preferences`
- `api-message-templates`
