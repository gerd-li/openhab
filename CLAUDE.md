# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

OpenHAB 5.x file-based configuration for **presence detection + automated lighting**. When a registered smartphone connects to the UniFi WiFi network after sunset, a Philips Hue lamp is switched on and dimmed to 30 %.

**Bindings used:** UniFi Binding · Astro Binding · Hue Binding

## Repository Structure

```
things/
  unifi.things          UniFi Controller bridge + wireless client things
  astro.things          Astro sun calculation thing (geolocation-based)
  hue.things            Hue bridge + light things
items/
  presence.items        Phone presence switches + OR-group gHandys
  astro.items           Sunset/sunrise DateTimes + virtual IsNacht flag
  hue.items             Light switch, dimmer, color, colour-temperature items
rules/
  presence_licht.rules  All rules: Astro events → IsNacht flag,
                        system-start init, presence trigger → light on
README.md               Full setup guide (German): UniFi user setup,
                        MAC address discovery, Hue API key, file deployment
```

## Key Conventions

- **Thing IDs** follow `<binding>:<type>:<bridge-id>:<thing-id>` – the bridge ID is `zuhause` throughout; all channel references must match this.
- **IsNacht** (Switch item, no channel) is the central night flag. It is set by Astro `set#event START` / `rise#event START` and initialised at system start by comparing current hour-of-day against sunset/sunrise times (minute-of-day integers, to avoid cross-midnight date comparison issues).
- The presence rule triggers on **`gHandys changed from OFF to ON`** (group goes from nobody-home to someone-home), not on individual phone items, to avoid double-firing.
- The rule guards against overriding a light already switched on manually (`if HueLampe1_Schalter.state == ON → skip`).
- A `Thread::sleep(600)` separates the `sendCommand(ON)` from `sendCommand(30)` so the Hue bulb has time to power up before receiving the brightness command.

## Deployment

Copy `things/`, `items/`, and `rules/` into the OpenHAB config directory:
- Linux (apt): `/etc/openhab/`
- Docker: depends on volume mount, typically `/openhab/conf/`

OpenHAB hot-reloads `.things`, `.items`, and `.rules` files automatically.

## Adapting the Configuration

All user-specific values are marked with comments. Minimum required changes:
1. `things/unifi.things` – controller IP, credentials, MAC addresses
2. `things/astro.things` – GPS coordinates
3. `things/hue.things` – bridge IP, API key, light ID
