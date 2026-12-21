---
name: Verschoon API - Adrescache
description: "Werk met Verschoon Adrescache (LocationCacheController, 9 endpoints) via de Verschoon MCP-server: Adressen in de cache (postcode, huisnummer en straat), om adressen snel op te zoeken."
---

# Verschoon API - Adrescache

Adressen in de cache (postcode, huisnummer en straat), om adressen snel op te zoeken.

- **Controller:** `LocationCacheController`
- **Basisroute:** `/LocationCache`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/LocationCache/ByZipCode/{zipCode}` | `get_location_cache_by_zip_code_by_zip_code` | `zipCode` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de adressen waarvan de postcode de opgegeven tekst bevat (`GET /LocationCache/ByZipCode/{zipCode}`) of zoek één exact adres op met postcode, huisnummer en toevoeging (`GET /LocationCache/ByZipCodeAndNumber/{zipCode}/{number}/{addition}`). |
| `GET` | `/LocationCache/ByZipCodeAndNumber/{zipCode}/{number}/{addition}` | `get_location_cache_by_zip_code_and_number_by_zip_code_by_number_by_addition` | `zipCode` (path, verplicht), `number` (path, verplicht), `addition` (path, verplicht), `includeDeleted` (query) | - | Zoek een gecachet adres op postcode, huisnummer en toevoeging (404 als niet gevonden). |
| `GET` | `/LocationCache/{id}` | `get_location_cache_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één adres op aan de hand van het id met `GET /LocationCache/{id}`. Bestaat het adres niet of mag je het niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/LocationCache/{id}` | `delete_location_cache_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een adres met `DELETE /LocationCache/{id}`. Hiervoor heb je verwijderrechten nodig. Als adressen dat ondersteunen, wordt het adres alleen als verwijderd gemarkeerd en kun je het later herstellen. |
| `GET` | `/LocationCache/Search/{query}` | `get_location_cache_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek adressen op postcode of straat met `GET /LocationCache/Search/{query}`. |
| `POST` | `/LocationCache` | `post_location_cache` | - | `LocationCache` (verplicht: `addressStreet`, `addressNumber`, `zipCode`, `city`) | Aanmaken voeg een nieuw adres toe met `POST /LocationCache`. |
| `PUT` | `/LocationCache` | `put_location_cache` | - | `LocationCache` (verplicht: `addressStreet`, `addressNumber`, `zipCode`, `city`) | Wijzigen sla wijzigingen aan een bestaand adres op met `PUT /LocationCache`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/LocationCache` | `get_location_cache` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle adressen op die je mag zien met `GET /LocationCache`. |
| `POST` | `/LocationCache/{id}/restore` | `post_location_cache_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderd adres terug met `POST /LocationCache/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-locations`
