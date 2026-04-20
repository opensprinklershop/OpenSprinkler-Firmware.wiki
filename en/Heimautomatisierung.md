# Home Automation – Integration Overview

> OpenSprinkler can be integrated into various home automation systems. This page provides an overview of all supported integration types.

---

## Overview of Integration Options

| Integration | Method | Complexity | Description |
|-------------|---------|-------------|-------------|
| **MQTT** | Built in | Easy | Native MQTT support for events and commands |
| **Home Assistant** | MQTT or HA integration | Easy | Official HA integration support |
| **OpenHAB** | Binding | Medium | OpenHAB 1.x binding + modern alternative |
| **Node-RED** | HTTP API / MQTT | Easy | Flexible flow-based automation tool |
| **IFTTT** | Webhooks | Easy | Simple web-based automation |
| **Alexa / Google Home** | ESP RainMaker | Medium | Voice control via Amazon/Google |
| **REST API** | HTTP | For developers | Complete API for custom integrations |

---

## MQTT Integration

OpenSprinkler supports **MQTT natively**. The controller can publish irrigation events to an MQTT broker and receive control commands over MQTT.

### Configure MQTT

1. **Edit Options** (`Alt+O`) → **Integration** → **MQTT**.
2. Enter the following parameters:

| Parameter | Description | Example |
|-----------|-------------|---------|
| **Broker Host** | IP or hostname of the MQTT broker | `192.168.1.10` |
| **Broker Port** | MQTT port | `1883` |
| **Username** | MQTT authentication (optional) | `mqttuser` |
| **Password** | MQTT password (optional) | `secret` |
| **Client ID** | Unique ID for the controller | `opensprinkler_01` |

3. Choose **notification events**: which events should be published?
   - Program start/stop
   - Zones on/off
   - Rain delay
   - Sensor trigger changes
   - Flow rate

### MQTT Topics

OpenSprinkler publishes to the following topics (default prefix: `opensprinkler/`):

| Topic | Content | Direction |
|-------|--------|---------|
| `opensprinkler/availability` | `online` / `offline` | Publish |
| `opensprinkler/station/N` | `1` (on) / `0` (off) for zone N | Publish |
| `opensprinkler/sensor/1` | Sensor 1 status | Publish |
| `opensprinkler/raindelay` | Rain delay active/inactive | Publish |
| `opensprinkler/flowrate` | Flow rate (with flow sensor) | Publish |

> **Note**: The exact topics depend on the firmware version. Details are available in [[en/API-Referenz|API Reference]].

---

## Home Assistant (HA) Integration

### Method 1: Official HA Integration (recommended)

OpenSprinkler is supported natively by Home Assistant:

1. In Home Assistant: **Settings → Devices & Services → Add Integration**.
2. Search for and select **"OpenSprinkler"**.
3. Enter the controller's IP address and password.
4. All zones, programs, and sensors appear automatically as HA entities.

The official integration allows:
- Manually turning zones on/off
- Starting programs
- Setting a rain delay
- Monitoring sensor status
- Creating automations

### Method 2: MQTT Integration

If the native integration is not available or more flexibility is desired:

```yaml
# configuration.yaml (example)
switch:
  - platform: mqtt
    name: "Irrigation Zone 1"
    state_topic: "opensprinkler/station/0"
    command_topic: "opensprinkler/station/0/set"
    payload_on: "1"
    payload_off: "0"

sensor:
  - platform: mqtt
    name: "Rain Sensor"
    state_topic: "opensprinkler/sensor/1"
    value_template: "{{ value }}"
```

### Automation Example

```yaml
# Stop irrigation automatically when it rains
automation:
  - alias: "Stop Irrigation When It Rains"
    trigger:
      platform: state
      entity_id: sensor.opensprinkler_rain_sensor
      to: "1"
    action:
      service: opensprinkler.stop_all_stations
```

---

## Node-RED Integration

Node-RED is a visual flow-based programming tool that is ideal for controlling OpenSprinkler.

### Via HTTP API

```json
// Flow example: turn on zone 1 for 5 minutes
[
    {
        "id": "start-zone",
        "type": "http request",
        "method": "GET",
        "url": "http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300",
        "name": "Start Zone 1 (5 min)"
    }
]
```

**API parameters**:
- `pw`: MD5 hash of the password
- `sid`: Zone ID (0-based)
- `en`: `1` = on, `0` = off
- `t`: Run time in seconds

### Via MQTT

Node-RED MQTT nodes can subscribe and publish directly to OpenSprinkler topics. This is the most flexible method for complex automations.

### Example: Irrigation Schedule with Weather Check

```
[Inject: Daily 7 AM] 
  → [HTTP: Query weather API]
  → [Function: Check rain]
  → [If no rain: HTTP API start zone]
  → [Delay 10 min]
  → [HTTP API stop zone]
  → [MQTT: Publish status]
```

---

## OpenHAB Integration

Full instructions: [[en/OpenHAB|OpenHAB]]

**Short version**:
- **OpenHAB 1.x**: legacy binding with `openhab.cfg` configuration
- **OpenHAB 2.x+**: modern binding installable via the OpenHAB UI
- Supports GPIO mode (direct OSPi) and HTTP mode (via REST API)

---

## IFTTT Integration

OpenSprinkler supports **IFTTT Webhooks** for simple web-based automations.

### Configuration

1. **Edit Options → Integration → IFTTT** → enter the Webhooks API key.
2. Create an IFTTT applet with the trigger **"Webhooks → Receive a web request"**.
3. Choose an event name that matches OpenSprinkler.

### Example Use Cases

- Send an irrigation notification to a smartphone
- Log irrigation starts (for example in Google Sheets)
- If rain is forecast → disable irrigation

---

## Alexa & Google Home (via ESP RainMaker)

OpenSprinkler supports **ESP RainMaker** for integration with Amazon Alexa and Google Home.

Full instructions: [[en/RainMaker|RainMaker]]

**Quick start**:
1. Configure **Options → Integration → RainMaker**.
2. Install the ESP RainMaker app and link the controller.
3. In the Alexa or Google Home app, enable the RainMaker skill.
4. Voice commands such as **"Alexa, start zone 1"** are now possible.

---

## REST API for Custom Integrations

OpenSprinkler provides a complete REST API for developers:

```bash
# Get all data
GET http://192.168.1.122/ja?pw=HASH

# Start zone 1 for 5 minutes
GET http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300

# Stop all zones
GET http://192.168.1.122/cv?pw=HASH&rsn=1

# Start program 1
GET http://192.168.1.122/mp?pw=HASH&pid=0&uwt=0
```

Complete API documentation: [[en/API-Referenz|API Reference]].

---

## MCP Server for AI Integration

OpenSprinkler supports the **Model Context Protocol (MCP)** for integration with AI assistants such as GitHub Copilot and Claude.

Full instructions: [[en/MCP-Server|MCP Server]].

---

## Tips and Best Practices

| Tip | Description |
|------|-------------|
| **MQTT for real time** | MQTT is best for real-time events and fast status updates. |
| **HTTP API for commands** | For direct control commands (start/stop zone), the HTTP API is often simpler. |
| **Security** | For remote access, always use HTTPS or a secure tunnel (VPN/OTC). |
| **Password hash** | The API uses the MD5 hash of the password – never store the plain-text password in scripts. |
| **DHCP reservation** | Assign the controller a fixed IP via DHCP reservation so integrations do not break after IP changes. |

---

## Next

- [[en/OpenHAB|OpenHAB]] – Detailed OpenHAB binding configuration
- [[en/RainMaker|RainMaker]] – Alexa/Google Home via ESP RainMaker
- [[en/MCP-Server|MCP Server]] – AI integration (GitHub Copilot, Claude)
- [[en/API-Referenz|API Reference]] – Complete REST API documentation
- [[en/MQTT-Sensor|MQTT Sensor]] – Configure MQTT sensors
