---
name: Verschoon API - Pail commands
description: "Work with Verschoon Pail commands (PailCommandsController, 22 endpoints) via the Verschoon MCP server: Commands for smart pails. The pail is identified by its device id in the route. A command is sent asynchronously: the API confirms that it was sent, and the pail reports the result separately. These endpoints require the api.commands scope."
---

# Verschoon API - Pail commands

Commands for smart pails. The pail is identified by its device id in the route. A command is sent asynchronously: the API confirms that it was sent, and the pail reports the result separately. These endpoints require the api.commands scope.

- **Controller:** `PailCommandsController`
- **Base route:** `/PailCommands`
- **Scopes & authorization:** `api.write` (`POST`/`PUT`), `api.commands`. Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.
- **A2UI:** MCP tool results may include an A2UI 1.0 representation in `_meta["org.a2ui/ui"]`, in addition to `content` and `structuredContent`. Catalog: [domain catalog](https://mcp.verschoon.nl/a2ui/catalog/domain/v1.json) (Staging: https://mcp.verschoon-test.nl/a2ui/catalog/domain/v1.json). Use `content` or `structuredContent` for the data.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `POST` | `/PailCommands/{pailId}` | `pail_commands_post` | `pailId` (path, required), `command` (query) | `object` | Sends a command of the given type, with optional arguments, to the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetBeacon` | `pail_commands_post_get_beacon_command` | `pailId` (path, required) | - | Asks the pail (Pail) to report its beacon. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetConfig` | `pail_commands_post_get_config_command` | `pailId` (path, required) | - | Asks the pail (Pail) to report its configuration. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetCounters` | `pail_commands_post_get_counters_command` | `pailId` (path, required) | - | Asks the pail (Pail) to report its counters. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetLog` | `pail_commands_post_get_log_command` | `pailId` (path, required) | - | Asks the pail (Pail) to report its log. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetStatus` | `pail_commands_post_get_status_command` | `pailId` (path, required) | - | Asks the pail (Pail) to report its status. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/RebootModule` | `pail_commands_post_reboot_module_command` | `pailId` (path, required) | - | Reboots the module of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ResetCounters` | `pail_commands_post_reset_counters_command` | `pailId` (path, required) | - | Resets the counters of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ResetConfig` | `pail_commands_post_reset_config_command` | `pailId` (path, required) | - | Resets the configuration of the pail (Pail) to its defaults. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ResetLog` | `pail_commands_post_reset_log_command` | `pailId` (path, required) | - | Clears the log of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ShowConfig` | `pail_commands_post_show_config_command` | `pailId` (path, required) | - | Shows the configuration on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/HideConfig` | `pail_commands_post_hide_config_command` | `pailId` (path, required) | - | Hides the configuration on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ShowPortal` | `pail_commands_post_show_portal_command` | `pailId` (path, required) | - | Shows the portal on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/HidePortal` | `pail_commands_post_hide_portal_command` | `pailId` (path, required) | - | Hides the portal on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/SetCurrentCount` | `pail_commands_post_set_current_count_command` | `pailId` (path, required), `val` (query) | - | Sets the current count of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/SetWarningCount` | `pail_commands_post_set_warning_count_command` | `pailId` (path, required), `val` (query) | - | Sets the warning count (almost full) of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/SetMaximumCount` | `pail_commands_post_set_maximum_count_command` | `pailId` (path, required), `val` (query) | - | Sets the maximum count (full) of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedColor` | `pail_commands_post_led_color_command` | `pailId` (path, required), `red` (query), `green` (query), `blue` (query) | - | Sets the LED of the pail (Pail) to a color. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedFade` | `pail_commands_post_led_fade_command` | `pailId` (path, required), `red` (query), `green` (query), `blue` (query), `duration` (query) | - | Fades the LED of the pail (Pail) to a color. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedGlow` | `pail_commands_post_led_glow_command` | `pailId` (path, required), `red` (query), `green` (query), `blue` (query), `duration` (query), `hold` (query) | - | Lets the LED of the pail (Pail) glow in a color. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedWarning` | `pail_commands_post_led_warning_command` | `pailId` (path, required) | - | Shows the warning pattern on the LED of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedRainbow` | `pail_commands_post_led_rainbow_command` | `pailId` (path, required), `amount` (query) | - | Shows the rainbow pattern on the LED of the pail (Pail). Requires permission to send commands to the pail. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pails`
- `api-pail-broadcasts`
- `api-pail-events`
