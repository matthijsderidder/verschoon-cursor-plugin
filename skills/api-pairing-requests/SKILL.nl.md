---
name: Verschoon API - Koppelverzoeken
description: "Werk met Verschoon Koppelverzoeken (PairingRequestsController, 9 endpoints) via de Verschoon MCP-server: Koppelen met wederzijdse toestemming via een QR-code of koppelcode om personen, groepen, locaties of emmers te delen, inclusief verlopen, verlengen en intrekken van toegang."
---

# Verschoon API - Koppelverzoeken

Koppelen met wederzijdse toestemming via een QR-code of koppelcode om personen, groepen, locaties of emmers te delen, inclusief verlopen, verlengen en intrekken van toegang.

- **Controller:** `PairingRequestsController`
- **Basisroute:** `/PairingRequests`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PairingRequests` | `pairing_requests_list` | `status` (query), `skip` (query), `take` (query) | - | De koppelverzoeken van de ingelogde gebruiker, als initiator en als tegenpartij (nieuwste eerst). |
| `POST` | `/PairingRequests` | `pairing_requests_create` | - | `CreatePairingRequest` (verplicht: `items`) | Gebruiker 1 maakt een koppelverzoek aan. Voor elk item moet de initiator het doel mogen delen: voor Group/Location/Pail is ManageMembers nodig (Owner om Owner te geven); voor Person is ManageSharing nodig (Owner om Owner te geven). |
| `POST` | `/PairingRequests/claim` | `pairing_requests_claim` | - | `ClaimPairingRequest` (`id` uit de QR-code, of `pairingCode`) | Gebruiker 2 claimt een openstaand koppelverzoek via het id (QR-code) of de koppelcode. De initiator kan het eigen verzoek niet claimen. Als dezelfde tegenpartij opnieuw claimt, wordt de samenvatting teruggegeven. |
| `GET` | `/PairingRequests/{id}` | `pairing_requests_get` | `id` (path, verplicht) | - | Eén koppelverzoek met de samenvatting. Zichtbaar voor de initiator en de tegenpartij; een openstaand verzoek dat nog niet is geclaimd, is ook zichtbaar voor elke ingelogde gebruiker die het id kent (bijv. na het scannen van de QR-code). |
| `POST` | `/PairingRequests/{id}/confirm` | `pairing_requests_confirm` | `id` (path, verplicht) | `ConfirmPairingRequest` (optioneel: `items`) | Gebruiker 1 of gebruiker 2 bevestigt de samenvatting. De tegenpartij kan haar groepen kiezen voor items met LinkKind CounterpartyGroup en zonder GroupId. Als beiden hebben bevestigd, worden de rechten van de initiator opnieuw gecontroleerd, worden de koppelingen in één transactie aangemaakt of bijgewerkt en wordt de status Completed. |
| `POST` | `/PairingRequests/{id}/cancel` | `pairing_requests_cancel` | `id` (path, verplicht) | - | De initiator annuleert een openstaand koppelverzoek of een koppelverzoek dat op bevestiging wacht. |
| `POST` | `/PairingRequests/{id}/reject` | `pairing_requests_reject` | `id` (path, verplicht) | - | De tegenpartij wijst een koppelverzoek af dat op bevestiging wacht. |
| `POST` | `/PairingRequests/{id}/extend` | `pairing_requests_extend` | `id` (path, verplicht) | `ExtendPairingRequest` (`accessExpiresAt`; null = onbeperkt) | De initiator wijzigt het einde van de toegang van een voltooide koppeling (een nieuwe datum, of null = onbeperkt). Een verlopen koppeling wordt hersteld. De herinneringen voor het verlopen worden gereset. |
| `POST` | `/PairingRequests/{id}/revoke` | `pairing_requests_revoke` | `id` (path, verplicht) | - | De initiator trekt de toegang van een voltooide koppeling in, ook als die geen einddatum heeft (AVG). Alleen de koppelingen die deze koppeling aan de tegenpartij heeft gegeven, worden verwijderd. |

## Verloop en velden

1. De initiator maakt het verzoek aan (`POST /PairingRequests`) met `items` (elk: `targetType` Person, Group, Location of Pail; `targetId`; `requestedAccess`; optioneel `linkKind` en `groupId`), optioneel `expiresInMinutes` (1..10080, standaard 15), optioneel `accessExpiresAt` (einde van de gegeven toegang, bijv. voor een oppas) en een optionele `note`. Het antwoord bevat de `pairingCode` en `qrPayload` (`verschoon://pairing/{id}`), alleen voor de initiator.
2. De tegenpartij claimt het verzoek (`POST /PairingRequests/claim`) en beiden bekijken de samenvatting.
3. Beiden bevestigen (`POST /PairingRequests/{id}/confirm`); de tegenpartij geeft gekozen groepen mee in `items` (`itemId`, `groupId`) als `requiresGroupSelection` waar is.
- `status` (`PairingRequestStatus`): `Pending`, `AwaitingConfirmation`, `Completed`, `Cancelled`, `Rejected`, `Expired`, `Revoked`, `AccessExpired`.
- Toon de samenvatting aan de gebruiker en vraag om bevestiging voordat je claimt, bevestigt, annuleert, afwijst, verlengt of intrekt.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-share-invitations`
- `api-persons`
- `api-groups`
- `api-locations`
- `api-pails`
