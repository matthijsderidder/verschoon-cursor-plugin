---
name: Verschoon API - Luiers
description: "Werk met Verschoon Luiers (DiapersController, 8 endpoints) via de Verschoon MCP-server: Luiers, elk horend bij een luiermerk."
---

# Verschoon API - Luiers

Luiers, elk horend bij een luiermerk.

- **Controller:** `DiapersController`
- **Basisroute:** `/Diapers`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Diapers` | `get_diapers` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle luiers op die je mag zien met `GET /Diapers`. |
| `POST` | `/Diapers` | `post_diapers` | - | `Diaper` (verplicht: `name`, `diaperBrandId`) | Aanmaken voeg een nieuwe luier toe met `POST /Diapers`. |
| `PUT` | `/Diapers` | `put_diapers` | - | `Diaper` (verplicht: `name`, `diaperBrandId`) | Wijzigen sla wijzigingen aan een bestaande luier op met `PUT /Diapers`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Diapers/ByBrand/{brandId}` | `get_diapers_by_brand_by_brand_id` | `brandId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de luiers van een luiermerk (`GET /Diapers/ByBrand/{brandId}`). |
| `GET` | `/Diapers/{id}` | `get_diapers_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één luier op aan de hand van het id met `GET /Diapers/{id}`. Bestaat de luier niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Diapers/{id}` | `delete_diapers_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een luier met `DELETE /Diapers/{id}`. Hiervoor heb je verwijderrechten nodig. Als luiers dat ondersteunen, wordt de luier alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Diapers/Search/{query}` | `get_diapers_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek luiers op naam met `GET /Diapers/Search/{query}`. |
| `POST` | `/Diapers/{id}/restore` | `post_diapers_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde luier terug met `POST /Diapers/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diaper-brands`
- `api-diaper-changes`
- `api-diaper-series`
- `api-diaper-barcodes`
