# Verschoon plugin for Cursor

## What is Verschoon?

Verschoon is a platform that helps manage diaper use, collection and recycling. The Verschoon apps for phone, watch and Windows use it. Through Verschoon you work with groups, locations, pails, people, diaper changes, notifications and more. Access is checked for every record: you only see and change the data you have been given access to.

This plugin connects Cursor to the [Verschoon](https://verschoon.nl) platform through the official Verschoon MCP server at `https://mcp.verschoon.nl/mcp`.

## Usage
1. Install the **Verschoon** plugin from the Cursor Marketplace.
2. When Cursor first connects, sign in with your Verschoon account (OAuth). No API key or token is needed.
3. Ask the agent to work with your Verschoon data; it will use the Verschoon tools.

## Configuration
`mcp.json` registers the remote server:

```json
{ "mcpServers": { "verschoon": { "url": "https://mcp.verschoon.nl/mcp" } } }
```

No secrets are stored in this repository.

## Changes in v1.6.0

- Synchronized the API skills with the current OpenAPI document. MCP tool names now follow the stable API operation IDs, for example `locations_create` for creating a location.
- Documented the A2UI 1.0 output that MCP tool results may include in `_meta["org.a2ui/ui"]`. The domain catalog is available at [https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json).
- Documented compact postcodes (for example `1234AB`): the API and MCP return them as stored.
- Documented new join, pickup and contact requests, which visitors may submit without signing in; this plugin still uses the signed-in MCP account.

## Support
https://verschoon.nl

## Skills

Each skill has an English `SKILL.md` and a Dutch translation in `SKILL.nl.md`. The plugin contains 56 skills: 2 workflow skills and 54 API skills.

### Workflow skills

- **Verschoon - Link and Migrate Account** (`skills/account-link-and-migrate`): guided, admin-only workflow to create or migrate a Verschoon user account and link it to a person, groups and locations. Read-only until you confirm the proposal.
- **Verschoon - SmartPail simulator** (`skills/smartpail-simulator`): simulate virtual SmartPails with the `smartpail_*` tools of the Verschoon MCP server, in the environment of the MCP connector: create, power and connect a pail, throw in diapers, move the handle and lid, empty the bag, start the Device Flow authentication, and follow events or webhooks.

### API skills (54 skills for 55 controllers of Verschoon.Api)

| Skill | Controller | Endpoints | Description |
|---|---|---|---|
| **Verschoon API - Absences** (`skills/api-absences`) | `AbsencesController` | 8 | Absences recorded for a location. |
| **Verschoon API - Address cache** (`skills/api-location-cache`) | `LocationCacheController` | 9 | Cached addresses (zip code, house number and street), used to look up addresses quickly. |
| **Verschoon API - Announcements** (`skills/api-announcements`) | `AnouncementsController` | 7 | Announcements shown to users. The route keeps the original spelling, Anouncements. |
| **Verschoon API - Bag changes** (`skills/api-bag-changes`) | `BagChangesController` | 7 | Records of bags that were replaced in a pail. |
| **Verschoon API - Bag requests** (`skills/api-bag-requests`) | `BagRequestsController` | 7 | Requests for new bags. |
| **Verschoon API - Calendar** (`skills/api-calendar`) | `CalendarController` | 1 | Public holidays, school holidays and local holidays for the agenda. |
| **Verschoon API - Chat attachments** (`skills/api-chat-attachments`) | `ChatAttachmentsController` | 7 | Files attached to chat messages. |
| **Verschoon API - Chat conversations** (`skills/api-chat-threads`) | `ChatThreadsController` | 7 | Chat conversations (threads) and their topic. |
| **Verschoon API - Chat messages** (`skills/api-chat-messages`) | `ChatMessagesController` | 7 | The messages in chat conversations. |
| **Verschoon API - Chat participants** (`skills/api-chat-participants`) | `ChatParticipantsController` | 7 | The people taking part in chat conversations. |
| **Verschoon API - Collection areas** (`skills/api-collection-areas`) | `CollectionAreasController` | 7 | The areas in which bags are collected. |
| **Verschoon API - Contact requests** (`skills/api-contact-requests`) | `ContactRequestsController` | 7 | Requests sent through the contact form. |
| **Verschoon API - Barcodes and diaper barcodes** (`skills/api-diaper-barcodes`) | `BarcodesController`, `DiaperBarcodesController` | 10 + 6 | Barcodes (EAN/GTIN) of products, product lookups by barcode or name with external providers, and the links of barcodes to diapers (for example per pack size or country). |
| **Verschoon API - Diaper brands** (`skills/api-diaper-brands`) | `DiaperBrandsController` | 7 | The brands of diapers. |
| **Verschoon API - Diaper changes** (`skills/api-diaper-changes`) | `DiaperChangesController` | 10 | Registered diaper changes, including their details. |
| **Verschoon API - Diaper series** (`skills/api-diaper-series`) | `DiaperSeriesController` | 8 | Diaper series, each belonging to a diaper brand and grouping the diapers (sizes) of that series. |
| **Verschoon API - Diapers** (`skills/api-diapers`) | `DiapersController` | 8 | Diapers, each belonging to a diaper brand. |
| **Verschoon API - Feature fields** (`skills/api-feature-fields`) | `FeatureFieldsController` | 7 | Feature fields: the shared questions (fields) used across feature forms. |
| **Verschoon API - Features** (`skills/api-features`) | `FeaturesController` | 8 | Features that a license can enable. |
| **Verschoon API - Groups** (`skills/api-groups`) | `GroupsController` | 19 | Groups such as families, organisations and daycares, together with their members. |
| **Verschoon API - Join requests** (`skills/api-join-requests`) | `JoinRequestsController` | 7 | Requests to join. |
| **Verschoon API - Leads** (`skills/api-leads`) | `LeadsController` | 6 | Leads: visits to the public website with their source and campaign information. |
| **Verschoon API - Licenses** (`skills/api-licenses`) | `LicensesController` | 16 | Licenses of groups; a license determines which features are available. |
| **Verschoon API - Locations** (`skills/api-locations`) | `LocationsController` | 15 | Locations, for example of a daycare or a family, and the users who have access to them. |
| **Verschoon API - Message templates** (`skills/api-message-templates`) | `MessageTemplatesController` | 7 | Templates used for messages. |
| **Verschoon API - Move requests** (`skills/api-move-requests`) | `MoveRequestsController` | 7 | Requests to move a location to a new address. |
| **Verschoon API - Notifications** (`skills/api-notifications`) | `NotificationsController` | 4 | The notifications of the signed-in user. |
| **Verschoon API - Orders** (`skills/api-orders`) | `OrdersController` | 6 | Orders. |
| **Verschoon API - Pail broadcasts** (`skills/api-pail-broadcasts`) | `PailBroadcastsController` | 5 | Send a command to multiple smart pails at once (by pail list, location, group, or all registered pails) and inspect per-pail broadcast delivery status. |
| **Verschoon API - Pail commands** (`skills/api-pail-commands`) | `PailCommandsController` | 22 | Commands for smart pails. The pail is identified by its device id in the route. A command is sent asynchronously: the API confirms that it was sent, and the pail reports the result separately. These endpoints require the api.commands scope. |
| **Verschoon API - Pail events** (`skills/api-pail-events`) | `PailEventsController` | 7 | Events reported by or recorded for pails. |
| **Verschoon API - Pail notification preferences** (`skills/api-pail-notification-preferences`) | `PailNotificationPreferencesController` | 3 | Which notifications the signed-in user wants to receive for a particular pail, and what should happen when the lid changes. |
| **Verschoon API - Pail requests** (`skills/api-pail-requests`) | `PailRequestsController` | 6 | Requests for a new pail or to swap an existing pail at a location. |
| **Verschoon API - Pairing requests** (`skills/api-pairing-requests`) | `PairingRequestsController` | 9 | Mutual-consent pairing with a QR code or pairing code to share persons, groups, locations or pails, including access expiry, extension and revocation. |
| **Verschoon API - Pails** (`skills/api-pails`) | `PailsController` | 15 | Diaper pails, including smart pails, and the users who have access to them. |
| **Verschoon API - People** (`skills/api-persons`) | `PersonsController` | 8 | People, such as children, caregivers and drivers. |
| **Verschoon API - Person diapers** (`skills/api-person-diapers`) | `PersonDiapersController` | 7 | Diapers assigned to a person, from the catalog or as a custom entry. |
| **Verschoon API - Person goals** (`skills/api-person-goals`) | `PersonGoalsController` | 9 | Goals of a person, for example for potty training, with completion and rewards. |
| **Verschoon API - Pickup overrides** (`skills/api-pickup-overrides`) | `PickupOverridesController` | 7 | The pickup choice of a location for one day (skip or come). |
| **Verschoon API - Pick-up requests** (`skills/api-pickup-requests`) | `PickupRequestsController` | 7 | Requests to have bags picked up. |
| **Verschoon API - Product groups** (`skills/api-product-groups`) | `ProductGroupsController` | 7 | Groups of products. |
| **Verschoon API - Products** (`skills/api-products`) | `ProductsController` | 8 | Products, each belonging to a product group. |
| **Verschoon API - Projects** (`skills/api-projects`) | `ProjectsController` | 10 | Projects. |
| **Verschoon API - Reports** (`skills/api-reports`) | `ReportsController` | 7 | Reports about persons, pails and locations (for example changes per person, progress, the potty training poster, the bedwetting chart, changes per pail, pail maintenance and the location overview), as data, as a PDF or CSV file, or by email. |
| **Verschoon API - Routes** (`skills/api-routes`) | `RoutesController` | 13 | Routes used for collecting bags. |
| **Verschoon API - Share invitations** (`skills/api-share-invitations`) | `ShareInvitationsController` | 6 | Sharing with mutual consent. Instead of adding someone directly, the owner sends an invitation to share a group, location, pail, person or chat conversation, and the invited user accepts or declines it. |
| **Verschoon API - Slugs** (`skills/api-slugs`) | `SlugsController` | 7 | Slugs: short, readable names used in URLs. |
| **Verschoon API - Stock parts** (`skills/api-stock-parts`) | `StockPartsController` | 7 | Parts kept in stock. |
| **Verschoon API - Survey details** (`skills/api-survey-details`) | `SurveyDetailsController` | 6 | The individual answers that belong to a survey result. |
| **Verschoon API - Survey results** (`skills/api-survey-results`) | `SurveyResultsController` | 6 | Results of surveys. |
| **Verschoon API - Sync** (`skills/api-sync`) | `SyncController` | 1 | Fetch non-expired synchronization events for the signed-in user after a given sequence id. |
| **Verschoon API - Trips** (`skills/api-trips`) | `TripsController` | 20 | Collection trips: planning, starting, finishing, cancelling, and managing trip stops. |
| **Verschoon API - Users** (`skills/api-users`) | `UsersController` | 10 | Verschoon user accounts: inspect your own profile and language preference, and (as Administrator) search, create, update, soft-delete, and restore user accounts. |
| **Verschoon API - Vehicles** (`skills/api-vehicles`) | `VehiclesController` | 7 | Vehicles used for collecting bags. |
