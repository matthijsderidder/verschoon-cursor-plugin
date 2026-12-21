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

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ChatMessages` | `get_chat_messages` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle chatberichten op die je mag zien met `GET /ChatMessages`. |
| `POST` | `/ChatMessages` | `post_chat_messages` | - | `ChatMessage` (verplicht: `version`, `content`, `initiatorId`, `threadId`) | Aanmaken voeg een nieuw chatbericht toe met `POST /ChatMessages`. |
| `PUT` | `/ChatMessages` | `put_chat_messages` | - | `ChatMessage` (verplicht: `version`, `content`, `initiatorId`, `threadId`) | Wijzigen sla wijzigingen aan een bestaand chatbericht op met `PUT /ChatMessages`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ChatMessages/{id}` | `get_chat_messages_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één chatbericht op aan de hand van het id met `GET /ChatMessages/{id}`. Bestaat het chatbericht niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ChatMessages/{id}` | `delete_chat_messages_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een chatbericht met `DELETE /ChatMessages/{id}`. Hiervoor heb je verwijderrechten nodig. Als chatberichten dat ondersteunen, wordt het chatbericht alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/ChatMessages/Search/{query}` | `get_chat_messages_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek chatberichten op inhoud met `GET /ChatMessages/Search/{query}`. |
| `POST` | `/ChatMessages/{id}/restore` | `post_chat_messages_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd chatbericht terug met `POST /ChatMessages/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-chat-threads`
- `api-chat-attachments`
- `api-chat-participants`
