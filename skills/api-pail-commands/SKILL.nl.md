---
name: "Verschoon API - Emmercommando's"
description: "Werk met Verschoon Emmercommando's (PailCommandsController, 22 endpoints) via de Verschoon MCP-server: Commando's voor slimme emmers. De emmer wordt aangeduid met zijn apparaat-id in de route. Een commando wordt asynchroon verstuurd: de API bevestigt dat het is verzonden, en de emmer meldt het resultaat apart. Voor deze endpoints is de scope api.commands nodig."
---

# Verschoon API - Emmercommando's

Commando's voor slimme emmers. De emmer wordt aangeduid met zijn apparaat-id in de route. Een commando wordt asynchroon verstuurd: de API bevestigt dat het is verzonden, en de emmer meldt het resultaat apart. Voor deze endpoints is de scope api.commands nodig.

- **Controller:** `PailCommandsController`
- **Basisroute:** `/PailCommands`
- **Scopes & autorisatie:** `api.write` (`POST`/`PUT`), `api.commands`. Toegang wordt per record gecontroleerd op basis van je account, rollen en koppelingen met groepen, locaties, emmers en personen; beheerders (Administrators) hebben volledige toegang.

## Endpoints

| Methode | Route | MCP-tool | Parameters | Request-body | Beschrijving |
|---|---|---|---|---|---|
| `POST` | `/PailCommands/{pailId}` | `post_pail_commands_by_pail_id` | `pailId` (path, verplicht), `command` (query) | `object` | Stuur een willekeurig commando met optionele argumenten naar een emmer (vereist commandorechten). |
| `POST` | `/PailCommands/{pailId}/GetBeacon` | `post_pail_commands_by_pail_id_get_beacon` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn beacon-status te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetConfig` | `post_pail_commands_by_pail_id_get_config` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn configuratie te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetCounters` | `post_pail_commands_by_pail_id_get_counters` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn tellers te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetLog` | `post_pail_commands_by_pail_id_get_log` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn log te rapporteren. |
| `POST` | `/PailCommands/{pailId}/GetStatus` | `post_pail_commands_by_pail_id_get_status` | `pailId` (path, verplicht) | - | Vraag de emmer om zijn actuele status te rapporteren. |
| `POST` | `/PailCommands/{pailId}/RebootModule` | `post_pail_commands_by_pail_id_reboot_module` | `pailId` (path, verplicht) | - | Herstart de module van de emmer. |
| `POST` | `/PailCommands/{pailId}/ResetCounters` | `post_pail_commands_by_pail_id_reset_counters` | `pailId` (path, verplicht) | - | Reset de tellers van de emmer. |
| `POST` | `/PailCommands/{pailId}/ResetConfig` | `post_pail_commands_by_pail_id_reset_config` | `pailId` (path, verplicht) | - | Zet de configuratie van de emmer terug naar de standaardwaarden. |
| `POST` | `/PailCommands/{pailId}/ResetLog` | `post_pail_commands_by_pail_id_reset_log` | `pailId` (path, verplicht) | - | Wis de log van de emmer. |
| `POST` | `/PailCommands/{pailId}/ShowConfig` | `post_pail_commands_by_pail_id_show_config` | `pailId` (path, verplicht) | - | Toon de configuratie op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/HideConfig` | `post_pail_commands_by_pail_id_hide_config` | `pailId` (path, verplicht) | - | Verberg de configuratie op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/ShowPortal` | `post_pail_commands_by_pail_id_show_portal` | `pailId` (path, verplicht) | - | Toon het portaal op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/HidePortal` | `post_pail_commands_by_pail_id_hide_portal` | `pailId` (path, verplicht) | - | Verberg het portaal op het scherm van de emmer. |
| `POST` | `/PailCommands/{pailId}/SetCurrentCount` | `post_pail_commands_by_pail_id_set_current_count` | `pailId` (path, verplicht), `val` (query) | - | Stel de huidige luierteller van de emmer in. |
| `POST` | `/PailCommands/{pailId}/SetWarningCount` | `post_pail_commands_by_pail_id_set_warning_count` | `pailId` (path, verplicht), `val` (query) | - | Stel de waarschuwingsdrempel (bijna vol) van de emmer in. |
| `POST` | `/PailCommands/{pailId}/SetMaximumCount` | `post_pail_commands_by_pail_id_set_maximum_count` | `pailId` (path, verplicht), `val` (query) | - | Stel de maximumdrempel (vol) van de emmer in. |
| `POST` | `/PailCommands/{pailId}/LedColor` | `post_pail_commands_by_pail_id_led_color` | `pailId` (path, verplicht), `red` (query), `green` (query), `blue` (query) | - | Stel de LED van de emmer in op een kleur. |
| `POST` | `/PailCommands/{pailId}/LedFade` | `post_pail_commands_by_pail_id_led_fade` | `pailId` (path, verplicht), `red` (query), `green` (query), `blue` (query), `duration` (query) | - | Laat de LED van de emmer vloeiend overgaan naar een kleur. |
| `POST` | `/PailCommands/{pailId}/LedGlow` | `post_pail_commands_by_pail_id_led_glow` | `pailId` (path, verplicht), `red` (query), `green` (query), `blue` (query), `duration` (query), `hold` (query) | - | Laat de LED van de emmer gloeien in een kleur. |
| `POST` | `/PailCommands/{pailId}/LedWarning` | `post_pail_commands_by_pail_id_led_warning` | `pailId` (path, verplicht) | - | Toon het waarschuwingspatroon op de LED van de emmer. |
| `POST` | `/PailCommands/{pailId}/LedRainbow` | `post_pail_commands_by_pail_id_led_rainbow` | `pailId` (path, verplicht), `amount` (query) | - | Toon het regenboogpatroon op de LED van de emmer. |

## Gebruik en veiligheidsregels

- **Eerst lezen:** `GET`-endpoints mag je direct aanroepen om gegevens op te halen en te controleren.
- **Interactieve keuzes:** presenteer een interactieve keuzekaart (indien ondersteund door de client, anders duidelijke genummerde keuzes) wanneer de gebruiker records, opties of ontbrekende waarden moet kiezen.
- **Bevestigen vóór wijzigingen:** vat vóór elke `POST`-, `PUT`-, `PATCH`- of `DELETE`-aanroep de geplande wijziging samen (doelresource, belangrijkste velden en impact) en vraag om expliciete bevestiging van de gebruiker.
- **Privacy:** print of herhaal nooit wachtwoorden, tokens of secrets in de chat.

## Gerelateerde skills

- `api-pails`
- `api-pail-broadcasts`
- `api-pail-events`
