---
name: Verschoon API - Chatgesprekken
description: "Werk met Verschoon Chatgesprekken (ChatThreadsController, 7 endpoints) via de Verschoon MCP-server: Chatgesprekken en hun onderwerp."
---

# Verschoon API - Chatgesprekken

Chatgesprekken en hun onderwerp.

- **Controller:** `ChatThreadsController`
- **Basisroute:** `/ChatThreads`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ChatThreads` | `get_chat_threads` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle chatgesprekken op die je mag zien met `GET /ChatThreads`. |
| `POST` | `/ChatThreads` | `post_chat_threads` | - | `ChatThread` (verplicht: `topic`) | Aanmaken voeg een nieuw chatgesprek toe met `POST /ChatThreads`. |
| `PUT` | `/ChatThreads` | `put_chat_threads` | - | `ChatThread` (verplicht: `topic`) | Wijzigen sla wijzigingen aan een bestaand chatgesprek op met `PUT /ChatThreads`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ChatThreads/{id}` | `get_chat_threads_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één chatgesprek op aan de hand van het id met `GET /ChatThreads/{id}`. Bestaat het chatgesprek niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ChatThreads/{id}` | `delete_chat_threads_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een chatgesprek met `DELETE /ChatThreads/{id}`. Hiervoor heb je verwijderrechten nodig. Als chatgesprekken dat ondersteunen, wordt het chatgesprek alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/ChatThreads/Search/{query}` | `get_chat_threads_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek chatgesprekken op onderwerp met `GET /ChatThreads/Search/{query}`. |
| `POST` | `/ChatThreads/{id}/restore` | `post_chat_threads_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd chatgesprek terug met `POST /ChatThreads/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-chat-messages`
- `api-chat-participants`
- `api-chat-attachments`
