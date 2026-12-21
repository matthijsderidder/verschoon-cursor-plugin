---
name: Verschoon API - Pail commands
description: "Work with Verschoon Pail commands (PailCommandsController, 22 endpoints) via the Verschoon MCP server: Commands for smart pails. The pail is identified by its device id in the route. A command is sent asynchronously: the API confirms that it was sent, and the pail reports the result separately. These endpoints require the api.commands scope."
---

# Verschoon API - Pail commands

Commands for smart pails. The pail is identified by its device id in the route. A command is sent asynchronously: the API confirms that it was sent, and the pail reports the result separately. These endpoints require the api.commands scope.

- **Controller:** `PailCommandsController`
- **Base route:** `/PailCommands`
- **Scopes & authorization:** `api.write` (`POST`/`PUT`), `api.commands`. Access is checked per record based on your account, roles, and links to groups, locations, pails, and people; Administrators have full access.

## Endpoints

| Method | Route | MCP Tool | Parameters | Request Body | Summary |
|---|---|---|---|---|---|
| `POST` | `/PailCommands/{pailId}` | `post_pail_commands_by_pail_id` | `pailId` (path, required), `command` (query) | `object` | Sends a command of the given type, with optional arguments, to the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetBeacon` | `post_pail_commands_by_pail_id_get_beacon` | `pailId` (path, required) | - | Asks the pail (Pail) to report its beacon. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetConfig` | `post_pail_commands_by_pail_id_get_config` | `pailId` (path, required) | - | Asks the pail (Pail) to report its configuration. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetCounters` | `post_pail_commands_by_pail_id_get_counters` | `pailId` (path, required) | - | Asks the pail (Pail) to report its counters. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetLog` | `post_pail_commands_by_pail_id_get_log` | `pailId` (path, required) | - | Asks the pail (Pail) to report its log. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/GetStatus` | `post_pail_commands_by_pail_id_get_status` | `pailId` (path, required) | - | Asks the pail (Pail) to report its status. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/RebootModule` | `post_pail_commands_by_pail_id_reboot_module` | `pailId` (path, required) | - | Reboots the module of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ResetCounters` | `post_pail_commands_by_pail_id_reset_counters` | `pailId` (path, required) | - | Resets the counters of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ResetConfig` | `post_pail_commands_by_pail_id_reset_config` | `pailId` (path, required) | - | Resets the configuration of the pail (Pail) to its defaults. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ResetLog` | `post_pail_commands_by_pail_id_reset_log` | `pailId` (path, required) | - | Clears the log of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ShowConfig` | `post_pail_commands_by_pail_id_show_config` | `pailId` (path, required) | - | Shows the configuration on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/HideConfig` | `post_pail_commands_by_pail_id_hide_config` | `pailId` (path, required) | - | Hides the configuration on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/ShowPortal` | `post_pail_commands_by_pail_id_show_portal` | `pailId` (path, required) | - | Shows the portal on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/HidePortal` | `post_pail_commands_by_pail_id_hide_portal` | `pailId` (path, required) | - | Hides the portal on the display of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/SetCurrentCount` | `post_pail_commands_by_pail_id_set_current_count` | `pailId` (path, required), `val` (query) | - | Sets the current count of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/SetWarningCount` | `post_pail_commands_by_pail_id_set_warning_count` | `pailId` (path, required), `val` (query) | - | Sets the warning count (almost full) of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/SetMaximumCount` | `post_pail_commands_by_pail_id_set_maximum_count` | `pailId` (path, required), `val` (query) | - | Sets the maximum count (full) of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedColor` | `post_pail_commands_by_pail_id_led_color` | `pailId` (path, required), `red` (query), `green` (query), `blue` (query) | - | Sets the LED of the pail (Pail) to a color. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedFade` | `post_pail_commands_by_pail_id_led_fade` | `pailId` (path, required), `red` (query), `green` (query), `blue` (query), `duration` (query) | - | Fades the LED of the pail (Pail) to a color. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedGlow` | `post_pail_commands_by_pail_id_led_glow` | `pailId` (path, required), `red` (query), `green` (query), `blue` (query), `duration` (query), `hold` (query) | - | Lets the LED of the pail (Pail) glow in a color. Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedWarning` | `post_pail_commands_by_pail_id_led_warning` | `pailId` (path, required) | - | Shows the warning pattern on the LED of the pail (Pail). Requires permission to send commands to the pail. |
| `POST` | `/PailCommands/{pailId}/LedRainbow` | `post_pail_commands_by_pail_id_led_rainbow` | `pailId` (path, required), `amount` (query) | - | Shows the rainbow pattern on the LED of the pail (Pail). Requires permission to send commands to the pail. |

## Usage and safety rules

- **Read-only first:** you may call `GET` endpoints directly to inspect existing data.
- **Interactive choices:** when asking the user to pick records, options, or missing values, present an interactive choice card if the client supports it (otherwise clear numbered choices).
- **Confirm before writes:** before calling any `POST`, `PUT`, `PATCH`, or `DELETE` endpoint, summarize the planned change (target resource, key fields, and impact) and ask for explicit user confirmation.
- **Privacy:** never print or repeat passwords, tokens, or secrets in the chat.

## Related skills

- `api-pails`
- `api-pail-broadcasts`
- `api-pail-events`
