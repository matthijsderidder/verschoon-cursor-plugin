---
name: Verschoon - Account koppelen en migreren
description: Begeleidt (als admin) stap voor stap het aanmaken of migreren van een Verschoon-gebruikersaccount (User) en het koppelen aan een Person, UserGroups & PersonGroups en locaties (UserLocations & LocationGroups) op Staging of Production; read-only tot bevestiging.
---

# Verschoon - Account koppelen en migreren

Begeleid het stapsgewijs aanmaken of migreren van een Verschoon-gebruikersaccount (`User`) en het koppelen aan een `Person`, `UserGroups` & `PersonGroups` en locaties (`UserLocations` & `LocationGroups`) via de Verschoon MCP-connector. Antwoord in het Nederlands.

## Voorwaarden en werkwijze

- **Admin-rechten vereist:** voor deze migratie moet je al als Administrator geautoriseerd zijn op de doelomgeving.
- **Elke stap via een keuzekaart:** presenteer **voor elke stap** een interactieve keuzekaart (indien ondersteund door de client) of duidelijke genummerde keuzes: (eventueel gestapte) kaart met de mogelijke antwoorden/suggesties. Bied vrije invoer aan bij vragen waar de gebruiker ook een eigen waarde moet kunnen typen (zoals e-mailadres, naam, telefoonnummer, wachtwoord, geboortedatum, adres of aangepaste naam). Stel nooit losse tekstvragen in de chat wanneer een kaart mogelijk is.
- **Keuzekaarten voor alle invoer en bevestigingen:** gebruik bij elke vraag om invoer, een selectie, toestemming of bevestiging (en altijd vóór een schrijvende API-stap zoals `post_*`, `put_*` of `delete_*`) een interactieve keuzekaart als de client die ondersteunt, anders duidelijke genummerde keuzes.
- **Meegegeven velden overslaan:** velden die de gebruiker al direct heeft opgegeven hoef je niet opnieuw op de kaart te vragen.
- **Eerst verzamelen, dan bevestigen, dan uitvoeren:** doe tijdens stappen 1 t/m 4 **alleen read-only controles** en leg alle keuzes vast. Voer nog geen enkele schrijfactie uit totdat de gebruiker het volledige voorstel in stap 5 op de bevestigingskaart heeft goedgekeurd.
- **Niet-destructief:** verwijder geen bestaande koppelingen of gegevens zonder expliciet akkoord. Print of herhaal nooit wachtwoorden in de chat.

---

## Stap 1 — Gegevens voor `User` (account) verzamelen (kaart)

Exacte OpenAPI-velden voor `POST /Users` (`post_users`) en `PUT /Users/{id}` (`put_users_by_id`):

1. **Identiteit ophalen (kaart, als nog niet meegegeven):**
   - Toon een gestapte kaart (vrije invoer) voor ontbrekende basisvelden:
     - **`email`** (verplicht bij aanmaken; gebruik eventueel herkende suggesties of één voorbeeld/bestaand account + vrije invoer),
     - **Naam (`firstName`, optioneel `middleName`, verplicht `lastName`):** als de gebruiker één volledige naam opgeeft, splits die automatisch in `firstName`, `middleName` (tussenvoegsel, max 16 tekens) en `lastName` en laat de splitsing indien nodig bevestigen op de kaart. *(Voor sjablonen verderop geldt: `FamilyName` = `middleName` + `lastName`, of alleen `lastName`.)*
2. **Read-only controle:** zodra `email` of naam bekend is, controleer via `GET /Users/Search/{query}` (`get_users_search_by_query`, `includeDeleted: true`) of het account al bestaat.
   - Bestaat het account al, toon dan eerst een kaart met de gevonden match(es) om te kiezen tussen *Bestaand account gebruiken/bijwerken* (`PUT /Users/{id}`) of *Nieuw account aanmaken* (`POST /Users`).
3. **Overige `User`-velden (gestapte kaart voor alle nog niet meegegeven velden):**
   - **`emailConfirmed`:** `Ja, direct bevestigd (geen mail)` / `Nee, bevestigingsmail sturen`
   - **`password`:** `Laat API sterk tijdelijk wachtwoord genereren` (vrije invoer voor eigen wachtwoord; print wachtwoorden nooit in de chat)
   - **`userName`:** `Zelfde als e-mailadres ({email})` (vrije invoer voor eigen gebruikersnaam)
   - **`phoneNumber`:** `Geen telefoonnummer` (vrije invoer voor telefoonnummer; neem nooit een dummy-telefoonnummer van Staging over naar Production)
   - **`phoneNumberConfirmed`** (vragen als niet meegegeven): `Ja` / `Nee`
   - **`userType`:** `Personal` (aanbevolen) / `Business` / `NotSet`
   - *(Optioneel: `icon`, max 32 tekens — alleen vragen of invullen indien relevant.)*

*Let op (OpenAPI): `language` bestaat niet op `POST /Users` of `PUT /Users/{id}` (alleen `PUT /Users/me/language` voor de ingelogde gebruiker, en `language` op `Location`).*

---

## Stap 2 — Koppeling met `Person` bepalen (kaart)

1. **Read-only zoeken:** zoek bestaande personen via `GET /Persons/{id}` (`get_persons_by_id`), `GET /Persons/Search/{query}` (`get_persons_search_by_query`, bijv. op voor- of achternaam) en/of `GET /Persons/ByUser/{userId}` (`get_persons_by_user_by_user_id`).
2. **Keuzekaart (`Person`):**
   - Toon alle gevonden matches (naam + ID) als opties op een kaart, plus de optie **`Nieuwe Person aanmaken`** (vrije invoer om op een andere naam/ID te zoeken).
3. **Bij `Nieuwe Person aanmaken` (`POST /Persons`, `post_persons`) — gestapte kaart:**
   - **`name`** (verplicht): keuzes `"{firstName} {middleName} {lastName}"`, `"{firstName}"`, met vrije invoer.
   - **`gender`** (verplicht in OpenAPI): `Female` / `Male` / `NotSet`.
   - **`birthDay`** (`date-time`, verplicht in OpenAPI): geef eventuele bekende datum of een voorbeeldoptie met vrije invoer (formaat `JJJJ-MM-DD`).
   - Optionele rollen (meerdere keuzes mogelijk, indien niet meegegeven): `isCareGiver`, `isCared`, `isDriver`.

De gekozen of nieuw aangemaakte `Person` wordt gekoppeld via `personId` op `POST /Users` of `PUT /Users/{id}`.

---

## Stap 3 — Koppeling met `UserGroups` & `PersonGroups` en rechten bepalen (kaart)

1. **Read-only zoeken:** zoek bestaande groepen via `GET /Groups/{id}` (`get_groups_by_id`) of `GET /Groups/Search/{query}` (`get_groups_search_by_query`, bijv. op `FamilyName` of opgegeven naam).
2. **Keuzekaart (Groep):**
   - Toon gevonden groepen (naam + ID) als opties op een kaart, plus **`Nieuwe groep aanmaken`** (vrije invoer om op een andere naam/ID te zoeken).
   - Inspecteer bij een bestaande groep direct read-only `GET /Groups/{id}/users` (`get_groups_by_id_users`) en `GET /Groups/{id}/persons` (`get_groups_by_id_persons`).
3. **Bij `Nieuwe groep aanmaken` (`POST /Groups`, `post_groups`) — gestapte kaart:**
   - **`name`** (verplicht): keuze `"Fam. {FamilyName}"` met vrije invoer.
   - **`type`** (optioneel): `Personal` (aanbevolen) / `Business` / `NotSet`.
4. **Rechtenkaart (`UserGroups` & `PersonGroups`):**
   - **`UserGroups` (`PUT /Groups/{id}/users/{userId}`):** kaart met access-keuzes (`All` [aanbevolen voor eigenaar], `Manager`, `Caregiver`, `Viewer`, `Read`, `Owner`).
   - **`PersonGroups` (`PUT /Groups/{id}/persons/{personId}`):** toon bestaande `PersonGroups`-koppelingen en bied voor elke ontbrekende persoon (de eigen `Person` en eventuele gezinsleden/kinderen) een kaart met keuzes: `All (eigenaar, isOwner: true)`, `DaycareDefault (isOwner: false)`, `ReadProfile (isOwner: false)` of `Niet koppelen`. *(OpenAPI-enum: `ReadProfile` | `RecordChanges` | `ReadOwnLocationChanges` | `ReadAllChanges` | `ReadReports` | `ManageSharing` | `Owner` | `DaycareDefault` | `All`; `None` is ongeldig.)*

---

## Stap 4 — Koppeling met locaties (`UserLocations` & `LocationGroups`) en rechten bepalen (kaart)

1. **Read-only zoeken:** zoek bestaande locaties via `GET /Locations/{id}` (`get_locations_by_id`), `GET /Locations/ByZipCode` (`get_locations_by_zip_code` met `zipCode`, `number` en optioneel `addition`), `GET /Locations/Search/{query}` (`get_locations_search_by_query`) en eventueel `GET /Groups/{id}/locations` (`get_groups_by_id_locations`).
2. **Keuzekaart (Locatie):**
   - Toon gevonden locaties (naam + adres + ID) als opties op een kaart, plus **`Nieuwe locatie aanmaken`** en **`Geen locatie koppelen (overslaan)`** (vrije invoer om op postcode/huisnummer, naam of ID te zoeken).
   - Inspecteer bij een bestaande locatie read-only `GET /Locations/{id}/users` (`get_locations_by_id_users`).
3. **Bij `Nieuwe locatie aanmaken` (`POST /Locations`, `post_locations`) — gestapte kaart:**
   - Adresvelden (verplicht: **`addressStreet`**, **`addressNumber`**, **`zipCode`** [min 6 tekens], **`city`**; optioneel **`addressAddition`** — zo mogelijk eerst opzoeken via `GET /Locations/ByZipCode`).
   - **`name`** (verplicht): keuzes `"Huis van Fam. {FamilyName}"`, `"{addressStreet} {addressNumber}{addressAddition}, {city}"`, met vrije invoer.
   - **`type`** (optioneel): `Family` (aanbevolen) / `Private` / `Care` / `Business`.
4. **Rechtenkaart (`UserLocations` & `LocationGroups`):**
   - **`UserLocations` (`PUT /Locations/{id}/users/{userId}`):** kaart met access-keuzes (`All` [aanbevolen voor eigen thuislocatie], `Manager`, `Caregiver`, `Viewer`, `Read`).
   - **`LocationGroups` (`PUT /Groups/{id}/locations/{locationId}`):** kaart met keuzes: `Aan groep koppelen als eigenaar (isOwner: true)` / `Aan groep koppelen zonder eigenaarschap (isOwner: false)` / `Niet aan groep koppelen`.

---

## Stap 5 — Voorstel / verslag tonen en bevestiging vragen (kaart)

Voordat je ook maar één schrijfactie uitvoert:
- Stuur eerst een overzichtelijk **voorstelverslag** in het Nederlands in de chat met:
  - de omgeving van de actieve Verschoon MCP-server (Staging of Production, indien bekend; elke MCP-server is aan één omgeving gekoppeld),
  - **Stap 1 (`User`):** nieuw aanmaken of bestaand bijwerken, met alle verzamelde OpenAPI-velden (vermeld bij `password` alleen *opgegeven* of *wordt door de API gegenereerd*, nooit het wachtwoord zelf),
  - **Stap 2 (`Person`):** bestaande `Person` (naam + ID) of nieuw aan te maken `Person` (`name`, `birthDay`, `gender`, optionele velden),
  - **Stap 3 (`UserGroups` & `PersonGroups`):** bestaande of nieuw aan te maken groep, plus alle geplande gebruikers- en persoonskoppelingen en hun exacte access-enums / `isOwner`,
  - **Stap 4 (`UserLocations` & `LocationGroups`):** bestaande of nieuw aan te maken locatie (incl. adresvelden), `UserLocations`-access en `LocationGroups` (`isOwner`), of *overslaan*.
- Toon direct daarna een bevestigingskaart (interactieve keuzekaart of genummerde keuzes) met:
  - **`Uitvoeren`**
  - **`Aanpassen`** (vrije invoer)
  - **`Annuleren`**
- Voer bij *Aanpassen* eerst de gevraagde wijzigingen door in het voorstel en toon opnieuw de bevestigingskaart; stop bij *Annuleren*.

---

## Stap 6 — Uitvoeren (pas na bevestiging)

Voer de goedgekeurde stappen in volgorde uit:
1. Maak indien nodig de `Person` aan via `POST /Persons` (`post_persons`).
2. Maak de `User` aan via `POST /Users` (`post_users`, met `personId`) of werk het bestaande account bij via `PUT /Users/{id}` (`put_users_by_id`).
3. Maak indien nodig de groep aan via `POST /Groups` (`post_groups`), koppel de `User` via `PUT /Groups/{id}/users/{userId}` (`put_groups_by_id_users_by_user_id`) en koppel ontbrekende personen via `PUT /Groups/{id}/persons/{personId}` (`put_groups_by_id_persons_by_person_id`).
4. Maak indien nodig de locatie aan via `POST /Locations` (`post_locations`), koppel de `User` via `PUT /Locations/{id}/users/{userId}` (`put_locations_by_id_users_by_user_id`) en koppel indien gewenst de groep via `PUT /Groups/{id}/locations/{locationId}` (`put_groups_by_id_locations_by_location_id`).

---

## Stap 7 — Verifiëren en rapporteren

- Controleer achteraf read-only via `GET /Groups/{id}/users`, `GET /Groups/{id}/persons`, `GET /Persons/ByUser/{userId}` en (indien gekoppeld) `GET /Locations/{id}/users` en `GET /Groups/{id}/locations`.
- Sluit af met een kort Nederlands eindverslag van de uitgevoerde acties, ID's, rechten en het resultaat van de eindcontrole.