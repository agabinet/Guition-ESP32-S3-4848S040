# Workspace Analysis and Installation Procedure

## Repository Summary

This workspace is an ESPHome firmware project for the Guition ESP32-S3 4848S040 display.

Observed structure:

- Main entrypoint: `src/main.yaml`
- Shared configuration: `src/common/`
- Widget packages: `src/widgets/`
- Images/fonts/translations: `src/assets/` and `src/translations/`
- Existing user-facing documentation: `README.md`

The default firmware build is package-based and currently enables these modules from `src/main.yaml`:

- `loading_page`
- `home`
- `light`
- `devices`
- `climate`
- `vacuum`
- `fan`

These modules exist in the repository but are disabled by default in `src/main.yaml`:

- `media_player`
- `cover`
- `boiler`
- `alarm_panel`

## Technical Characteristics

The active firmware configuration in `src/main.yaml` targets:

- Board: `esp32-s3-devkitc-1`
- Variant: `esp32s3`
- Flash size: `16MB`
- Framework: `esp-idf`
- PSRAM: enabled, octal mode, `80MHz`
- Display: `st7701s`, `480x480`
- Touch controller: `gt911`
- API encryption: required
- OTA password: required
- Wi-Fi credentials: required

Important build-time dependency:

- `external_components` pulls `i18n` from `github://alaltitov/esphome@dev`

Important Home Assistant dependency:

- The UI expects forecast helper entities from `homeassistant-display-tools`
- The repository README explicitly requires installing that custom component
- The enabled `home` package reads:
  - `sensor.display_tools_forecasts_daily`
  - `sensor.display_tools_forecasts_hourly`

## What You Lose Without `homeassistant-display-tools`

This dependency is not required for every feature in the default build.

### Features that stop working in the current default build

The default build in `src/main.yaml` enables the `home` package, and that package depends on `display_tools` for forecast retrieval and forecast data storage in Home Assistant.

Without `homeassistant-display-tools`, these features are lost:

- Daily weather forecast panel
- Hourly weather forecast panel
- Forecast refresh action from the weather button
- Parsing and rendering of forecast JSON returned through Home Assistant helper sensors

Why:

- `src/widgets/home/home.yaml` reads `sensor.display_tools_forecasts_daily` and `sensor.display_tools_forecasts_hourly`
- It also calls the Home Assistant action `display_tools.get_forecasts`
- The forecast widgets are populated from the `forecasts` attributes of those helper entities

Practical result:

- The firmware should still compile
- The display can still boot
- The weather page can still show current weather data from `${weather_entity}` such as temperature, humidity, wind speed, and condition
- The forecast sections will remain empty or non-functional because the required entities and service do not exist

### Features that would stop working only if you enable optional packages

The media player package is currently disabled in `src/main.yaml`, but it also depends on `display_tools`.

If you later enable `widgets/media_player/media_player.yaml`, then without `homeassistant-display-tools` you lose:

- Media-player cover image extraction/saving
- The service call `display_tools.save_media_cover`
- Loading the processed JPEG from `/local/display_tools/cover.jpeg`

Practical result for the optional media-player package:

- Playback controls and basic entity state can still work through normal `media_player.*` Home Assistant actions and attributes
- Cover art handling will not work as implemented in this repository

### Features that do not depend on `homeassistant-display-tools`

Based on the currently enabled packages, these functions do not depend on that custom component:

- Wi-Fi connection
- ESPHome API connection
- OTA updates
- LVGL UI boot/loading flow
- Current weather condition, current temperature, humidity, and wind speed from `${weather_entity}`
- Home temperature and humidity display from `${temperature_entity}` and `${humidity_entity}`
- Light widget controls
- Fan widget controls
- Climate widget controls
- Vacuum widget controls
- Language switching implemented through the ESPHome `i18n` external component in `src/main.yaml`

## Files That Must Be Edited Before First Build

There is no `secrets.yaml` template in the repository. You must create one next to `src/main.yaml`.

Required file edits for the default build:

1. `src/common/substitutions.yaml`
2. `src/widgets/light/substitutions.yaml`
3. `src/widgets/fan/substitutions.yaml`
4. `src/widgets/vacuum/substitutions.yaml`
5. `src/widgets/climate/substitutions.yaml`
6. `src/secrets.yaml` (new file)

### 1. Core substitutions

Edit `src/common/substitutions.yaml` and replace the example values:

- `display_name`
- `display_friendly_name`
- `weather_entity`
- `temperature_entity`
- `humidity_entity`
- `secondary_language`
- `timezone`

Notes:

- `secondary_language` is the alternate language used by the language toggle; English is hardcoded as the primary language
- `timezone` is used by SNTP directly and must be a valid TZ database string such as `Europe/Berlin` or `America/New_York`

### 2. Light widget substitutions

Edit `src/widgets/light/substitutions.yaml`:

- `lights_amount`
- `light_entity_1` through `light_entity_4`
- `light_widget_name_1` through `light_widget_name_4`

Rules:

- `lights_amount` must match the number of active light widgets you want exposed
- The file comment indicates supported values are `1`, `2`, `3`, or `4`
- If you keep `lights_amount: "2"`, only the first two entries should be considered active

### 3. Fan widget substitutions

Edit `src/widgets/fan/substitutions.yaml`:

- `fans_amount`
- `fan_entity_1`
- `fan_entity_2`
- `fan_widget_name_1`
- `fan_widget_name_2`

Rules:

- The file comment indicates supported values are `1` or `2`

### 4. Vacuum widget substitutions

Edit `src/widgets/vacuum/substitutions.yaml`:

- `vacuum_entity`
- `battery_level_entity`
- `cleaned_area_entity`

### 5. Climate widget substitutions

Edit `src/widgets/climate/substitutions.yaml`:

- `climate_entity`

### 6. Secrets file

Create `src/secrets.yaml` with these keys:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
display_key: "YOUR_API_ENCRYPTION_KEY"
display_ota: "YOUR_OTA_PASSWORD"
```

Requirements:

- `display_key` is used by `api.encryption.key`
- Generate a valid base64 API encryption key before the first build, for example with:

```bash
openssl rand -base64 32
```

Paste the generated value into `display_key`.

## Required Home Assistant Preparation

Before flashing, prepare Home Assistant correctly.

1. Install ESPHome in Home Assistant, or use an existing ESPHome Dashboard.
2. Install the custom component from `https://github.com/alaltitov/homeassistant-display-tools`.
3. Confirm the helper entities exist in Home Assistant:
   - `sensor.display_tools_forecasts_daily`
   - `sensor.display_tools_forecasts_hourly`
4. Ensure every entity referenced in the substitution files exists.
5. In the ESPHome integration for this device, enable:
   - `Allow the device to perform Home Assistant actions.`

Why this is required:

- The firmware uses `homeassistant.action` calls to control lights, fans, and other entities.
- Without that permission, the UI may display values but control actions will fail.

## Precise Installation Procedure

Two valid installation paths are supported by the repository layout:

- Home Assistant ESPHome Dashboard
- Local ESPHome CLI

### Method A: Home Assistant ESPHome Dashboard

1. Copy the repository into your Home Assistant ESPHome configuration area so that `src/main.yaml` remains inside the copied tree.
2. Create `src/secrets.yaml`.
3. Edit the required substitution files listed earlier.
4. In the ESPHome Dashboard, open or import `src/main.yaml`.
5. Run configuration validation.
6. Resolve all missing entities or secrets before compiling.
7. Compile the firmware.
8. Flash the device over USB for the first install.
9. After the first successful boot, adopt the device in ESPHome if needed.
10. In Home Assistant, verify the device connects through the native ESPHome API.
11. Enable `Allow the device to perform Home Assistant actions.`
12. Test:
   - weather values render
   - forecast values render
   - light control works
   - fan control works
   - climate page opens and reflects the target entity
   - vacuum page displays state and battery data

### Method B: Local ESPHome CLI

Prerequisites:

- ESPHome installed locally
- `pip` available in the temporary tool environment used by `uvx`
- Network access available during compile for external component download
- USB connection available for first flash

Run from the repository root:

```bash
/home/quando/.local/bin/uvx --with pip esphome==2025.9.3 config src/main.yaml
/home/quando/.local/bin/uvx --with pip esphome==2025.9.3 compile src/main.yaml
/home/quando/.local/bin/uvx --with pip esphome==2025.9.3 run src/main.yaml
```

Behavior:

- `uvx --with pip esphome==2025.9.3 config` validates substitutions, secrets, and package resolution with the pinned ESPHome version used during analysis
- `uvx --with pip esphome==2025.9.3 compile` builds the firmware without flashing
- `uvx --with pip esphome==2025.9.3 run` builds and flashes over USB if the device is connected

For later updates, OTA should work after the first successful USB flash and Wi-Fi join:

```bash
/home/quando/.local/bin/uvx --with pip esphome==2025.9.3 upload src/main.yaml
```

If you already know the device IP and want to bypass discovery, pass it explicitly:

```bash
/home/quando/.local/bin/uvx --with pip esphome==2025.9.3 upload src/main.yaml --device 192.168.1.50
```

If `.local` name resolution is unreliable across virtual machines, keep using the IP or a cached OTA target instead of relying on mDNS.

## First-Boot Expectations

On a correct first boot:

- The device joins Wi-Fi using `src/secrets.yaml`
- SNTP time starts working using the configured timezone
- The ESPHome native API connects to Home Assistant
- Forecast helper sensors are read from Home Assistant
- OTA becomes available using `display_ota`

If the display boots but controls do not work, the first item to verify is the Home Assistant permission for device actions.

## Constraints and Risks Found During Analysis

1. This repository does not ship a ready-to-use `secrets.yaml` example, so installation will fail until one is created manually.
2. The default substitution files contain demo/example entity IDs; using them unchanged will compile, but runtime integration will be wrong unless your Home Assistant instance has the same entities.
3. The build depends on an external GitHub component source (`alaltitov/esphome@dev`), so a fully offline compile is not guaranteed.
4. Forecast functionality depends on a separate Home Assistant custom component, not only on ESPHome itself.
5. Several widgets exist in the repo but are not enabled in the default build; enabling them requires additional substitution work and entity mapping.

## Minimal Installation Checklist

- Create `src/secrets.yaml`
- Replace all example entities in the active substitution files
- Set a real timezone in `src/common/substitutions.yaml`
- Install `homeassistant-display-tools`
- Validate `src/main.yaml`
- Flash over USB once
- Enable Home Assistant action permission
- Verify runtime entities and controls

## Conclusion

The workspace is internally consistent for a package-based ESPHome firmware build, but it is not plug-and-play. A precise installation requires manual entity mapping, manual secret creation, installation of the Home Assistant helper component, and a first flash over USB before OTA updates can be relied on.
