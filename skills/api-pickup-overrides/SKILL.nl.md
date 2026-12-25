---
name: Verschoon API - Ophaalkeuzes
description: "Werk met Verschoon Ophaalkeuzes (PickupOverridesController, 7 endpoints) via de Verschoon MCP-server: De ophaalkeuze van een locatie voor één dag (overslaan of komen)."
---

# Verschoon API - Ophaalkeuzes

De ophaalkeuze van een locatie voor één dag (overslaan of komen).

- **Controller:** `PickupOverridesController`
- **Basisroute:** `/PickupOverrides`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PickupOverrides` | `get_pickup_overrides` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Ophaalkeuzes die je mag zien. |
| `POST` | `/PickupOverrides` | `post_pickup_overrides` | - | `PickupOverride` (verplicht: `locationId`, `date`) | Stelt de ophaalkeuze van een locatie voor één dag in: maakt deze aan (201), of wijzigt de bestaande keuze van die dag (200). Hiervoor heb je schrijfrechten op de locatie nodig. |
| `PUT` | `/PickupOverrides` | `put_pickup_overrides` | - | `PickupOverride` (verplicht: `locationId`, `date`) | Stelt de ophaalkeuze van een locatie voor één dag in, net als de POST. Om een keuze naar een andere dag te verplaatsen, verwijder je deze en stel je de andere dag in. |
| `GET` | `/PickupOverrides/ByLocation/{locationId}` | `get_pickup_overrides_by_location_by_location_id` | `locationId` (path, verplicht), `from` (query), `to` (query), `includeDeleted` (query), `skip` (query), `take` (query) | - | Ophaalkeuzes van een locatie die je mag zien, optioneel beperkt tot een datumbereik. |
| `GET` | `/PickupOverrides/{id}` | `get_pickup_overrides_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één ophaalkeuze op aan de hand van het id met `GET /PickupOverrides/{id}`. Bestaat deze niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PickupOverrides/{id}` | `delete_pickup_overrides_by_id` | `id` (path, verplicht) | - | Verwijdert een ophaalkeuze (soft delete; hiervoor heb je verwijderrechten op de locatie nodig). |
| `POST` | `/PickupOverrides/{id}/restore` | `post_pickup_overrides_by_id_restore` | `id` (path, verplicht) | - | Herstelt een verwijderde ophaalkeuze (hiervoor heb je verwijderrechten op de locatie nodig); 409 als de dag een nieuwere keuze heeft. |

## Velden (`PickupOverride`)

- `locationId`, `date`: de locatie en de dag van de keuze.
- `skip`: `true` = de ophaling op die dag overslaan, `false` = komen.
- `absenceId`: de afwezigheid die aan deze keuze is gekoppeld, indien van toepassing; `notes`.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pickup-requests`
- `api-trips`
- `api-locations`
- `api-absences`
- `api-calendar`
