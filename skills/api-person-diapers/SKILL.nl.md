---
name: Verschoon API - Luiers per persoon
description: "Werk met Verschoon Luiers per persoon (PersonDiapersController, 7 endpoints) via de Verschoon MCP-server: Luiers die aan een persoon zijn toegewezen, uit de catalogus of als eigen invoer."
---

# Verschoon API - Luiers per persoon

Luiers die aan een persoon zijn toegewezen, uit de catalogus of als eigen invoer.

- **Controller:** `PersonDiapersController`
- **Basisroute:** `/PersonDiapers`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/PersonDiapers` | `get_person_diapers` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Luiers van personen die je mag zien. |
| `POST` | `/PersonDiapers` | `post_person_diapers` | - | `PersonDiaper` (verplicht: `personId`) | Wijst een luier toe aan een persoon: uit de catalogus (`diaperId`) of als eigen invoer (hiervoor heb je schrijfrechten op de persoon nodig). Met `isDefault` zijn de andere luiers van de persoon niet langer de standaard. |
| `PUT` | `/PersonDiapers` | `put_person_diapers` | - | `PersonDiaper` (verplicht: `personId`) | Wijzigt een toegewezen luier (hiervoor heb je schrijfrechten op de persoon nodig). Met `isDefault` zijn de andere luiers van de persoon niet langer de standaard. |
| `GET` | `/PersonDiapers/ByPerson/{personId}` | `get_person_diapers_by_person_by_person_id` | `personId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Luiers van een persoon die je mag zien. |
| `GET` | `/PersonDiapers/{id}` | `get_person_diapers_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één toegewezen luier op aan de hand van het id met `GET /PersonDiapers/{id}`. Bestaat deze niet of mag je deze niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/PersonDiapers/{id}` | `delete_person_diapers_by_id` | `id` (path, verplicht) | - | Verwijdert een luier van een persoon (soft delete; hiervoor heb je schrijfrechten op de persoon nodig). |
| `POST` | `/PersonDiapers/{id}/restore` | `post_person_diapers_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde toegewezen luier terug met `POST /PersonDiapers/{id}/restore`. |

## Velden (`PersonDiaper`)

- `personId`: de persoon.
- `diaperId`: een luier uit de catalogus; of een eigen invoer met `customBrand`, `customSeries`, `customName` en `customWeight`.
- `isReusable`: een wasbare luier; `label`: een optioneel label; `isDefault`: de standaardluier van de persoon.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-persons`
- `api-diapers`
- `api-diaper-changes`
