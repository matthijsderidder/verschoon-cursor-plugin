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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ShareInvitations` | `get_share_invitations` | `status` (query), `skip` (query), `take` (query) | - | Lijst en details `GET /ShareInvitations` toont de uitnodigingen die je hebt verstuurd en ontvangen (administrators zien alle uitnodigingen), en `GET /ShareInvitations/{id}` geeft één uitnodiging terug. |
| `POST` | `/ShareInvitations` | `post_share_invitations` | - | `CreateShareInvitation` (verplicht: `targetType`, `targetId`, `secondaryTargetId`, `invitedUserId`, `invitedEmail`, `requestedAccess`...) | Uitnodigen `POST /ShareInvitations` maakt een uitnodiging aan. Afhankelijk van wat er wordt gedeeld, heb je rechten nodig om leden of het delen te beheren. |
| `GET` | `/ShareInvitations/{id}` | `get_share_invitations_by_id` | `id` (path, verplicht) | - | Haal één uitnodiging (ShareInvitation) van de ingelogde gebruiker op (inkomend of uitgaand). |
| `POST` | `/ShareInvitations/{id}/accept` | `post_share_invitations_by_id_accept` | `id` (path, verplicht) | - | Reageren de uitgenodigde gebruiker accepteert met `POST /ShareInvitations/{id}/accept`, waardoor de aangeboden toegang wordt ingesteld, of weigert met `POST /ShareInvitations/{id}/decline`. |
| `POST` | `/ShareInvitations/{id}/decline` | `post_share_invitations_by_id_decline` | `id` (path, verplicht) | - | Wijs een ontvangen uitnodiging af als uitgenodigde gebruiker. |
| `POST` | `/ShareInvitations/{id}/revoke` | `post_share_invitations_by_id_revoke` | `id` (path, verplicht) | - | Intrekken met `POST /ShareInvitations/{id}/revoke` kan de afzender (of een administrator) een uitnodiging intrekken waarop nog niet is gereageerd. |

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
