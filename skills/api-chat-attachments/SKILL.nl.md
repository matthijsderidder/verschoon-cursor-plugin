---
name: Verschoon API - Chatbijlagen
description: "Werk met Verschoon Chatbijlagen (ChatAttachmentsController, 7 endpoints) via de Verschoon MCP-server: Bestanden die aan chatberichten zijn gekoppeld."
---

# Verschoon API - Chatbijlagen

Bestanden die aan chatberichten zijn gekoppeld.

- **Controller:** `ChatAttachmentsController`
- **Basisroute:** `/ChatAttachments`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/ChatAttachments` | `get_chat_attachments` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle chatbijlagen op die je mag zien met `GET /ChatAttachments`. |
| `POST` | `/ChatAttachments` | `post_chat_attachments` | - | `ChatAttachment` (verplicht: `mimeType`, `fileName`, `fileSize`, `fileUrl`, `previewUrl`, `messageId`) | Aanmaken voeg een nieuwe chatbijlage toe met `POST /ChatAttachments`. |
| `PUT` | `/ChatAttachments` | `put_chat_attachments` | - | `ChatAttachment` (verplicht: `mimeType`, `fileName`, `fileSize`, `fileUrl`, `previewUrl`, `messageId`) | Wijzigen sla wijzigingen aan een bestaande chatbijlage op met `PUT /ChatAttachments`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/ChatAttachments/{id}` | `get_chat_attachments_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één chatbijlage op aan de hand van het id met `GET /ChatAttachments/{id}`. Bestaat de chatbijlage niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/ChatAttachments/{id}` | `delete_chat_attachments_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een chatbijlage met `DELETE /ChatAttachments/{id}`. Hiervoor heb je verwijderrechten nodig. Als chatbijlagen dat ondersteunen, wordt de chatbijlage alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/ChatAttachments/Search/{query}` | `get_chat_attachments_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek chatbijlagen op bestandsnaam met `GET /ChatAttachments/Search/{query}`. |
| `POST` | `/ChatAttachments/{id}/restore` | `post_chat_attachments_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde chatbijlage terug met `POST /ChatAttachments/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-chat-threads`
- `api-chat-messages`
