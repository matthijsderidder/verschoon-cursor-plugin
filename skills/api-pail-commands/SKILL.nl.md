---
name: "Verschoon API - Emmercommando's"
description: "Werk met Verschoon Emmercommando's (PailCommandsController, 22 endpoints) via de Verschoon MCP-server: Commando's voor slimme emmers. De emmer wordt aangeduid met zijn apparaat-id in de route. Een commando wordt asynchroon verstuurd: de API bevestigt dat het is verzonden, en de emmer meldt het resultaat apart. Voor deze endpoints is de scope api.commands nodig."
---

# Verschoon API - Emmercommando's

Commando's voor slimme emmers. De emmer wordt aangeduid met zijn apparaat-id in de route. Een commando wordt asynchroon verstuurd: de API bevestigt dat het is verzonden, en de emmer meldt het resultaat apart. Voor deze endpoints is de scope api.commands nodig.

- **Controller:** `PailCommandsController`
- **Basisroute:** `/PailCommands`
- **Scopes & autorisatie:** `api.write` (`POST`/`PUT`), `api.commands`. Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.
- **A2UI:** MCP-toolresultaten kunnen naast `content` en `structuredContent` een A2UI 1.0-weergave bevatten in `_meta["org.a2ui/ui"]`. Catalogus: [domeincatalogus](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Gebruik `content` of `structuredContent` voor de gegevens.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `POST` | `/PailCommands/{pailId}` | `pail_commands_post` | `pailId` (path, verplicht), `command` (query) | `object` | Stuur een willekeurig commando met optionele argumenten naar een emmer (vereist commandorechten). |
| `POST` | `/PailCommands/{pailId}/GetBeacon` | `pail_commands_post_get_beacon_command` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn beacon-status te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetConfig` | `pail_commands_post_get_config_command` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn configuratie te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetCounters` | `pail_commands_post_get_counters_command` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn tellers te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetLog` | `pail_commands_post_get_log_command` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn log te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetStatus` | `pail_commands_post_get_status_command` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn actuele status te rapporteren. |
| `POST` | `/PailCommands/{pailId}/RebootModule` | `pail_commands_post_reboot_module_command` | `pailId` (path, verplicht) | - | Herstart de module van de emmer. |
| `POST` | `/PailCommands/{pailId}/ResetCounters` | `pail_commands_post_reset_counters_command` | `pailId` (path, verplicht) | - | Reset de tellers van de emmer. |
| `POST` | `/PailCommands/{pailId}/ResetConfig` | `pail_commands_post_reset_config_command` | `pailId` (path, verplicht) | - | Zet de configuratie van de emmer terug naar de standaardwaarden. |
| `POST` | `/PailCommands/{pailId}/ResetLog` | `pail_commands_post_reset_log_command` | `pailId` (path, verplicht) | - | Wis de log van de emmer. |
| `POST` | `/PailCommands/{pailId}/ShowConfig` | `pail_commands_post_show_config_command` | `pailId` (path, verplicht) | - | Toon de configuratie op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/HideConfig` | `pail_commands_post_hide_config_command` | `pailId` (path, verplicht) | - | Verberg de configuratie op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/ShowPortal` | `pail_commands_post_show_portal_command` | `pailId` (path, verplicht) | - | Toon het portaal op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/HidePortal` | `pail_commands_post_hide_portal_command` | `pailId` (path, verplicht) | - | Verberg het portaal op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/SetCurrentCount` | `pail_commands_post_set_current_count_command` | `pailId` (path, verplicht), `val` (query) | - | Stel de huidige luierteller van de emmer in. |
| `POST` | `/PailCommands/{pailId}/SetWarningCount` | `pail_commands_post_set_warning_count_command` | `pailId` (path, verplicht), `val` (query) | - | Stel de waarschuwingsdrempel (bijna vol) van de emmer in. |
| `POST` | `/PailCommands/{pailId}/SetMaximumCount` | `pail_commands_post_set_maximum_count_command` | `pailId` (path, verplicht), `val` (query) | - | Stel de maximumdrempel (vol) van de emmer in. |
| `POST` | `/PailCommands/{pailId}/LedColor` | `pail_commands_post_led_color_command` | `pailId` (path, verplicht), `red` (query), `green` (query), `blue` (query) | - | Stel de LED van de emmer in op een kleur. |
| `POST` | `/PailCommands/{pailId}/LedFade` | `pail_commands_post_led_fade_command` | `pailId` (path, verplicht), `red` (query), `green` (query), `blue` (query), `duration` (query) | - | Laat de LED van de emmer vloeiend overgaan naar een kleur. |
| `POST` | `/PailCommands/{pailId}/LedGlow` | `pail_commands_post_led_glow_command` | `pailId` (path, verplicht), `red` (query), `green` (query), `blue` (query), `duration` (query), `hold` (query) | - | Laat de LED van de emmer gloeien in een kleur. |
| `POST` | `/PailCommands/{pailId}/LedWarning` | `pail_commands_post_led_warning_command` | `pailId` (path, verplicht) | - | Toon het waarschuwingspatroon op de LED van de emmer. |
| `POST` | `/PailCommands/{pailId}/LedRainbow` | `pail_commands_post_led_rainbow_command` | `pailId` (path, verplicht), `amount` (query) | - | Toon het regenboogpatroon op de LED van de emmer. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-pail-broadcasts`
- `api-pail-events`
