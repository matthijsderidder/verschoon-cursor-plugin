---
name: Verschoon API - Emmerbroadcasts
description: "Werk met Verschoon Emmerbroadcasts (PailBroadcastsController, 5 endpoints) via de Verschoon MCP-server: Verstuur een commando naar meerdere slimme emmers tegelijk (per lijst, locatie, groep of alle geregistreerde emmers) en bekijk de afleverstatus per emmer."
---

# Verschoon API - Emmerbroadcasts

Verstuur een commando naar meerdere slimme emmers tegelijk (per lijst, locatie, groep of alle geregistreerde emmers) en bekijk de afleverstatus per emmer.

- **Controller:** `PailBroadcastsController`
- **Basisroute:** `/PailBroadcasts`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.commands`. Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `POST` | `/PailBroadcasts/things` | `post_pail_broadcasts_things` | - | `PailBroadcastRequest` | Stuur een commando naar de opgegeven emmers (emmers zonder commandorechten worden overgeslagen). |
| `POST` | `/PailBroadcasts/locations/{locationId}` | `post_pail_broadcasts_locations_by_location_id` | `locationId` (path, verplicht) | `PailBroadcastRequest` | Stuur een commando naar alle geregistreerde emmers van een locatie. |
| `POST` | `/PailBroadcasts/groups/{groupId}` | `post_pail_broadcasts_groups_by_group_id` | `groupId` (path, verplicht) | `PailBroadcastRequest` | Stuur een commando naar alle geregistreerde emmers van de locaties in een groep. |
| `POST` | `/PailBroadcasts/all` | `post_pail_broadcasts_all` | - | `PailBroadcastRequest` | Stuur een commando naar alle geregistreerde emmers (alleen beheerders). |
| `GET` | `/PailBroadcasts/{broadcastId}` | `get_pail_broadcasts_by_broadcast_id` | `broadcastId` (path, verplicht) | - | Bekijk de status per emmer van een broadcast (alleen zichtbaar voor de maker en beheerders). |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-pail-commands`
- `api-locations`
- `api-groups`
