---
name: "Verschoon - SmartPail-simulator"
description: "Simuleer virtuele SmartPails met de smartpail_*-tools van de Verschoon MCP-server: maak een emmer aan, zet hem aan en verbind hem met de Things-server van de omgeving van de MCP-connector, gooi luiers erin, beweeg de hendel en het deksel, leeg de zak, start de Device Flow-authenticatie en volg events of webhooks."
---

# Verschoon - SmartPail-simulator

De `smartpail_*`-tools simuleren virtuele SmartPails in de Verschoon MCP-server. Elke virtuele emmer spreekt hetzelfde protocol als Verschoon.ThingSimulator en verbindt met de Things-server van de omgeving van de MCP-connector die je gebruikt (Staging: `wss://things.verschoon-test.nl`, Productie: `wss://things.verschoon.nl`). Er is geen omgevingsparameter: de connector bepaalt de omgeving. Antwoord in de taal van de gebruiker.

- **Thing-ID:** 6 hexadecimale tekens (bijvoorbeeld `A1B2C3`). De naam is `SmartPail{ID}`, het type is `SmartPail`.
- **Levensduur:** virtuele emmers staan in het geheugen van de MCP-server en verdwijnen als de server herstart.
- **Verbinding:** een emmer verbindt na 10 seconden automatisch opnieuw, tenzij hij is losgekoppeld of uitgezet. Hij stuurt elke 60 seconden een beacon (heartbeat) en een status volgens `Config.interval` (minuten).
- **Productie:** een virtuele emmer op de Productie-connector verbindt met de Productie-Things-server. Gebruik dat alleen als de gebruiker erom vraagt.

## Tools

| MCP-tool | Parameters | Doel |
|---|---|---|
| `smartpail_create` | `thingId` (optioneel), `autoStart` (standaard true) | Maakt een virtuele SmartPail aan; zet hem standaard aan en verbindt hem. |
| `smartpail_list` | - | Toont alle virtuele SmartPails, de endpoints van de omgeving en de eventtypen. |
| `smartpail_status` | `thingId` | Toont stroom, verbinding, hendel, deksel, tellers, configuratie, batterij, LED en authenticatie. |
| `smartpail_delete` | `thingId` | Stopt en verwijdert een virtuele SmartPail. |
| `smartpail_power` | `thingId`, `action` (`on`/`off`) | Zet de emmer aan (start op, verbindt, stuurt beacon en tellers) of uit. |
| `smartpail_connection` | `thingId`, `action` (`connect`/`disconnect`) | Verbindt of verbreekt de WebSocket zonder de emmer uit te zetten. |
| `smartpail_action` | `thingId`, `action`, `value`, `count`, `level`, `ssid` | Voert een gesimuleerde actie uit (zie hieronder). |
| `smartpail_auth` | `thingId`, `action` (`start`/`restart`) | Start de OAuth 2.0 Device Flow en geeft de gebruikerscode terug. |
| `smartpail_events` | `thingId`, `limit`, `since`, `types`, `wait`, `timeoutSeconds` | Leest events of wacht op het volgende passende event (maximaal 30 seconden). |
| `smartpail_webhooks` | `thingId`, `action` (`subscribe`/`unsubscribe`/`list`), `url`, `events`, `secret`, `subscriptionId` | Stuurt elk event als JSON-POST naar een URL. |

## Acties van `smartpail_action`

| `action` | Extra parameters | Gedrag |
|---|---|---|
| `drop_diaper` | `count` (standaard 1) | Gooit luiers erin: de hendel klapt naar de tegenovergestelde kant van de laatst getelde positie; elke klap telt als één luier. Stuurt Counters en Status. |
| `handle` | `value`: `front`, `middle`, `back` (of `voor`, `midden`, `achter`) | Beweegt de hendel. Alleen een beweging naar voor of achter die verschilt van de laatst getelde positie telt als luier; midden wordt genegeerd. |
| `lid` | `value`: `open`, `close` (of `openen`, `sluiten`, `dicht`) | Opent of sluit het deksel. Stuurt Status. |
| `empty` | - | Zakwissel: deksel open, tellers op nul, deksel dicht, stuurt Counters en Status. |
| `activate_config` / `close_config` | - | Opent of sluit de configuratieportal (LED magenta zolang die open is). |
| `battery` | `level`: 0-100 | Stelt het batterijniveau in dat in Status wordt gemeld. |
| `wifi` | `ssid` | Stelt de wifi-SSID in die in Status wordt gemeld. |
| `send_beacon`, `send_counters`, `send_status`, `send_config`, `send_log` | - | Stuurt het bijbehorende bericht naar de Things-server. |

## Authenticatie (Device Flow)

1. Roep `smartpail_auth` aan met `action` = `start` (of `restart` om eerst het huidige token te wissen).
2. Geef de gebruiker de `userCode` en `verificationUriComplete`. De emmer geeft `device_code_ready` af met deze waarden.
3. De gebruiker keurt de code goed in de browser. De emmer pollt op de achtergrond en geeft `auth_completed` af, en verbindt daarna opnieuw met `Authorization: Bearer <token>`. Als de code verloopt, geeft hij `auth_expired` af; bij andere fouten `auth_failed`.

De Things-server accepteert ook verbindingen zonder token (herkend aan de header `X-ThingId`), zolang hij geen thing-token vereist.

## Events

`powered_on`, `powered_off`, `connected`, `disconnected`, `connection_failed`, `command_received`, `message_sent`, `diaper_added`, `warn_reached`, `max_reached`, `handle_moved`, `lid_changed`, `led_changed`, `config_activated`, `config_closed`, `emptied`, `battery_changed`, `wifi_changed`, `auth_started`, `device_code_ready`, `auth_completed`, `auth_expired`, `auth_failed`, `rebooted`.

- `handle_moved`: `from`, `to`, `counted`, `handleFrontCount`, `handleBackCount`, `diaperCount`.
- `lid_changed`: `from`, `to` (`open`/`closed`).
- `led_changed`: `from`, `to` (`mode`, `color`, `effect`), `source`.
- `command_received`: `command`, `args`, `status` (`Accepted`/`Rejected`) voor commando's van de server (bijvoorbeeld `LEDCOLOR`, `REBOOT`, `RESETCOUNTERS`).

Lees events met `smartpail_events`, of gebruik `wait` = true met `types` om op het volgende passende event te wachten.

## Webhooks

`smartpail_webhooks` met `action` = `subscribe` registreert een URL die elk event (of alleen de eventtypen in `events`) als JSON-POST ontvangt. Met een `secret` bevat elke POST de header `X-SmartPail-Signature: t=<unix>,v1=<hex>`, waarbij `v1` de HMAC-SHA256 van `<t>.<body>` is. Gebruik `unsubscribe` met `subscriptionId` om een abonnement te verwijderen en `list` om ze te tonen.

## Voorbeeldtest

1. `smartpail_create` en controleer `connected` in het resultaat of met `smartpail_status`.
2. `smartpail_action` met `drop_diaper`, `handle`, `lid` of `empty`.
3. `smartpail_events` met `wait` = true en `types` = `command_received` om een servercommando te zien.
4. `smartpail_delete` om op te ruimen.
