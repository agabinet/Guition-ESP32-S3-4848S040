# AGENTS.md

## Scope
This repository is an ESPHome/LVGL firmware package for the Guition ESP32-S3 4848S040 display.
The codebase is YAML-driven. Most behavior is assembled from package includes and substitutions.

## Structure
- `src/main.yaml`: entrypoint. Declares the device, ESPHome core options, global includes, and which widget packages are enabled.
- `src/common/`: shared resources used across widgets.
  - `substitutions.yaml`: project-wide entity names, timezone, language, and icon constants.
  - `colors.yaml`, `fonts.yaml`, `image.yaml`: shared visual assets.
  - `widgets/devices.yaml`: top-level "Devices" menu buttons.
  - `widgets/loading.yaml`: boot/loading screen.
- `src/widgets/`: feature packages.
  - `home/`: main dashboard, status strip, weather, navigation, and global UI state.
  - `light/`, `fan/`, `climate/`, `cover/`, `boiler/`, `vacuum/`, `media_player/`, `alarm_panel/`: feature-specific pages and controls.
  - Each feature usually has `config.yaml`, `substitutions.yaml`, `select.yaml`, `animations.yaml`, or `*.yaml` package files.
- `src/assets/`: fonts and images.
- `src/translations/`: UI language strings.
- `src/.esphome/`: generated build and storage output. Do not edit manually.

## Current Build Topology
Enabled in `src/main.yaml`:
- `loading_page`
- `home`
- `light`
- `devices`
- `alarm_panel`
- `fan`

Disabled in `src/main.yaml`:
- `climate`
- `media_player`
- `vacuum`
- `cover`
- `boiler`

## How It Works
- UI is built with LVGL pages and widgets.
- Shared entity names are injected through substitutions; do not hardcode entity IDs in feature code unless necessary.
- State updates usually come from `homeassistant` sensors/text_sensors that write directly into LVGL labels, icons, or page widgets.
- Navigation is generally button-driven from `devices.yaml` and the home page.
- The display lock is enforced by `display_lock_switch` and the `display_block_buttons` script in `widgets/home/home.yaml`.
- Weather, humidity, wind, and alarm status are live Home Assistant-backed values, not local calculations.

## Current Runtime Mapping
Use these as the active integration assumptions:
- Weather entity: `weather.home`
- Home temperature: `sensor.temp_hum_office_temperature`
- Home humidity: `sensor.temp_hum_office_humidity`
- Alarm panel entity: `alarm_control_panel.alarmo`
- Secondary UI language: `en`
- Timezone: `Europe/London`

## Important UI Behavior
- Top status bar icons in `widgets/home/home.yaml`:
  - Wi-Fi icon: signal strength only.
  - Home Assistant icon: connection indicator, currently static.
  - Lock icon: toggled by the display lock switch.
  - Heating and AC icons: currently static placeholders unless explicitly wired.
  - Alarm icon: reflects alarm state; disarmed/arming/triggered/armed modes are mapped to different icons and colors.
- `devices.yaml` is the menu for secondary pages. Some buttons only open pages if the corresponding widget package is enabled.

## Editing Rules
- Prefer editing `src/common/substitutions.yaml` before touching widget logic.
- When adding or changing a feature page, keep the substitution names consistent with the entity IDs exposed by Home Assistant.
- Do not edit generated files under `src/.esphome/`.
- Keep changes in the smallest package that owns the behavior.
- If a page depends on Home Assistant entities, confirm the exact entity IDs before wiring the UI.

## Build And Flash
Pinned CLI used in this repository:

```bash
/home/quando/.local/bin/uvx --with pip esphome==2025.10.0 config src/main.yaml
/home/quando/.local/bin/uvx --with pip esphome==2025.10.0 compile src/main.yaml
/home/quando/.local/bin/uvx --with pip esphome==2025.10.0 run src/main.yaml
```

OTA upload is usually done to the device IP when mDNS is unreliable across machines or VMs:

```bash
/home/quando/.local/bin/uvx --with pip esphome==2025.10.0 upload src/main.yaml --device 192.168.2.40
```

When the firmware is already built and you want to skip recompilation, upload the cached OTA image directly:

```bash
/home/quando/.local/bin/uvx --with pip esphome==2025.10.0 upload src/main.yaml --device 192.168.2.40 --file src/.esphome/build/lvgl-esp32-s3/.pioenvs/lvgl-esp32-s3/firmware.ota.bin
```

## Known Constraints
- ESPHome API encryption and OTA password are required in `src/secrets.yaml`.
- The project expects Home Assistant action permission to be enabled for the device.
- Forecast pages now use native Home Assistant `weather.get_forecasts` responses.
- This branch requires an ESPHome build that supports `homeassistant.action` `capture_response` handling.
- Some optional pages are present in the repo but disabled in the default firmware.

## Recent Repository State
- Alarm panel navigation is enabled.
- Weather and home sensor mappings were updated to match the current Home Assistant entities.
