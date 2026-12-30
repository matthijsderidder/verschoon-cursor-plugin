---
name: Verschoon API - Chatdeelnemers
description: "Werk met Verschoon Chatdeelnemers (ChatParticipantsController, 7 endpoints) via de Verschoon MCP-server: De personen die aan chatgesprekken deelnemen."
---

# Verschoon API - Chatdeelnemers

De personen die aan chatgesprekken deelnemen.

- **Controller:** `ChatParticipantsController`
- **Basisroute:** `/ChatParticipants`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ChatParticipants` | `chat_participants_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle chatdeelnemers op die je mag zien met `GET /ChatParticipants`. |
| `POST` | `/ChatParticipants` | `chat_participants_create` | - | `ChatParticipant` (verplicht: `displayName`, `type`, `threadId`) | Aanmaken voeg een nieuwe chatdeelnemer toe met `POST /ChatParticipants`. |
| `PUT` | `/ChatParticipants` | `chat_participants_update` | - | `ChatParticipant` (verplicht: `displayName`, `type`, `threadId`) | Wijzigen sla wijzigingen aan een bestaande chatdeelnemer op met `PUT /ChatParticipants`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ChatParticipants/{id}` | `chat_participants_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één chatdeelnemer op aan de hand van het id met `GET /ChatParticipants/{id}`. Bestaat de chatdeelnemer niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ChatParticipants/{id}` | `chat_participants_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een chatdeelnemer met `DELETE /ChatParticipants/{id}`. Hiervoor heb je verwijderrechten nodig. Als chatdeelnemers dat ondersteunen, wordt de chatdeelnemer alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/ChatParticipants/Search/{query}` | `chat_participants_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek chatdeelnemers op weergavenaam met `GET /ChatParticipants/Search/{query}`. |
| `POST` | `/ChatParticipants/{id}/restore` | `chat_participants_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde chatdeelnemer terug met `POST /ChatParticipants/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-chat-threads`
- `api-chat-messages`
- `api-users`
