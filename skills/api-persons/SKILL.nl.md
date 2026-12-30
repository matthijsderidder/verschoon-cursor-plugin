---
name: Verschoon API - Personen
description: "Werk met Verschoon Personen (PersonsController, 8 endpoints) via de Verschoon MCP-server: Personen, zoals kinderen, verzorgers en chauffeurs."
---

# Verschoon API - Personen

Personen, zoals kinderen, verzorgers en chauffeurs.

- **Controller:** `PersonsController`
- **Basisroute:** `/Persons`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **Handige MCP-tool:** `list_persons` (handig read-only overzicht van toegankelijke, niet-verwijderde personen).
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Persons/ByUser/{userId}` | `persons_get_by_user` | `userId` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Filter personen gekoppeld aan de opgegeven gebruiker (eigen persoon of gedeeld via een groep). |
| `GET` | `/Persons/{id}` | `persons_get` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één persoon op aan de hand van het id met `GET /Persons/{id}`. Bestaat de persoon niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Persons/{id}` | `persons_delete` | `id` (path, verplicht) | - | Verwijderen verwijder een persoon met `DELETE /Persons/{id}`. Hiervoor heb je verwijderrechten nodig. Als personen dat ondersteunen, wordt de persoon alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Persons/Search/{query}` | `persons_search` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek personen op naam met `GET /Persons/Search/{query}`. |
| `POST` | `/Persons` | `persons_create` | - | `Person` (verplicht: `name`, `birthDay`, `gender`) | Aanmaken voeg een nieuwe persoon toe met `POST /Persons`. |
| `PUT` | `/Persons` | `persons_update` | - | `Person` (verplicht: `name`, `birthDay`, `gender`) | Wijzigen sla wijzigingen aan een bestaande persoon op met `PUT /Persons`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Persons` | `persons_list` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle personen op die je mag zien met `GET /Persons`. |
| `POST` | `/Persons/{id}/restore` | `persons_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde persoon terug met `POST /Persons/{id}/restore`. |

## Velden

- **`isSelfChanging`**: de persoon verschoont zichzelf.
- **`pottyStatus`** (`PottyStatus`-vlaggen): `None`, `Pee`, `Poo`, `Daytime`, `Nap`, `OnTheGo`, `Night`, `Fully`; geeft aan hoe ver de persoon is met zindelijkheid.
- **`ownerGroupId`**: de groep waarvoor de persoon is aangemaakt. Een persoon die nog aan geen enkele groep is gekoppeld, kan door een beheerder van die groep (of de hoofdgroep daarvan) worden gekoppeld via `PUT /Groups/{id}/persons/{personId}`; anders kan alleen een Administrator de persoon direct koppelen en gebruiken anderen een deeluitnodiging (ShareInvitation).
- **`externalReference`**: een optionele externe referentie van de persoon.

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `account-link-and-migrate`
- `api-users`
- `api-groups`
- `api-diaper-changes`
- `api-absences`
- `api-person-diapers`
- `api-person-goals`
- `api-pairing-requests`
