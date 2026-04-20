# Changelog

All notable changes are documented here, grouped by release version.

---

## 2.4.0 (Build 186) — 2026-03-15

### Firmware Binaries
- `firmware_zigbee.bin` — ESP32-C5 ZigBee + BLE variant
- `firmware_matter.bin` — ESP32-C5 Matter + BLE variant
- `firmware_esp8266.bin` — ESP8266 (OS 3.x)

---

### New Features

#### Matter (CHIP) Protocol
- Added full Matter protocol support for ESP32-C5.
- Implemented commissioning window control and QR code output.
- Matter pairing information is provided through the JSON API.

#### ZigBee Gateway Mode
- New API for IEEE 802.15.4 radio configuration: runtime switching between Matter and ZigBee mode.
- ZigBee gateway mode for ESP32-C5: let devices join, manage them, and query them.
- Configuration persistence in LittleFS in JSON format.
- New endpoints for reading/setting radio mode, joining a ZigBee network, and managing devices in gateway mode.

#### ZigBee Client Mode — Local Datapoints
- OpenSprinkler reports its own sensor data, zones, programs, and rain sensor status to a ZigBee coordinator.
- ZCL endpoints for temperature, humidity, flow, analog sensors, zones, programs, and rain sensor.
- Periodic synchronization of sensor values and zone states with the ZigBee coordinator.

#### Online OTA Firmware Updates
- Online update management in `online_update.cpp` / `online_update.h`.
- Manifest check: automatic detection of available firmware versions.
- New endpoints for querying update status, starting an update, and retrieving backup data.

#### MCP Server
- Implemented the OpenSprinkler MCP server in `tools/mcp-server/`.
- Exposes the entire OpenSprinkler REST API as MCP tools for AI assistants (for example GitHub Copilot).
- Supported tools: `get_all`, `get_debug`, `get_sensors`, `get_zigbee_devices`, `get_ble_devices`, `get_system_resources`, `get_station_status`, `get_options`, and more.

---

### BLE & ZigBee Coexistence

#### Radio Coexistence Manager
- New `radio_coex.h` / `radio_arbiter` module for WiFi/ZigBee/BLE coexistence on ESP32-C5.
- Radio arbiter for prioritized control: web traffic has priority, periodic BLE scans are enabled in parallel.
- ZigBee runs at lower priority during BLE scans (`sensor_zigbee_pause` / `sensor_zigbee_resume`).
- Early initialization of BLE and ZigBee in `sensors.cpp` to ensure correct resource allocation.

#### ZigBee Device Info Enrichment
- Manufacturer and model information are copied from stored sensor data into `ZigbeeDeviceInfo`.
- Basic Cluster (ZCL): `ManufacturerName` and `ModelIdentifier` are queried and persisted for ZigBee devices.
- Implemented vendor API lookups for known ZigBee sensor manufacturers.
- Added profile hinting for Tuya devices.

#### BLE Improvements
- `BLEDeviceInfo` extended with device information service (DIS) fields (manufacturer, model).
- `adv_data_pending_push` flag for managing advertisement data pushes.
- Thread-safe access to `discovered_ble_devices` via mutex in `sensor_ble.cpp`.
- Battery status initialization set to `UINT32_MAX` for values not measured yet.

---

### Sensors & Sensor API

#### Improvements
- Added new scratch tests for ADS1115 and SC16IS752 for more reliable sensor detection.
- Updated the `detect_asb_board` function to use new ADS1115 detection methods.
- Adjusted the ADS1115 I2C detection logic to avoid false negatives on ESP8266.
- Reworked sensor unit ID mapping; added the new "Liter" unit; increased the maximum number of sensor unit names.
- Improved the internal sensor data handler: the `data_ok` flag is now also set when data remains unchanged.

#### Tuya Protocol
- Implemented a Tuya-specific ZigBee protocol: DP reports are processed and mapped to standard attributes.
- Improved gateway logic for device joins and basic cluster queries.

#### MQTT Deferred Push & Coordination
- MQTT messages are buffered in a queue during network outages and sent after the connection is restored.
- MQTT startup is skipped during ZigBee join mode or ZigBee lock to avoid interference.
- Improved ZigBee sensor reporting logic with boost management and join-mode awareness.

---

### Web API / HTTP Server

#### New Endpoint: Monthly Water Usage (`/jw`)
- Returns monthly water usage data, including pulse rate and current flow records.
- `server_json_matter` and `server_zigbee_status` now include sensor status for SN1/SN2 and weather data.

#### Matter Pairing
- JSON output for Matter pairing information (QR code and manual pairing code) is available via the API.

---

### ESP32-C5 Memory Optimizations

#### PSRAM
- Introduced PSRAM analysis utilities (`psram_debug.cpp`, `analyze_psram.py`).
- UI animation array and reboot ticker use `EXT_RAM_BSS_ATTR` for better memory management.

#### TLS 1.3
- Enabled TLS 1.3; older protocols (TLS 1.2, DTLS) are disabled.
- Configured hardware acceleration for AES, SHA, ECC, and MPI.
- Kept only the required ECC curves and cryptographic algorithms for TLS 1.3.

#### AES Software Fallback
- `aes_sw_fallback.cpp`: AES software fallback wrapper for situations with low internal RAM.
- Custom mbedTLS memory allocators use SPIRAM when internal RAM is exhausted.
- Pre-build script `pre_build_sdkconfig.py` for automatic sdkconfig optimization.

---

### Bug Fixes

| Area | Description |
|---|---|
| Network | WiFi state machine: removed an impossible STA condition in the AP-mode branch; this had prevented correct reconnect logic (IP `0.0.0.0` after connection loss). |
| Sensors | Removed legacy binary loading logic for sensors; corrupted sensor files are now renamed during loading instead of crashing. |
| ESP8266 | Added pin definitions for ESP8266 in `defines.cpp` / `defines.h`. |
| Zigbee | Unsupported sensor types are now handled correctly during loading; raw JSON data is preserved. |
| Build | Corrected `platformio.ini` upload commands and configurations. |

---

### Known Limitations
- The ZigBee and Matter variants cannot be active simultaneously on ESP32-C5; the radio mode must be switched via API.
- Online updates require an active internet connection and a reachable update manifest.

---

## Older Versions

For changelogs of older versions (2.3.x and earlier), see [`archive.md`](archive.md) or the [GitHub Releases page](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases).
