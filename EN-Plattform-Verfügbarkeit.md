# Platform Availability

This page provides an overview of which OpenSprinkler features are available on which hardware platform.

---

## Platforms

| Abbreviation | Platform | MCU | Build environment | Description |
|:-------|:----------|:----|:-------------------|:-------------|
| **ESP32-C5 Zigbee** | ESP32-C5 | RISC-V | `esp32-c5-zigbee` | Latest upgrade board with WiFi 6, Zigbee, BLE, RainMaker |
| **ESP32-C5 Matter** | ESP32-C5 | RISC-V | `esp32-c5-matter` | Same as above, but with Matter instead of Zigbee |
| **ESP8266** | ESP8266 | Xtensa LX106 | `os3x_esp8266` | OpenSprinkler v3.0–3.3 (D1 Mini) |
| **OSPi** | Linux (Raspberry Pi) | ARM | `linux` | OpenSprinkler Pi, RPi-based |

---

## Core Features

| Feature | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Irrigation control** (zones, programs, schedules) | ✅ | ✅ | ✅ | ✅ |
| **Web interface** (HTTP) | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** (TLS encrypted) | ✅ | ✅ | ❌ | ❌ |
| **Let's Encrypt / ACME** (automatic certificates) | ✅ | ✅ | ❌ | ❌ |
| **OTC remote access** (OpenThings Cloud) | ✅ | ✅ | ✅ | ✅ |
| **OLED display** (128×64, I2C) | ✅ | ✅ | ✅ | ✅ |
| **3-button control** | ✅ | ✅ | ✅ | ✅ |
| **Logging** (flash/file system) | ✅ | ✅ | ✅ | ✅ |
| **MCP server** (built-in, `/mcp`) | ✅ | ✅ | ✅ | ✅ |
| **Maximum zones** | 72 | 72 | 72 | 200 |

---

## Connectivity

| Feature | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **2.4 GHz WiFi** | ✅ WiFi 6 | ✅ WiFi 6 | ✅ WiFi 4 | ✅ (via RPi) |
| **5 GHz WiFi** | ✅ WiFi 6 | ✅ WiFi 6 | ❌ | ✅ (via RPi) |
| **Ethernet** (W5500) | ✅ | ✅ | ✅ | ✅ (via RPi) |
| **Bluetooth Low Energy (BLE)** | ✅ | ✅ | ❌ | ✅ (via RPi Bluetooth) |
| **Zigbee** (IEEE 802.15.4) | ✅ | ❌ | ❌ | ❌ |
| **AP mode** (access point for setup) | ✅ | ✅ | ✅ | ❌ |
| **PSRAM** | ✅ (8 MB) | ✅ (8 MB) | ❌ | — (system RAM) |

---

## Smart Home Integration

| Feature | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **MQTT** (PubSubClient / Mosquitto) | ✅ | ✅ | ✅ | ✅ |
| **Email notifications** | ✅ | ✅ | ✅ | ✅ |
| **IFTTT** (Webhooks) | ✅ | ✅ | ✅ | ✅ |
| **InfluxDB** | ✅ | ✅ | ✅ | ✅ |
| **Matter** (Apple Home, Google Home native) | ❌ | ✅ | ❌ | ❌ |
| **ESP RainMaker** (Alexa, Google Home) | ✅ | ✅ | ❌ | ❌ |
| **Zigbee devices** (sensors, actuators) | ✅ ¹ | ❌ | ❌ | ❌ |
| **Notification events** (17 events) | ✅ | ✅ | ✅ | ✅ |

> ¹ Zigbee sensors require an **Ethernet connection**, because WiFi and Zigbee share the same 2.4 GHz band.

---

## Sensors

| Sensor type | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:-----------|:---:|:---:|:---:|:---:|
| **Rain / soil moisture sensor** (SN1/SN2, binary) | ✅ | ✅ | ✅ | ✅ |
| **Flow sensor** (SN1) | ✅ | ✅ | ✅ | ✅ |
| **Program switch** (SN1/SN2) | ✅ | ✅ | ✅ | ✅ |
| **RS485/Modbus sensors** (Truebner SMT100, TH100 etc.) | ✅ | ✅ | ✅ | ✅ |
| **ASB Analog Extension Board** (ADS1115, x8 channels) | ✅ | ✅ | ✅ | ❌ ² |
| **OSPi analog inputs** (PCF8591 / ADS1115) | ❌ | ❌ | ❌ | ✅ |
| **FYTA cloud sensors** | ✅ | ✅ | ✅ | ✅ |
| **MQTT sensors** (subscribed external values) | ✅ | ✅ | ✅ | ✅ |
| **Remote sensors** (from another OpenSprinkler) | ✅ | ✅ | ✅ | ✅ |
| **BLE sensors** (Bluetooth Low Energy) | ✅ | ✅ | ❌ | ✅ |
| **Zigbee sensors** | ✅ ¹ | ❌ | ❌ | ❌ |
| **Weather service sensors** (temperature, humidity, precipitation) | ✅ | ✅ | ✅ | ✅ |
| **Internal temperature** (chip temperature) | ✅ | ✅ | ❌ | ✅ |
| **Custom sensor** (User Defined, ASB) | ✅ | ✅ | ✅ | ❌ ² |
| **Sensor groups & monitors** | ✅ | ✅ | ✅ | ✅ |

> ² OSPi has its own analog inputs via PCF8591/ADS1115. The ASB board is designed for ESP-based controllers.

---

## Weather & Irrigation Adjustment

| Feature | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **% watering** (manual) | ✅ | ✅ | ✅ | ✅ |
| **Zimmerman method** | ✅ | ✅ | ✅ | ✅ |
| **ETo (Evapotranspiration)** | ✅ | ✅ | ✅ | ✅ |
| **Multi-day average** (interval programs) | ✅ | ✅ | ✅ | ✅ |
| **Weather restrictions** (rain, temperature, CA rule) | ✅ | ✅ | ✅ | ✅ |
| **Weather data providers** (Apple, OpenMeteo, AccuWeather, WU, DWD) | ✅ | ✅ | ✅ | ✅ |

---

## Power Supply & Hardware

| Feature | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 < v3.4 | ESP8266 v3.4 | OSPi |
|:---------|:---:|:---:|:---:|:---:|:---:|
| **AC operation** (24VAC) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **DC operation** (6–24VDC) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Latch operation** (latching valves) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **USB-C Power Delivery (PD/PPS/AVS)** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Current measurement** (under/overcurrent) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **RF transmitter** (433/315 MHz) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Expansion boards** (expanders) | ✅ (up to 72) | ✅ (up to 72) | ✅ (up to 72) | ✅ (up to 72) | ✅ (up to 200) |

---

## Virtual Stations (Zone Types)

| Zone type | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Standard** (physical output) | ✅ | ✅ | ✅ | ✅ |
| **RF** (433/315 MHz wireless outlets) | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (IP)** | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (OTC)** | ✅ | ✅ | ✅ | ✅ |
| **GPIO** | ✅ | ✅ | ✅ | ✅ |
| **HTTP** | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** | ✅ | ✅ | ❌ | ❌ |

---

## Firmware Update

| Feature | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **OTA update** (via web UI) | ✅ | ✅ | ✅ | ❌ ³ |
| **OTA update** (manual, file upload) | ✅ | ✅ | ✅ | ❌ ³ |
| **Dual OTA partitions** (rollback protection) | ✅ | ✅ | ❌ | — |
| **Update via script** (SSH/Shell) | ❌ | ❌ | ❌ | ✅ |

> ³ OSPi updates are done via the command line (`build.sh` / Git pull) instead of the web UI.

---

## Build System & Development

| Property | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:------------|:---:|:---:|:---:|:---:|
| **Build system** | PlatformIO | PlatformIO | PlatformIO | PlatformIO / `build.sh` |
| **Framework** | Arduino (ESP-IDF) | Arduino (ESP-IDF) | Arduino | Native (g++) |
| **Flash size** | 8 MB | 8 MB | 4 MB | — (SD card) |
| **LTO** (Link-Time Optimization) | ✅ | ✅ | ❌ | ❌ |
| **Debug mode** (`ENABLE_DEBUG`) | ✅ | ✅ | ✅ | ✅ |
| **Docker build** | ❌ | ❌ | ❌ | ✅ |

---

## Legend

| Symbol | Meaning |
|:------:|:----------|
| ✅ | Available and supported |
| ❌ | Not available on this platform |
| — | Not applicable (platform architecture differs) |

---

## Notes

- **ESP32-C5 Zigbee vs. Matter:** Only **one** of the two protocols can be active at a time, because both use the same IEEE 802.15.4 radio. The desired variant must be selected when installing the firmware.
- **BLE on OSPi:** Uses the Raspberry Pi Bluetooth stack (`libbluetooth`), not the ESP32 BLE stack.
- **MQTT on OSPi:** Uses the native `libmosquitto` library instead of PubSubClient (Arduino).
- **InfluxDB on OSPi:** Uses the C++ implementation (`influxdb-cpp`) instead of the Arduino library.
- **Zigbee + WiFi coexistence:** On the ESP32-C5, WiFi and Zigbee share the 2.4 GHz radio module. Therefore, **an Ethernet connection** is required for Zigbee sensors. During BLE scans, Zigbee PTI (Packet Traffic Information) is reduced to minimize interference.
- **PSRAM:** Only ESP32-C5-based controllers have external PSRAM (8 MB), which is used for larger buffers (web pages, OTF, Zigbee DB).

---

## Next

- [[EN-Optionen|Options]] – All controller settings in detail
- [[EN-Installation|Installation]] – Hardware and wiring
- [[EN-ESP32-Upgrade|ESP32 Upgrade]] – Upgrade to ESP32-C5
- [[EN-Benachrichtigungs-Ereignisse|Notification Events]] – All 17 notification events
- [[EN-API-Referenz|API Reference]] – REST API documentation

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
