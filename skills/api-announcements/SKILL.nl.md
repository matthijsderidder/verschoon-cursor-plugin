---
name: Verschoon API - Aankondigingen
description: "Werk met Verschoon Aankondigingen (AnouncementsController, 7 endpoints) via de Verschoon MCP-server: Aankondigingen die aan gebruikers worden getoond. De route gebruikt de oorspronkelijke spelling, Anouncements."
---

# Verschoon API - Aankondigingen

Aankondigingen die aan gebruikers worden getoond. De route gebruikt de oorspronkelijke spelling, Anouncements.

- **Controller:** `AnouncementsController`
- **Basisroute:** `/Anouncements`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Let op de spelling:** de controller, route (`/Anouncements`) en MCP-toolnamen (`*_anouncements*`) gebruiken één `n` (`Anouncements`). Gebruik altijd de exacte MCP-toolnamen uit de tabel hieronder.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Anouncements` | `get_anouncements` | `includeDeleted` (query), `skip` (query), `take` (query) | - | Lijst vraag alle aankondigingen op die je mag zien met `GET /Anouncements`. |
| `POST` | `/Anouncements` | `post_anouncements` | - | `Anouncement` (verplicht: `title`) | Aanmaken voeg een nieuwe aankondiging toe met `POST /Anouncements`. |
| `PUT` | `/Anouncements` | `put_anouncements` | - | `Anouncement` (verplicht: `title`) | Wijzigen sla wijzigingen aan een bestaande aankondiging op met `PUT /Anouncements`. Hiervoor heb je schrijfrechten nodig. |
| `GET` | `/Anouncements/{id}` | `get_anouncements_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Opvragen haal één aankondiging op aan de hand van het id met `GET /Anouncements/{id}`. Bestaat de aankondiging niet of mag je hem niet zien, dan geeft de API 404 terug. |
| `DELETE` | `/Anouncements/{id}` | `delete_anouncements_by_id` | `id` (path, verplicht) | - | Verwijderen verwijder een aankondiging met `DELETE /Anouncements/{id}`. Hiervoor heb je verwijderrechten nodig. Als aankondigingen dat ondersteunen, wordt de aankondiging alleen als verwijderd gemarkeerd en kun je hem later herstellen. |
| `GET` | `/Anouncements/Search/{query}` | `get_anouncements_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoeken zoek aankondigingen op titel met `GET /Anouncements/Search/{query}`. |
| `POST` | `/Anouncements/{id}/restore` | `post_anouncements_by_id_restore` | `id` (path, verplicht) | - | Herstellen zet een verwijderde aankondiging terug met `POST /Anouncements/{id}/restore`. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-message-templates`
- `api-notifications`
