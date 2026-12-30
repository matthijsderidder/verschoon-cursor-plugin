---
name: Verschoon API - Deeluitnodigingen
description: "Werk met Verschoon Deeluitnodigingen (ShareInvitationsController, 6 endpoints) via de Verschoon MCP-server: Delen met wederzijdse toestemming. In plaats van iemand direct toe te voegen, stuurt de eigenaar een uitnodiging om een groep, locatie, emmer, persoon of chatgesprek te delen, en de uitgenodigde gebruiker accepteert of weigert die."
---

# Verschoon API - Deeluitnodigingen

Delen met wederzijdse toestemming. In plaats van iemand direct toe te voegen, stuurt de eigenaar een uitnodiging om een groep, locatie, emmer, persoon of chatgesprek te delen, en de uitgenodigde gebruiker accepteert of weigert die.

- **Controller:** `ShareInvitationsController`
- **Basisroute:** `/ShareInvitations`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ShareInvitations` | `share_invitations_list` | `status` (query), `skip` (query), `take` (query) | - | Lijst en details `GET /ShareInvitations` toont de uitnodigingen die je hebt verstuurd en ontvangen (administrators zien alle uitnodigingen), en `GET /ShareInvitations/{id}` geeft één uitnodiging terug. |
| `POST` | `/ShareInvitations` | `share_invitations_create` | - | `CreateShareInvitation` (verplicht: `targetType`, `targetId`, `secondaryTargetId`, `invitedUserId`, `invitedEmail`, `requestedAccess`...) | Uitnodigen `POST /ShareInvitations` maakt een uitnodiging aan. Afhankelijk van wat er wordt gedeeld, heb je rechten nodig om leden of het delen te beheren. |
| `GET` | `/ShareInvitations/{id}` | `share_invitations_get` | `id` (path, verplicht) | - | Haal één uitnodiging (ShareInvitation) van de ingelogde gebruiker op (inkomend of uitgaand). |
| `POST` | `/ShareInvitations/{id}/accept` | `share_invitations_accept` | `id` (path, verplicht) | - | Reageren de uitgenodigde gebruiker accepteert met `POST /ShareInvitations/{id}/accept`, waardoor de aangeboden toegang wordt ingesteld, of weigert met `POST /ShareInvitations/{id}/decline`. |
| `POST` | `/ShareInvitations/{id}/decline` | `share_invitations_decline` | `id` (path, verplicht) | - | Wijs een ontvangen uitnodiging af als uitgenodigde gebruiker. |
| `POST` | `/ShareInvitations/{id}/revoke` | `share_invitations_revoke` | `id` (path, verplicht) | - | Intrekken met `POST /ShareInvitations/{id}/revoke` kan de afzender (of een administrator) een uitnodiging intrekken waarop nog niet is gereageerd. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-groups`
- `api-locations`
- `api-pails`
- `api-join-requests`
- `api-pairing-requests`
