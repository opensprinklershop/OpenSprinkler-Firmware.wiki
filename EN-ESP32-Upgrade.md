# ESP32 Upgrade Board

The **ESP32-C5 Upgrade Board** from OpenSprinklerShop lets you replace the original ESP8266 processor module in an **OpenSprinkler 3.2 or 3.3** with a powerful ESP32-C5 module — turning the proven irrigation controller into a modern, connected control platform.

> ⚠️ **Compatibility:** The upgrade board fits **only** the **OpenSprinkler v3.2 and v3.3**. It is **not** compatible with OpenSprinkler v3.4 (which already comes with more powerful hardware from the factory).

[![ESP32 vs ESP8266 comparison](https://osshop.b-cdn.net/wp-content/uploads/2026/03/IMG_20260315_185538-600x800.avif)](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
*Comparison: ESP8266 (bottom) and ESP32-C5 upgrade board (top, installed)*

---

## Why Upgrade?

The original **ESP8266** in OpenSprinkler 3.x is proven and reliable — but it reaches its limits with modern requirements:

| Feature | ESP8266 (original) | ESP32-C5 (upgrade) |
|---------|-------------------|-------------------|
| Wi-Fi | 2.4 GHz (WiFi 4) | 2.4 + 5 GHz (**WiFi 6**) |
| Bluetooth | ❌ | ✅ BLE (sensor reading) |
| ZigBee | ❌ | ✅ Hub + Client |
| Matter | ❌ | ✅ experimental |
| Alexa / Google Home | limited | ✅ via ESP RainMaker |
| Flash memory | 4 MB | **16 MB** (+12 MB) |
| AI integration (MCP) | ❌ | ✅ built in |
| Future-proofing | limited | ✅ high |

> The ESP32 upgrade board is **100% API-compatible** — all existing apps, programs, and configurations continue to work exactly as before after the swap.

---

## Features in Detail

### 🌐 WiFi 6 (2.4 + 5 GHz)

The ESP32-C5 module supports **WiFi 6** on both frequency bands. This makes the Wi-Fi connection more stable and future-proof, especially in environments with many connected devices.

### 📡 ZigBee

Two operating modes:

- **ZigBee hub mode**: OpenSprinkler becomes the ZigBee coordinator and can manage ZigBee sensors and devices directly. Requires an **Ethernet connection** (W5500 module), because the Wi-Fi radio is used for ZigBee.
- **ZigBee client mode**: OpenSprinkler joins an existing ZigBee network as a device (for example a Home Assistant ZigBee hub). Wi-Fi remains available.

### 🔵 Bluetooth BLE

BLE sensors (for example soil moisture sensors and temperature tags) can be read directly — without an additional gateway.

### 🏠 Matter (experimental)

Matter enables direct integration with **Apple Home**, **Google Home**, **Amazon Alexa**, and other Matter-compatible smart-home platforms. All zones and sensor data can be controlled and read through the Matter interface.

> ⚠️ Since ZigBee and Matter are both based on **IEEE 802.15.4**, only **one technology can be active at a time**. Matter can also be disabled completely.

### 🗣️ ESP RainMaker (Alexa & Google Home)

With **ESP RainMaker**, OpenSprinkler connects natively to Amazon Alexa and Google Home — without a third-party cloud or IFTTT workarounds.

More information: [[EN-RainMaker|RainMaker]]

### 🤖 AI Integration (MCP)

The integrated **MCP endpoint** (`/mcp`) enables direct control by AI assistants such as GitHub Copilot or Claude.

More information: [[EN-MCP-Server|MCP Server]]

---

## Installation

### Requirements

- OpenSprinkler **v3.2** or **v3.3** (with ESP8266)
- Small Phillips screwdriver
- Anti-static work environment recommended

### Step by Step

1. **Back up the configuration**: Menu → Export configuration (create a JSON backup!)
2. **Turn off the controller** and disconnect power
3. Open the controller (screws on the case lid)
4. Carefully pry the **ESP8266 module** out of the socket (pull evenly and flat)
5. Insert the **ESP32-C5 upgrade board** into the socket — make sure the orientation is correct (pay attention to the notch/marking)
6. Close the case and reconnect power
7. The controller starts automatically in **AP mode** (new Wi-Fi network `OS_xxxxxx` appears)
8. Set up Wi-Fi: open `192.168.4.1` in the browser → enter SSID + password
9. Restore the configuration: Menu → Import configuration

### Choose Firmware

After installation, the appropriate firmware variant can be selected:

| Firmware Variant | Description |
|------------------|-------------|
| `firmware_zigbee.bin` | ZigBee (hub or client) + BLE |
| `firmware_matter.bin` | Matter (experimental) + BLE |

Firmware update: [[EN-Firmware-Update|Firmware Update]]

---

## Comparison: ESP32 Upgrade vs. OSPi

| | ESP32 Upgrade | OSPi (Raspberry Pi) |
|-|--------------|-------------------|
| Form factor | Compact (directly inside OpenSprinkler) | Separate RPi system |
| Power consumption | Very low | Higher (Linux system) |
| Smart home | RainMaker, Matter, ZigBee | Via add-ons (OpenHAB, HASS) |
| Maintenance | No Linux maintenance | Linux updates required |
| Zones | Up to 72 | Up to 200 |
| Setup | Simple (plug & play) | Technically demanding |

> 💡 **Recommendation:** If you want a compact, energy-efficient solution with modern smart-home features and do not want to administer a Raspberry Pi, the ESP32 upgrade board is the ideal choice.

---

## Product & Sources

- 🛒 [ESP32 Board for OpenSprinkler 3.3 — Upgrade](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
- 📝 [Upgrade board blog article](https://opensprinklershop.de/2026/04/06/upgrade-board/)

---

## Next: [[EN-Installation|Installation]] | [[EN-Firmware-Update|Firmware Update]] | [[EN-RainMaker|RainMaker]] | [[EN-MCP-Server|MCP Server]]
