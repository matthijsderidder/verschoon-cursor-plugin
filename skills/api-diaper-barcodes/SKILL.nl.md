---
name: Verschoon API - Barcodes en luierbarcodes
description: "Werk met Verschoon barcodes (BarcodesController, 10 endpoints) en de koppelingen tussen luiers en barcodes (DiaperBarcodesController, 6 endpoints) via de Verschoon MCP-server: barcodes (EAN/GTIN) van producten, productzoekopdrachten op barcode of naam met externe providers, en de koppelingen van barcodes aan luiers (bijvoorbeeld per verpakkingsgrootte of land)."
---

# Verschoon API - Barcodes en luierbarcodes

Barcodes (EAN/GTIN) van producten staan in `Barcodes`; een barcode wordt via de relatie `DiaperBarcodes` (`diaperId` + `barcodeId`) aan een luier gekoppeld. Een luier kan meerdere barcodes hebben, bijvoorbeeld per verpakkingsgrootte of land.

- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Barcodes

- **Controller:** `BarcodesController`
- **Basisroute:** `/Barcodes`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een barcode als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde barcodes te zien, en het `/restore`-endpoint om een barcode te herstellen.
- **Velden (`Barcode`):** `id`, `code` (verplicht; genormaliseerde EAN-13 / GTIN, een 12-cijferige UPC-A wordt met een voorloopnul opgeslagen; uniek onder niet-verwijderde barcodes), `name` (optionele verpakkings- of winkelnaam; alleen gevuld als die afwijkt van de gekoppelde luier of als er geen luier gekoppeld is), `brand` (optioneel), `description`, `image`, `packCount` (totaal aantal stuks voor deze barcode, ook bij een bundel: 40 bij een omdoos van 4x10), `bundleCount` (aantal pakken in een bundel of omdoos: 4 bij een omdoos van 4x10), `isBundle` (alleen-lezen, true als `bundleCount` > 1), `country` (ISO 3166-1 alpha-2, bijvoorbeeld NL, BE of DE; leeg als de barcode niet landspecifiek is), `created`, `updated`, `deleted`.
- **Normalisatie:** `code` wordt bij aanmaken en wijzigen genormaliseerd (spaties en streepjes worden verwijderd, UPC-A wordt EAN-13); 409 als een andere niet-verwijderde barcode dezelfde code al heeft.

### Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Barcodes` | `barcodes_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle barcodes op die je mag zien met `GET /Barcodes`. |
| `POST` | `/Barcodes` | `barcodes_create` | - | `Barcode` (verplicht: `code`) | Aanmaken voeg een nieuwe barcode toe met `POST /Barcodes`. Koppel deze aan een luier met `POST /DiaperBarcodes`. |
| `PUT` | `/Barcodes` | `barcodes_update` | - | `Barcode` (verplicht: `id`, `code`) | Wijzigen sla wijzigingen aan een bestaande barcode op met `PUT /Barcodes`. Hiervoor heb je schrijfrechten nodig. `deleted` kan niet worden gewijzigd, en een verwijderde barcode kan pas worden gewijzigd (404) nadat deze is hersteld. |
| `GET` | `/Barcodes/Lookup/{code}` | `barcodes_lookup` | `code` (path, verplicht) | - | Zoek een product op barcode in Verschoon, de barcodecache en de externe providers (Open Products Facts, UPCitemdb, EAN-Search, Barcode Lookup), met de gekoppelde luier als die er is (`GET /Barcodes/Lookup/{code}`). EAN-8, EAN-13, UPC-A en GTIN-14 worden ondersteund. Geeft een lijst `BarcodeLookupItem` terug, leeg als er niets is gevonden; 400 bij een ongeldige barcode. |
| `GET` | `/Barcodes/Search` | `barcodes_lookup_by_name` | `query` (query, verplicht, 2 tot 128 tekens) | - | Zoek producten op naam of merk in Verschoon en de externe providers, met de gekoppelde luier als die er is (`GET /Barcodes/Search?query=...`). Geeft een lijst `BarcodeLookupItem` terug; 400 bij een ongeldige zoekopdracht. |
| `GET` | `/Barcodes/ByDiaper/{diaperId}` | `barcodes_get_by_diaper` | `diaperId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filteren vraag alleen de barcodes op die aan een luier gekoppeld zijn (`GET /Barcodes/ByDiaper/{diaperId}`). |
| `GET` | `/Barcodes/Search/{query}` | `barcodes_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek barcodes die in Verschoon geregistreerd zijn waarvan de code, naam of het merk de zoektekst bevat met `GET /Barcodes/Search/{query}`. Externe providers worden niet gebruikt. |
| `GET` | `/Barcodes/{id}` | `barcodes_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één barcode op aan de hand van het id met `GET /Barcodes/{id}`. Bestaat de barcode niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Barcodes/{id}` | `barcodes_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een barcode met `DELETE /Barcodes/{id}`. Hiervoor heb je verwijderrechten nodig. De barcode wordt alleen als verwijderd gemarkeerd en kan later worden hersteld; de koppelingen met luiers blijven bestaan, maar worden niet meer teruggegeven. |
| `POST` | `/Barcodes/{id}/restore` | `barcodes_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde barcode terug met `POST /Barcodes/{id}/restore`; 409 als dezelfde code opnieuw is geregistreerd. |

### Zoekresultaten (`BarcodeLookupItem`)

`GET /Barcodes/Lookup/{code}` en `GET /Barcodes/Search?query=` geven `id` (`Guid.Empty` als het product niet in Verschoon geregistreerd is, dus een resultaat van een externe provider), `code`, `name` en `brand` (de naam en het merk van de gekoppelde luier als de barcode zelf geen naam of merk heeft), `description`, `image`, `packCount`, `bundleCount`, `isBundle`, `country`, `provider` (de bron van het resultaat), `diaperId` en `diaper` (de gekoppelde luier met merk en serie, null als die er niet is) terug.

## Luierbarcodes (koppelingen)

- **Controller:** `DiaperBarcodesController`
- **Basisroute:** `/DiaperBarcodes`
- **Sleutel:** een koppeling heeft geen eigen id; de sleutel is `diaperId` + `barcodeId`.
- **Velden (`DiaperBarcode`):** `diaperId`, `barcodeId`, `barcode` (de gekoppelde barcode, alleen-lezen).
- **Geen soft delete:** het verwijderen van een koppeling verwijdert deze echt; de barcode zelf blijft bestaan. Er is geen `PUT`, `restore` of `includeDeleted`.

### Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/DiaperBarcodes` | `diaper_barcodes_list` | `skip` (query), `take` (query) | - | Lijst vraag alle koppelingen tussen luiers en barcodes op die je mag zien, met hun barcode, met `GET /DiaperBarcodes`. Koppelingen van verwijderde luiers of barcodes worden niet meegenomen. |
| `POST` | `/DiaperBarcodes` | `diaper_barcodes_create` | - | `DiaperBarcode` (verplicht: `diaperId`, `barcodeId`) | Aanmaken koppel een bestaande barcode aan een bestaande luier met `POST /DiaperBarcodes`. Geeft de bestaande koppeling terug als ze al gekoppeld zijn. |
| `GET` | `/DiaperBarcodes/ByDiaper/{diaperId}` | `diaper_barcodes_get_by_diaper` | `diaperId` (path, verplicht), `skip` (query), `take` (query) | - | Filteren vraag alleen de barcodekoppelingen van een luier op (`GET /DiaperBarcodes/ByDiaper/{diaperId}`). |
| `GET` | `/DiaperBarcodes/ByBarcode/{barcodeId}` | `diaper_barcodes_get_by_barcode` | `barcodeId` (path, verplicht), `skip` (query), `take` (query) | - | Filteren vraag alleen de luierkoppelingen van een barcode op (`GET /DiaperBarcodes/ByBarcode/{barcodeId}`). |
| `GET` | `/DiaperBarcodes/{diaperId}/{barcodeId}` | `diaper_barcodes_get` | `diaperId` (path, verplicht), `barcodeId` (path, verplicht) | - | Opvragen haal de koppeling tussen een luier en een barcode op met `GET /DiaperBarcodes/{diaperId}/{barcodeId}`; 404 als ze niet gekoppeld zijn of je deze niet mag zien. |
| `DELETE` | `/DiaperBarcodes/{diaperId}/{barcodeId}` | `diaper_barcodes_delete` | `diaperId` (path, verplicht), `barcodeId` (path, verplicht) | - | Verwijderen verwijder de koppeling tussen een luier en een barcode met `DELETE /DiaperBarcodes/{diaperId}/{barcodeId}`. De barcode zelf blijft bestaan. Geeft het aantal verwijderde koppelingen terug. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-diapers`
- `api-diaper-series`
- `api-diaper-brands`
