---
name: Verschoon - SmartPail simulator
description: "Simulate virtual SmartPails with the smartpail_* tools of the Verschoon MCP server: create a pail, power and connect it to the Things server of the MCP connector's environment, throw in diapers, move the handle and lid, empty the bag, start the Device Flow authentication, and follow events or webhooks."
---

# Verschoon - SmartPail simulator

The `smartpail_*` tools simulate virtual SmartPails inside the Verschoon MCP server. Each virtual pail speaks the same protocol as Verschoon.ThingSimulator and connects to the Things server of the environment of the MCP connector you are using (Staging: `wss://things.verschoon-test.nl`, Production: `wss://things.verschoon.nl`). There is no environment parameter: the connector determines the environment. Reply in the user's language.

- **Thing-ID:** 6 hexadecimal characters (for example `A1B2C3`). The name is `SmartPail{ID}`, the type is `SmartPail`.
- **Lifetime:** virtual pails live in the memory of the MCP server and disappear when the server restarts.
- **Connection:** a pail reconnects automatically after 10 seconds, unless it was disconnected or powered off. It sends a beacon every 60 seconds (heartbeat) and a status according to `Config.interval` (minutes).
- **Production:** a virtual pail on the Production connector connects to the Production Things server. Only use it there when the user asks for it.

## Tools

| MCP Tool | Parameters | Purpose |
|---|---|---|
| `smartpail_create` | `thingId` (optional), `autoStart` (default true) | Creates a virtual SmartPail; powers it on and connects it by default. |
| `smartpail_list` | - | Lists all virtual SmartPails, the environment endpoints and the event types. |
| `smartpail_status` | `thingId` | Shows power, connection, handle, lid, counters, configuration, battery, LED and authentication. |
| `smartpail_delete` | `thingId` | Stops and removes a virtual SmartPail. |
| `smartpail_power` | `thingId`, `action` (`on`/`off`) | Powers the pail on (boots, connects, sends beacon and counters) or off. |
| `smartpail_connection` | `thingId`, `action` (`connect`/`disconnect`) | Connects or disconnects the WebSocket without powering off. |
| `smartpail_action` | `thingId`, `action`, `value`, `count`, `level`, `ssid` | Performs a simulated action (see below). |
| `smartpail_auth` | `thingId`, `action` (`start`/`restart`) | Starts the OAuth 2.0 Device Flow and returns the user code. |
| `smartpail_events` | `thingId`, `limit`, `since`, `types`, `wait`, `timeoutSeconds` | Reads events or waits for the next matching event (max 30 seconds). |
| `smartpail_webhooks` | `thingId`, `action` (`subscribe`/`unsubscribe`/`list`), `url`, `events`, `secret`, `subscriptionId` | Sends every event as a JSON POST to a URL. |

## Actions of `smartpail_action`

| `action` | Extra parameters | Behaviour |
|---|---|---|
| `drop_diaper` | `count` (default 1) | Throws in diapers: the handle toggles to the opposite of the last counted position; every toggle counts one diaper. Sends Counters and Status. |
| `handle` | `value`: `front`, `middle`, `back` (or `voor`, `midden`, `achter`) | Moves the handle. Only a move to front or back that differs from the last counted position counts a diaper; middle is ignored. |
| `lid` | `value`: `open`, `close` (or `openen`, `sluiten`, `dicht`) | Opens or closes the lid. Sends Status. |
| `empty` | - | Bag change: lid open, counters reset, lid closed, sends Counters and Status. |
| `activate_config` / `close_config` | - | Opens or closes the configuration portal (LED magenta while open). |
| `battery` | `level`: 0-100 | Sets the battery level reported in Status. |
| `wifi` | `ssid` | Sets the WiFi SSID reported in Status. |
| `send_beacon`, `send_counters`, `send_status`, `send_config`, `send_log` | - | Sends the corresponding message to the Things server. |

## Authentication (Device Flow)

1. Call `smartpail_auth` with `action` = `start` (or `restart` to clear the current token first).
2. Give the user the `userCode` and `verificationUriComplete`. The pail emits `device_code_ready` with these values.
3. The user approves the code in the browser. The pail polls in the background and emits `auth_completed`, then reconnects with `Authorization: Bearer <token>`. When the code expires it emits `auth_expired`; other errors emit `auth_failed`.

The Things server also accepts connections without a token (identified by the `X-ThingId` header) as long as it does not require a thing token.

## Events

`powered_on`, `powered_off`, `connected`, `disconnected`, `connection_failed`, `command_received`, `message_sent`, `diaper_added`, `warn_reached`, `max_reached`, `handle_moved`, `lid_changed`, `led_changed`, `config_activated`, `config_closed`, `emptied`, `battery_changed`, `wifi_changed`, `auth_started`, `device_code_ready`, `auth_completed`, `auth_expired`, `auth_failed`, `rebooted`.

- `handle_moved`: `from`, `to`, `counted`, `handleFrontCount`, `handleBackCount`, `diaperCount`.
- `lid_changed`: `from`, `to` (`open`/`closed`).
- `led_changed`: `from`, `to` (`mode`, `color`, `effect`), `source`.
- `command_received`: `command`, `args`, `status` (`Accepted`/`Rejected`) for commands from the server (for example `LEDCOLOR`, `REBOOT`, `RESETCOUNTERS`).

Read events with `smartpail_events`, or use `wait` = true with `types` to wait for the next matching event.

## Webhooks

`smartpail_webhooks` with `action` = `subscribe` registers a URL that receives every event (or only the event types in `events`) as a JSON POST. With a `secret`, each POST includes the header `X-SmartPail-Signature: t=<unix>,v1=<hex>`, where `v1` is the HMAC-SHA256 of `<t>.<body>`. Use `unsubscribe` with `subscriptionId` to remove a subscription and `list` to show them.

## Typical test

1. `smartpail_create` and check `connected` in the result or with `smartpail_status`.
2. `smartpail_action` with `drop_diaper`, `handle`, `lid` or `empty`.
3. `smartpail_events` with `wait` = true and `types` = `command_received` to see a server command.
4. `smartpail_delete` to clean up.
