---
name: Verschoon API - Gebruikers
description: "Werk met Verschoon Gebruikers (UsersController, 10 endpoints) via de Verschoon MCP-server: Verschoon-gebruikersaccounts: bekijk je eigen profiel en taalvoorkeur, en (als beheerder) zoek, maak, wijzig, verwijder en herstel gebruikersaccounts."
---

# Verschoon API - Gebruikers

Verschoon-gebruikersaccounts: bekijk je eigen profiel en taalvoorkeur, en (als beheerder) zoek, maak, wijzig, verwijder en herstel gebruikersaccounts.

- **Controller:** `UsersController`
- **Basisroute:** `/Users`
- **Scopes & autorisatie:** `api.read` (`GET`), `api.write` (`POST`/`PUT`), `api.delete` (`DELETE`). Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **Paginering:** lijst-, zoek- en filter-endpoints accepteren optionele queryparameters `skip` en `take` (standaard 100, maximaal 500; het totaal aantal staat in de `X-Total-Count`-header).
- **Soft delete & herstellen:** verwijderen markeert een item als verwijderd; gebruik waar ondersteund `includeDeleted=true` om verwijderde items te zien, en het `/restore`-endpoint om een item te herstellen.
- **Handige MCP-tool:** `get_current_user` (handig read-only overzicht van de naam en token-claims van de ingelogde gebruiker).

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `GET` | `/Users/me` | `get_users_me` | - | - | Haal het gebruikersprofiel op van het huidige toegangstoken. |
| `PUT` | `/Users/me` | `put_users_me` | - | `UpdateMyProfileRequest` | Werkt je eigen profiel bij (`firstName`, `middleName`, `lastName`, `phoneNumber`, `icon`). Weggelaten (null) velden blijven ongewijzigd; een leeg tussenvoegsel, telefoonnummer of icoon wist het veld. De taal wijzig je met `PUT /Users/me/language`. |
| `GET` | `/Users/{id}` | `get_users_by_id` | `id` (path, verplicht), `includeDeleted` (query) | - | Haal een gebruiker op aan de hand van het id (jezelf, of elke gebruiker als beheerder). |
| `PUT` | `/Users/{id}` | `put_users_by_id` | `id` (path, verplicht) | `UpdateUserRequest` | Werk een gebruiker bij via Identity (jezelf, of elke gebruiker als beheerder). Overgeslagen velden blijven ongewijzigd; e-mail, type, gekoppelde persoon en bevestigingsvlaggen zijn alleen voor beheerders. |
| `DELETE` | `/Users/{id}` | `delete_users_by_id` | `id` (path, verplicht) | - | Soft-delete en blokkeer een gebruikersaccount zodat inloggen niet meer mogelijk is (alleen beheerders). |
| `GET` | `/Users/Search/{query}` | `get_users_search_by_query` | `query` (path, verplicht), `includeDeleted` (query), `skip` (query), `take` (query) | - | Zoek gebruikers op e-mailadres, gebruikersnaam of naam (alleen beheerders). |
| `POST` | `/Users` | `post_users` | - | `CreateUserRequest` (verplicht: `email`, `firstName`, `lastName`) | Maak een nieuwe gebruiker aan via Identity (alleen beheerders). Zonder wachtwoord wordt eenmalig een sterk tijdelijk wachtwoord gegenereerd. |
| `POST` | `/Users/{id}/restore` | `post_users_by_id_restore` | `id` (path, verplicht) | - | Herstel een verwijderde gebruiker en hef de blokkade op (alleen beheerders). |
| `GET` | `/Users/me/language` | `get_users_me_language` | - | - | Haal de taalvoorkeur op van de ingelogde gebruiker. |
| `PUT` | `/Users/me/language` | `put_users_me_language` | - | `UpdateMyLanguageRequest` (verplicht: `language`) | Werk de taalvoorkeur bij van de ingelogde gebruiker. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `account-link-and-migrate`
- `api-persons`
- `api-groups`
- `api-locations`
