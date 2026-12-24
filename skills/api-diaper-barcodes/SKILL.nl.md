---
name: Verschoon API - Luierbarcodes
description: "Werk met Verschoon Luierbarcodes (DiaperBarcodesController, 8 endpoints) via de Verschoon MCP-server: Barcodes van luiers (bijvoorbeeld per verpakkingsgrootte of land), elk horend bij een luier."
---

# Verschoon API - Luierbarcodes

Barcodes van luiers (bijvoorbeeld per verpakkingsgrootte of land), elk horend bij een luier.

- **Controller:** `DiaperBarcodesController`
- **Basisroute:** `/DiaperBarcodes`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperBarcodes` | `get_diaper_barcodes` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle luierbarcodes op die je mag zien met `GET /DiaperBarcodes`. |
| `POST` | `/DiaperBarcodes` | `post_diaper_barcodes` | - | `DiaperBarcode` (verplicht: `barcode`, `diaperId`) | Aanmaken voeg een nieuwe luierbarcode toe met `POST /DiaperBarcodes`. |
| `PUT` | `/DiaperBarcodes` | `put_diaper_barcodes` | - | `DiaperBarcode` (verplicht: `barcode`, `diaperId`) | Wijzigen sla wijzigingen aan een bestaande luierbarcode op met `PUT /DiaperBarcodes`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/DiaperBarcodes/ByDiaper/{diaperId}` | `get_diaper_barcodes_by_diaper_by_diaper_id` | `diaperId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de barcodes van een luier (`GET /DiaperBarcodes/ByDiaper/{diaperId}`). |
| `GET` | `/DiaperBarcodes/Search/{query}` | `get_diaper_barcodes_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek luierbarcodes waarvan de barcode de zoektekst bevat met `GET /DiaperBarcodes/Search/{query}`. |
| `GET` | `/DiaperBarcodes/{id}` | `get_diaper_barcodes_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één luierbarcode op aan de hand van het id met `GET /DiaperBarcodes/{id}`. Bestaat de luierbarcode niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/DiaperBarcodes/{id}` | `delete_diaper_barcodes_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een luierbarcode met `DELETE /DiaperBarcodes/{id}`. Hiervoor heb je verwijderrechten nodig. Als luierbarcodes dat ondersteunen, wordt de luierbarcode alleen als verwijderd gemarkeerd en kun je deze later herstellen. |
| `POST` | `/DiaperBarcodes/{id}/restore` | `post_diaper_barcodes_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde luierbarcode terug met `POST /DiaperBarcodes/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diapers`
- `api-diaper-series`
- `api-diaper-brands`
