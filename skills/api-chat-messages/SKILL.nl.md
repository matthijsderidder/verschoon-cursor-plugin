---
name: Verschoon API - Chatberichten
description: "Werk met Verschoon Chatberichten (ChatMessagesController, 7 endpoints) via de Verschoon MCP-server: De berichten in chatgesprekken."
---

# Verschoon API - Chatberichten

De berichten in chatgesprekken.

- **Controller:** `ChatMessagesController`
- **Basisroute:** `/ChatMessages`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ChatMessages` | `chat_messages_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle chatberichten op die je mag zien met `GET /ChatMessages`. |
| `POST` | `/ChatMessages` | `chat_messages_create` | - | `ChatMessage` (verplicht: `version`, `content`, `initiatorId`, `threadId`) | Aanmaken voeg een nieuw chatbericht toe met `POST /ChatMessages`. |
| `PUT` | `/ChatMessages` | `chat_messages_update` | - | `ChatMessage` (verplicht: `version`, `content`, `initiatorId`, `threadId`) | Wijzigen sla wijzigingen aan een bestaand chatbericht op met `PUT /ChatMessages`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ChatMessages/{id}` | `chat_messages_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één chatbericht op aan de hand van het id met `GET /ChatMessages/{id}`. Bestaat het chatbericht niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ChatMessages/{id}` | `chat_messages_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een chatbericht met `DELETE /ChatMessages/{id}`. Hiervoor heb je verwijderrechten nodig. Als chatberichten dat ondersteunen, wordt het chatbericht alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/ChatMessages/Search/{query}` | `chat_messages_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek chatberichten op inhoud met `GET /ChatMessages/Search/{query}`. |
| `POST` | `/ChatMessages/{id}/restore` | `chat_messages_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd chatbericht terug met `POST /ChatMessages/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-chat-threads`
- `api-chat-attachments`
- `api-chat-participants`
