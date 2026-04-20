# Analog Sensor API

The **Analog Sensor API** extends OpenSprinkler with analog and digital sensors via the **Analog Sensor Board (ASB)** and **Modbus RS485**.

> 📖 [Analog Sensor API Documentation (PDF)](https://osshop.b-cdn.net/wp-content/uploads/2025/02/Analog-Sensor-API-Doku.pdf)

---

## Supported Hardware

| Hardware | Description |
|----------|-------------|
| **ASB 1.0/1.1** | Up to 8 analog inputs (0–5V) |
| **Truebner RS485 Adapter** | Up to 64 Modbus RS485 sensors |
| **OSPi PCF8591** | 4 analog inputs (8-bit, I2C) |
| **OSPi ADS1115** | 2×4 inputs (16-bit, I2C) |
| **USB RS485 Adapter** | For OSPi, device path in the `rs485` file |

---

## Create Sensor

**Menu → Analog Sensor Configuration → Add Sensor**

---

## Sensor Types

### Modbus RS485 (Truebner)

| Type | Measurement |
|-----|-----------|
| SMT100 RS485 — moisture mode | Soil moisture (% VWC) |
| SMT100 RS485 — temperature mode | Soil temperature (°C) |
| SMT100 RS485 — permittivity mode | Permittivity |
| TH100 RS485 — humidity mode | Humidity (%) |
| TH100 RS485 — temperature mode | Temperature (°C) |

**ID field:** Modbus address of the sensor

### Analog Sensor Board (ASB)

| Type | Measurement |
|-----|-----------|
| ASB — voltage mode | Voltage in volts |
| ASB — 0..3.3V to 0..100% | Voltage as % |
| ASB — SMT50 moisture | Soil moisture |
| ASB — SMT50 temperature | Soil temperature |
| ASB — SMT100-analog moisture | Soil moisture |
| ASB — SMT100-analog temperature | Soil temperature |
| ASB — Vegetronix VH400 | Soil moisture |
| ASB — Vegetronix AquaPlumb | Fill level % |
| ASB — user defined sensor | User-defined |

**ID field:** Port number on the ASB (0–7; ID=0 = port 9)

### Virtual Sensors

| Type | Description |
|-----|-------------|
| **MQTT** | Value from an MQTT topic |
| **Remote Sensor** | Sensor from another OpenSprinkler |
| **Weather — temperature/humidity/precipitation/wind** | Weather data |
| **Sensor Group** | Min/Max/Avg/Sum of multiple sensors |
| **FYTA Moisture / Temperature** | FYTA cloud sensors |

---

## Set Modbus Address

1. Disconnect all other sensors
2. Create the sensor and enter the desired address in the **ID** field
3. Press the **“Set the SMT100 Modbus ID”** button
4. Label the sensor (waterproof marker)

---

## Program Adjustments

**Menu → Sensor Settings → Program Adjustments**

Adjust watering duration automatically based on sensor values.  
Example: if soil moisture > 60% → reduce duration to 0%.

---

## Monitors

**Menu → Sensor Settings → Monitors**

Start/stop programs automatically at threshold values.  
Example: start irrigation when soil moisture drops below 25%.

---

## Full API Documentation

# Analog Sensor API

## Overview

The Analog Sensor Extension for OpenSprinkler firmware provides comprehensive support for integrating various sensors into your irrigation control system. This extension enables data-driven irrigation decisions based on real-time environmental conditions, helping to optimize water usage and plant health.

### Key Features

**Sensor Support:**
- **RS485/Modbus Sensors:** Professional-grade sensors like Truebner SMT100 (soil moisture, temperature, permittivity modes) and TH100 (humidity, temperature)
- **Analog Sensors:** Support for analog extension boards (ASB) with voltage inputs (0-5V, 0-3.3V) and popular sensors like Vegetronix VH400, SMT50, THERM200
- **Wireless Sensors:** MQTT, BLE, and Zigbee sensor integration
- **Remote Sensors:** Query sensors from other OpenSprinkler devices on your network
- **Weather Data:** Integration of weather service data (temperature, humidity, precipitation, wind, ETO)
- **Virtual Sensors:** Create sensor groups (min, max, average, sum) to combine multiple sensor readings
- **User-Defined Sensors:** Configure custom sensors with flexible conversion formulas

**Data Management:**
- **Historical Logging:** Multi-tier logging system (daily, weekly, monthly) with configurable retention
- **Data Export:** Export sensor data in JSON or CSV format for analysis
- **Filtering & Queries:** Advanced filtering by time range, sensor type, value thresholds
- **Automatic Cleanup:** Remove outliers and old data automatically

**Irrigation Control:**
- **Program Adjustments:** Automatically adjust watering duration based on sensor readings using linear or digital scaling
- **Monitoring Rules:** Create complex conditions to trigger programs (min/max thresholds, time windows, logical operations)
- **Multi-Factor Logic:** Combine multiple sensors and monitors using AND/OR/XOR/NOT logic gates
- **Safety Features:** Maximum runtime limits, cooldown periods, priority-based execution

**Configuration:**
- **Flexible Unit System:** Support for %, V, mV, °C, °F, kPa, cbar, and custom units
- **Calibration Tools:** Offset and scaling factors for accurate measurements
- **Backup & Restore:** Export and import complete sensor configurations
- **Network Integration:** RS485, MQTT, HTTP-based sensor protocols

### Authentication

All API endpoints require password authentication using the `pw` parameter. The password can be provided in two formats:

1. **Cleartext Password:** `pw=your_password` (not recommended for production)
2. **MD5 Hash:** `pw=<passwordhash>` where `<passwordhash>` is the MD5 hash of your password

For security reasons, all examples in this documentation use the placeholder `<passwordhash>`. Replace this with your actual password or its MD5 hash when making API calls.

**Example:**
```
# Using cleartext password (development only)
/sl?pw=mypassword

# Using MD5 hash (recommended)
/sl?pw=a94a8fe5ccb19ba61c4c0873d391e987
```

---

## Recent Updates

### February 2026

**Unified IEEE 802.15.4 Support (ESP32-C5):**
- Native ZigBee and Matter support merged into a single firmware binary (`esp32-c5` PlatformIO environment)
- Runtime-selectable radio mode via `/ir` and `/iw` endpoints (see [IEEE802154_API.md](IEEE802154_API.md))
- ZigBee Gateway mode (`activeMode=2`): ESP32-C5 as ZigBee Coordinator with device management (`/zg`)
- ZigBee Client mode (`activeMode=3`): ESP32-C5 joins existing ZigBee networks with network search (`/zj`)
- New endpoints: `/ir`, `/iw`, `/zj`, `/zs`, `/zg` for IEEE 802.15.4 radio configuration and ZigBee management
- Legacy ZigBee endpoints (`/zd`, `/zo`, `/zc`) remain available for backward compatibility
- Matter pairing endpoint (`/jm`) updated with `matter_enabled` field based on runtime mode
- Updated ZigBee sensor documentation (Native ZigBee and Zigbee2MQTT modes)

### January 2025

**Sensor Type IDs:**
- Added missing sensor types: Zigbee (95), BLE (96), FYTA sensors (60-61)
- Corrected ASB sensor type IDs (10, 11, 15-18, 30-32, 49)
- Added diagnostic sensor types (10000-10001)
- Updated sensor group types (1000-1003)

**Unit IDs:**
- Added new unit types: km/h (9), Level (10), Permittivity/DK (11), Lumen (12), Lux (13)
- Corrected unit ID numbering scheme (0-13, 99)

**Monitor Types:**
- Corrected monitor type IDs: AND (10), OR (11), XOR (12), NOT (13), TIME (14), REMOTE (100)
- Updated monitor type descriptions

**Additional Enhancements:**
- Added RS485 flags configuration details with bit-level documentation
- Added sensor group usage examples and explanations
- Improved MQTT sensor configuration examples
- Added data type support for RS485 sensors (uint16, int16, uint32, int32, float, double)
- Added detailed configuration guides for all sensor types:
  - BLE sensors (ESP32 and OSPI/BlueZ)
  - Zigbee sensors (via Zigbee2MQTT)
  - FYTA cloud sensors
  - Remote OpenSprinkler sensors
  - Weather service sensors
  - Internal/diagnostic sensors
- Added GATT characteristic UUID configuration for BLE
- Added RF coexistence notes for ESP32 BLE/WiFi
- Added FYTA API integration details
- Added weather sensor usage guidelines

---

## Table of Contents
- [Platform Availability](#platform-availability)
- [Sensor Configuration](#sensor-configuration)
- [Sensor Data Retrieval](#sensor-data-retrieval)
- [Sensor Logging](#sensor-logging)
- [Program Adjustments](#program-adjustments)
- [Monitoring](#monitoring)
- [Utility Endpoints](#utility-endpoints)

---

## Platform Availability

Not all endpoints and sensor types are available on every hardware platform. The table below summarises platform support for each endpoint group.

### Endpoint Availability

| Endpoint | Description | ESP32 | ESP32-C5 | ESP8266 | OSPi/Linux |
|----------|-------------|:-----:|:--------:|:-------:|:----------:|
| `/si` | Configure user-defined sensor params | ✅ | ✅ | ✅ | ✅ |
| `/sc` | Configure sensor | ✅ | ✅ | ✅ | ✅ |
| `/sj` | Get MQTT/URL config | ✅ | ✅ | ✅ | ✅ |
| `/sk` | Set MQTT/URL config | ✅ | ✅ | ✅ | ✅ |
| `/sa` | Set RS485 address | ✅ | ✅ | ✅ | ✅ |
| `/sl` | List all sensors | ✅ | ✅ | ✅ | ✅ |
| `/sg` | Get sensor values | ✅ | ✅ | ✅ | ✅ |
| `/sr` | Read sensor now | ✅ | ✅ | ✅ | ✅ |
| `/sf` | Get sensor types | ✅ | ✅ | ✅ | ✅ |
| `/so` | Get sensor log | ✅ | ✅ | ✅ | ✅ |
| `/sn` | Clear sensor log | ✅ | ✅ | ✅ | ✅ |
| `/sb` | Configure adjustment | ✅ | ✅ | ✅ | ✅ |
| `/se` | List adjustments | ✅ | ✅ | ✅ | ✅ |
| `/sd` | Calculate adjustment | ✅ | ✅ | ✅ | ✅ |
| `/sh` | Get adjustment types | ✅ | ✅ | ✅ | ✅ |
| `/mc` | Configure monitor | ✅ | ✅ | ✅ | ✅ |
| `/ml` | List monitors | ✅ | ✅ | ✅ | ✅ |
| `/mt` | Get monitor types | ✅ | ✅ | ✅ | ✅ |
| `/sx` | Backup config | ✅ | ✅ | ✅ | ✅ |
| `/du` | System resources | ✅ | ✅ | ✅ | ✅ |
| `/ir` | IEEE 802.15.4 mode read | ❌ | ✅ | ❌ | ❌ |
| `/iw` | IEEE 802.15.4 mode write | ❌ | ✅ | ❌ | ❌ |
| `/zj` | ZigBee join network | ❌ | ✅¹ | ❌ | ❌ |
| `/zs` | ZigBee status | ❌ | ✅¹ | ❌ | ❌ |
| `/zg` | ZigBee device management | ❌ | ✅¹ | ❌ | ❌ |
| `/zd` | ZigBee discovered devices | ❌ | ✅¹ | ❌ | ❌ |
| `/zo` | ZigBee open network | ❌ | ✅¹ | ❌ | ❌ |
| `/zc` | ZigBee clear flags | ❌ | ✅¹ | ❌ | ❌ |
| `/jm` | Matter pairing info | ✅² | ✅² | ❌ | ❌ |
| `/bd` | BLE device scan | ✅ | ❌ | ❌ | ❌ |
| `/bs` | BLE device status | ✅ | ❌ | ❌ | ❌ |
| `/bc` | BLE device clear | ✅ | ❌ | ❌ | ❌ |

> ¹ Requires `OS_ENABLE_ZIGBEE` build flag  
> ² Requires `ENABLE_MATTER` build flag

### Sensor Type Availability

| Sensor Type | Description | ESP32 | ESP32-C5 | ESP8266 | OSPi/Linux |
|-------------|-------------|:-----:|:--------:|:-------:|:----------:|
| 1–9 | RS485/Modbus | ✅ | ✅ | ✅ | ✅ |
| 10–49 | ASB (Analog Sensor Board) | ✅ | ✅ | ✅ | ❌ |
| 50–54 | OSPI analog inputs | ❌ | ❌ | ❌ | ✅ |
| 60–61 | FYTA cloud sensors | ✅ | ✅ | ✅ | ✅ |
| 90 | MQTT subscription | ✅ | ✅ | ✅ | ✅ |
| 95 | ZigBee (native) | ❌ | ✅ | ❌ | ❌ |
| 95 | ZigBee (via Zigbee2MQTT/MQTT) | ✅ | ✅ | ✅ | ✅ |
| 96 | BLE sensor | ✅ | ❌ | ❌ | ✅³ |
| 100 | Remote OS sensor | ✅ | ✅ | ✅ | ✅ |
| 101–110 | Weather service | ✅ | ✅ | 

---

## Next: [[en/Modbus-Sensoren|Modbus Sensors]] | [[en/FYTA-Sensoren|FYTA Sensors]] | [[en/MQTT-Sensor|MQTT Sensor]] | [[en/Remote-Sensor|Remote Sensor]]
