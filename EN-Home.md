# OpenSprinkler Firmware — Wiki

![OpenSprinkler](https://opensprinkler.com/wp-content/uploads/2012/06/os-logo.png)

## 🌍 Sprache / Language

| Sprache | Startseite |
|---------|------------|
| Deutsch | [[DE-Bedienoberfläche#bedienoberfläche|Deutsch]] |
| English | [[EN-Bedienoberfläche#user-interface|English]] |
| Français | [[FR-Bedienoberfläche#interface-utilisateur|Français]] |
| Italiano | [[IT-Bedienoberfläche#interfaccia-utente|Italiano]] |

**Start here:** [[EN-Bedienoberfläche#user-interface|User Interface]]

Welcome to the official wiki for the **OpenSprinkler Firmware** project by [OpenSprinklerShop](https://opensprinklershop.de).

OpenSprinkler is an open-source, web-based irrigation controller designed as a full-featured replacement for traditional sprinkler timers. The device offers an intuitive web interface, remote access, weather-based irrigation adjustments, and extensive integration options for home automation systems.

---

## 📚 Wiki Overview

### Getting started

| Page | Description |
|-------|-------------|
| [[EN-So-funktionierts|How It Works]] | Overview: use cases, requirements, and step-by-step setup |
| [[EN-Schnellstart|Quick Start]] | Connect the device, set up Wi-Fi, and get it running (15 minutes) |
| [[EN-Installation|Installation]] | Detailed hardware installation: wiring, expanders, Ethernet module |
| [[EN-WLAN-Einrichtung|Wi-Fi Setup]] | Configure Wi-Fi, connect the Ethernet module, set a static IP |
| [[EN-Firmware-Update|Firmware Update]] | Over-the-air (OTA) firmware updates for all hardware variants |

### Operation

| Page | Description |
|-------|-------------|
| [[EN-Bedienoberfläche|User Interface]] | Overview of the web UI, LCD display, and button controls |
| [[EN-Programme|Programs]] | Create irrigation programs, schedules, and weather corrections |
| [[EN-Optionen|Options]] | Detailed overview of all controller settings |
| [[EN-Benachrichtigungs-Ereignisse|Notification Events]] | All 17 configurable notification events (MQTT, email, IFTTT) |

### Sensors & extensions

| Page | Description |
|-------|-------------|
| [[EN-Analog-Sensor-API|Analog Sensor API]] | Analog sensors, ASB board, Modbus RS485 – full API documentation |
| [[EN-Modbus-Sensoren|Modbus Sensors]] | Truebner SMT100, Aquaflex, TH100, and other Modbus soil moisture sensors |
| [[EN-Truebner-FAQ|Truebner Sensor FAQ]] | Troubleshooting for Truebner sensors: cables, voltage, interfaces |
| [[EN-FYTA-Sensoren|FYTA Sensors]] | Set up and integrate FYTA cloud plant sensors |
| [[EN-MQTT-Sensor|MQTT Sensor]] | Configure an MQTT sensor and receive data |
| [[EN-Remote-Sensor|Remote Sensor]] | Integrate remote OpenSprinkler sensors and relay states |

### Integration & API

| Page | Description |
|-------|-------------|
| [[EN-API-Referenz|API Reference]] | Full REST API documentation for custom integrations |
| [[EN-MCP-Server|MCP Server]] | AI integration (GitHub Copilot, Claude) via the Model Context Protocol |
| [[EN-RainMaker|RainMaker]] | ESP RainMaker / Alexa / Google Home integration |
| [[EN-Heimautomatisierung|Home Automation]] | Overview of all home automation integrations (MQTT, HA, Node-RED, IFTTT) |
| [[EN-OpenHAB|OpenHAB]] | Set up the OpenHAB binding for OpenSprinkler |

### Reference

| Page | Description |
|-------|-------------|
| [[EN-Plattform-Verfügbarkeit|Platform Availability]] | Which features are available on which hardware (ESP32-C5, ESP8266, OSPi) |

### Help & reference

| Page | Description |
|-------|-------------|
| [[EN-FAQ|FAQ]] | Frequently asked questions – pre-purchase, installation, operation |
| [[EN-Troubleshooting|Troubleshooting]] | Diagnostics and step-by-step solutions |
| [[EN-CHANGELOG|CHANGELOG]] | Firmware version history |

---

## Hardware variants

| Model | Description | Image |
|--------|-------------|------|
| **OpenSprinkler v3.4** | Latest version with USB-C (DC model), compact enclosure (125×79×25 mm) | ![v3.4](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg) |
| **OpenSprinkler v3.0–3.3** | Proven design, 140×56×33 mm, barrel-jack connector | ![v3.0–3.3](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg) |
| **OpenSprinkler Pi (OSPi)** | Raspberry Pi based, expandable up to 200 zones | ![OSPi](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg) |

### Power models (v3.x)

| Model | Power supply | Valve types | Special feature |
|--------|--------------------|-----------|-----------| 
| **AC** | 24VAC transformer (orange/red) | Standard 24VAC valves, pump relays | Easiest replacement for existing 24VAC wiring |
| **DC** | 6–24VDC (barrel jack / USB-C) | 24VAC + DC valves (non-latching) | Flexible, grid-independent, solar-ready |
| **Latch** | 6–24VDC (barrel jack) | Latching valves only (polarized) | For latching solenoids with very low holding current |

---

## Technical specs (quick overview)

| Property | OpenSprinkler v3.x | OpenSprinkler Pi (OSPi) |
|------------|-------------------|------------------------|
| Number of zones | 8 (expandable to 72) | 8 (expandable to 200) |
| Connectivity | 2.4 GHz Wi-Fi + optional LAN | Raspberry Pi (Wi-Fi/LAN) |
| Sensor ports | 2 × SN (rain, soil, flow, switch) | 2 × SN |
| LCD/buttons | 128×64 OLED, 3 buttons | 128×64 OLED, 3 buttons |
| Firmware update | Over-the-air (OTA) | Script/network |
| Power consumption | 0.5–0.9 W | 0.5 W + RPi |
| Dimensions v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Useful links

| Link | Description |
|------|-------------|
| [opensprinklershop.de](https://opensprinklershop.de) | Official store for Germany/Europe |
| [opensprinkler.com](https://opensprinkler.com) | Manufacturer website |
| [GitHub Repository](https://github.com/opensprinklershop/OpenSprinkler-Firmware) | Firmware source code |
| [Support Portal](https://support.openthings.io) | Official support |
| [Community Forum](https://opensprinkler.com/forums/) | User forum |
| [API Documentation](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) | REST API reference (English) |
| [Video Tutorials](https://openthings.freshdesk.com/support/solutions/articles/5000860920) | Introductory videos |
