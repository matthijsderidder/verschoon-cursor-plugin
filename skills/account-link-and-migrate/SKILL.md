---
name: Verschoon - Link and Migrate Account
description: Guides an admin step by step through creating or migrating a Verschoon user account (User) and linking it to a Person, UserGroups & PersonGroups and locations (UserLocations & LocationGroups); read-only until the user confirms.
---

# Verschoon - Link and Migrate Account

Guide the step-by-step creation or migration of a Verschoon user account (`User`) and link it to a `Person`, `UserGroups` & `PersonGroups`, and locations (`UserLocations` & `LocationGroups`) through the Verschoon MCP server. Reply in the user's language.

## Requirements and approach

- **Admin rights required:** you must already be authorized as Administrator on the environment of the active Verschoon MCP server.
- **Choice cards for all input and confirmations:** for every step, and whenever you ask for input, a selection, a permission or a confirmation (and always before an API write step such as `post_*`, `put_*` or `delete_*`), present an interactive choice card (if the client supports it) with the possible answers/suggestions, otherwise clear numbered options. Allow free-text input where the user may need to type their own value (such as email address, name, phone number, password, birth date, address or a custom name). Never ask loose text questions in the chat when a card is possible.
- **Skip provided fields:** fields the user has already provided do not need to be asked again.
- **Collect first, then confirm, then execute:** during steps 1 to 4 perform **read-only checks only** and record all choices. Do not perform any write action until the user has approved the complete proposal on the confirmation card in step 5.
- **Non-destructive:** never remove existing links or data without explicit approval. Never print or repeat passwords in the chat.

---

## Step 1 — Collect the `User` (account) details (card)

Exact OpenAPI fields for `POST /Users` (`post_users`) and `PUT /Users/{id}` (`put_users_by_id`):

1. **Identity (card, if not provided yet):**
   - Show a stepped card (free-text input) for the missing basic fields:
     - **`email`** (required when creating; offer recognized suggestions or an example/existing account plus free-text input),
     - **Name (`firstName`, optional `middleName`, required `lastName`):** if the user gives one full name, split it automatically into `firstName`, `middleName` (Dutch name prefix such as "van" or "de", max 16 characters) and `lastName`, and let the split be confirmed on the card if needed. *(For the templates below: `FamilyName` = `middleName` + `lastName`, or just `lastName`.)*
2. **Read-only check:** as soon as `email` or the name is known, check via `GET /Users/Search/{query}` (`get_users_search_by_query`, `includeDeleted: true`) whether the account already exists.
   - If it exists, first show a card with the match(es) to choose between *Use/update existing account* (`PUT /Users/{id}`) and *Create new account* (`POST /Users`).
3. **Other `User` fields (stepped card for every field not provided yet):**
   - **`emailConfirmed`:** `Yes, confirmed directly (no email)` / `No, send confirmation email`
   - **`password`:** `Let the API generate a strong temporary password` (free-text input for a custom password; never print passwords in the chat)
   - **`userName`:** `Same as email address ({email})` (free-text input for a custom user name)
   - **`phoneNumber`:** `No phone number` (free-text input for a phone number; never copy a dummy phone number from Staging to Production)
   - **`phoneNumberConfirmed`** (ask if not provided): `Yes` / `No`
   - **`userType`:** `Personal` (recommended) / `Business` / `NotSet`
   - *(Optional: `icon`, max 32 characters — only ask or fill in when relevant.)*

*Note (OpenAPI): `language` does not exist on `POST /Users` or `PUT /Users/{id}` (only `PUT /Users/me/language` for the signed-in user, and `language` on `Location`).*

---

## Step 2 — Determine the `Person` link (card)

1. **Read-only search:** find existing persons via `GET /Persons/{id}` (`get_persons_by_id`), `GET /Persons/Search/{query}` (`get_persons_search_by_query`, e.g. by first or last name) and/or `GET /Persons/ByUser/{userId}` (`get_persons_by_user_by_user_id`).
2. **Choice card (`Person`):** show all matches (name + ID) as options, plus **`Create new Person`** (free-text input to search by another name/ID).
3. **On `Create new Person` (`POST /Persons`, `post_persons`) — stepped card:**
   - **`name`** (required): choices `"{firstName} {middleName} {lastName}"`, `"{firstName}"`, with free-text input.
   - **`gender`** (required in OpenAPI): `Female` / `Male` / `NotSet`.
   - **`birthDay`** (`date-time`, required in OpenAPI): offer a known date or an example option with free-text input (format `YYYY-MM-DD`).
   - Optional roles (multiple choices allowed, if not provided): `isCareGiver`, `isCared`, `isDriver`.

The chosen or newly created `Person` is linked via `personId` on `POST /Users` or `PUT /Users/{id}`.

---

## Step 3 — Determine the `UserGroups` & `PersonGroups` links and rights (card)

1. **Read-only search:** find existing groups via `GET /Groups/{id}` (`get_groups_by_id`) or `GET /Groups/Search/{query}` (`get_groups_search_by_query`, e.g. by `FamilyName` or a given name).
2. **Choice card (Group):**
   - Show found groups (name + ID) as options, plus **`Create new group`** (free-text input to search by another name/ID).
   - For an existing group, inspect read-only `GET /Groups/{id}/users` (`get_groups_by_id_users`) and `GET /Groups/{id}/persons` (`get_groups_by_id_persons`).
3. **On `Create new group` (`POST /Groups`, `post_groups`) — stepped card:**
   - **`name`** (required): choice `"Fam. {FamilyName}"` (Dutch for "Family {FamilyName}") with free-text input.
   - **`type`** (optional): `Personal` (recommended) / `Business` / `NotSet`.
4. **Rights card (`UserGroups` & `PersonGroups`):**
   - **`UserGroups` (`PUT /Groups/{id}/users/{userId}`):** card with access choices (`All` [recommended for the owner], `Manager`, `Caregiver`, `Viewer`, `Read`, `Owner`).
   - **`PersonGroups` (`PUT /Groups/{id}/persons/{personId}`):** show the existing `PersonGroups` links and, for every missing person (the user's own `Person` and any family members/children), a card with: `All (owner, isOwner: true)`, `DaycareDefault (isOwner: false)`, `ReadProfile (isOwner: false)` or `Do not link`. *(OpenAPI enum: `ReadProfile` | `RecordChanges` | `ReadOwnLocationChanges` | `ReadAllChanges` | `ReadReports` | `ManageSharing` | `Owner` | `DaycareDefault` | `All`; `None` is invalid.)*
   - **Existing `PersonGroups` links (especially family members/children):** also check the existing links, not only missing ones. For every relevant person (the user's own `Person` and any family members/children), check read-only whether that person has any owning group at all (a `PersonGroups` link with `isOwner: true` or the `Owner` flag in `access`, in this or any other group; e.g. via `GET /Persons/{id}` or the groups of the person). If an existing link to the chosen group has `isOwner: false` (e.g. `DaycareDefault`) and the person has no owning group yet, explicitly flag this on the card and propose upgrading that existing link via `PUT /Groups/{id}/persons/{personId}` to `All (owner, isOwner: true)` (choices: `Upgrade to All (owner, isOwner: true)` [recommended] / `Keep current access`). If the person already has an owning group, keep the existing link unchanged so ownership is not taken from another group.

---

## Step 4 — Determine the location links (`UserLocations` & `LocationGroups`) and rights (card)

1. **Read-only search:** find existing locations via `GET /Locations/{id}` (`get_locations_by_id`), `GET /Locations/ByZipCode` (`get_locations_by_zip_code` with `zipCode`, `number` and optional `addition`), `GET /Locations/Search/{query}` (`get_locations_search_by_query`) and optionally `GET /Groups/{id}/locations` (`get_groups_by_id_locations`).
2. **Choice card (Location):**
   - Show found locations (name + address + ID) as options, plus **`Create new location`** and **`Do not link a location (skip)`** (free-text input to search by zip code/house number, name or ID).
   - For an existing location, inspect read-only `GET /Locations/{id}/users` (`get_locations_by_id_users`).
3. **On `Create new location` (`POST /Locations`, `post_locations`) — stepped card:**
   - Address fields (required: **`addressStreet`**, **`addressNumber`**, **`zipCode`** [min 6 characters], **`city`**; optional **`addressAddition`** — look them up first via `GET /Locations/ByZipCode` where possible).
   - **`name`** (required): choices `"Huis van Fam. {FamilyName}"` (Dutch for "Home of the {FamilyName} family"), `"{addressStreet} {addressNumber}{addressAddition}, {city}"`, with free-text input.
   - **`type`** (optional): `Family` (recommended) / `Private` / `Care` / `Business`.
4. **Rights card (`UserLocations` & `LocationGroups`):**
   - **`UserLocations` (`PUT /Locations/{id}/users/{userId}`):** card with access choices (`All` [recommended for the own home location], `Manager`, `Caregiver`, `Viewer`, `Read`).
   - **`LocationGroups` (`PUT /Groups/{id}/locations/{locationId}`):** card with: `Link to group as owner (isOwner: true)` / `Link to group without ownership (isOwner: false)` / `Do not link to group`.

---

## Step 5 — Show the proposal and ask for confirmation (card)

Before performing any write action:
- First send a clear **proposal summary** in the chat with:
  - the environment of the active Verschoon MCP server (Staging or Production, if known; every MCP server is bound to one environment),
  - **Step 1 (`User`):** create new or update existing, with all collected OpenAPI fields (for `password` only state *provided* or *generated by the API*, never the password itself),
  - **Step 2 (`Person`):** existing `Person` (name + ID) or new `Person` to create (`name`, `birthDay`, `gender`, optional fields),
  - **Step 3 (`UserGroups` & `PersonGroups`):** existing or new group, plus all planned user and person links with their exact access enums / `isOwner`,
  - **Step 4 (`UserLocations` & `LocationGroups`):** existing or new location (incl. address fields), `UserLocations` access and `LocationGroups` (`isOwner`), or *skip*.
- Directly after that, show a confirmation card with:
  - **`Execute`**
  - **`Adjust`** (free-text input)
  - **`Cancel`**
- On *Adjust*, apply the requested changes to the proposal and show the confirmation card again; stop on *Cancel*.

---

## Step 6 — Execute (only after confirmation)

Execute the approved steps in order:
1. Create the `Person` if needed via `POST /Persons` (`post_persons`).
2. Create the `User` via `POST /Users` (`post_users`, with `personId`) or update the existing account via `PUT /Users/{id}` (`put_users_by_id`).
3. Create the group if needed via `POST /Groups` (`post_groups`), link the `User` via `PUT /Groups/{id}/users/{userId}` (`put_groups_by_id_users_by_user_id`) and link missing persons via `PUT /Groups/{id}/persons/{personId}` (`put_groups_by_id_persons_by_person_id`); also update or upgrade the approved existing `PersonGroups` links via the same `PUT /Groups/{id}/persons/{personId}` (e.g. to `All (owner, isOwner: true)`).
4. Create the location if needed via `POST /Locations` (`post_locations`), link the `User` via `PUT /Locations/{id}/users/{userId}` (`put_locations_by_id_users_by_user_id`) and, if requested, link the group via `PUT /Groups/{id}/locations/{locationId}` (`put_groups_by_id_locations_by_location_id`).

---

## Step 7 — Verify and report

- Verify read-only afterwards via `GET /Groups/{id}/users`, `GET /Groups/{id}/persons`, `GET /Persons/ByUser/{userId}` and (if linked) `GET /Locations/{id}/users` and `GET /Groups/{id}/locations`.
- Finish with a short final report (in the user's language) of the actions performed, IDs, rights and the result of the final check.
