# MCP Server — AI Integration for OpenSprinkler

The OpenSprinkler MCP (Model Context Protocol) server allows AI assistants such as **GitHub Copilot**, **Claude**, and **ChatGPT** to query and control your irrigation system directly.

---

## Two Operating Modes

### 1. Built-in Firmware MCP (ESP32 only)

The ESP32 firmware contains a built-in MCP HTTP endpoint directly on the device:

```
POST http://<controller-ip>/mcp
Content-Type: application/json
```

**Advantages:** No Node.js required, no separate process — the AI communicates directly with the controller via HTTP (streamable HTTP transport, JSON-RPC 2.0).

**Available tools (10):** `get_all`, `get_controller_variables`, `get_options`, `get_stations`, `get_station_status`, `get_programs`, `get_debug`, `manual_station_run`, `change_controller_variables`, `pause_queue`

### 2. External Node.js MCP Server (all platforms)

The Node.js server under `tools/mcp-server/` exposes the **complete REST API** (40+ tools) via stdio transport.

**Advantages:** Complete coverage of all API endpoints, including sensors, programs, monitors, and adjustments.

---

## Setup

### Requirements

- **Node.js** ≥ 18
- A reachable **OpenSprinkler controller** on the network

### Installation

```bash
cd tools/mcp-server
npm install
npm run build
```

### Configuration in VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "opensprinkler": {
      "type": "stdio",
      "command": "node",
      "args": ["tools/mcp-server/dist/index.js"],
      "env": {
        "OS_BASE_URL": "http://<CONTROLLER-IP>",
        "OS_PASSWORD_HASH": "<MD5-HASH>"
      }
    }
  }
}
```

### Configuration in Claude Desktop

Add this to `~/.config/claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "opensprinkler": {
      "command": "node",
      "args": ["/full/path/to/tools/mcp-server/dist/index.js"],
      "env": {
        "OS_BASE_URL": "http://<CONTROLLER-IP>",
        "OS_PASSWORD_HASH": "<MD5-HASH>"
      }
    }
  }
}
```

### Calculate the Password Hash

```bash
echo -n "your_admin_password" | md5sum | awk '{print $1}'
```

---

## Available Tools

### Read Tools (Queries)

| Tool | Endpoint | Description |
|------|----------|--------------|
| `get_all` | `/ja` | All data (variables, options, stations, status, programs) |
| `get_controller_variables` | `/jc` | Device time, rain delay, flow, queue, MQTT/OTC |
| `get_options` | `/jo` | Firmware version, time zone, network configuration, sensors |
| `get_stations` | `/jn` | Station names, master ops, rain/sensor ignore flags |
| `get_station_status` | `/js` | Current on/off status of all stations |
| `get_programs` | `/jp` | All programs: schedules, durations, flags, names |
| `get_special_stations` | `/je` | RF, remote, GPIO, HTTP/HTTPS, OTC stations |
| `get_log` | `/jl` | Irrigation log (time range or history window) |
| `get_debug` | `/db` | Build info, heap, flash, WiFi RSSI, PSRAM |
| `get_sensors` | `/sl` | All configured sensors with current values |
| `get_sensor_values` | `/sg` | Sensor values (optionally filtered by sensor number) |
| `get_sensor_log` | `/so` | Sensor log data (JSON/CSV, time range) |
| `get_sensor_types` | `/sf` | Available sensor types |
| `list_adjustments` | `/se` | Sensor-based program adjustments |
| `list_monitors` | `/ml` | Sensor monitors (threshold triggers) |
| `get_ieee802154_config` | `/ir` | IEEE 802.15.4 radio configuration (ESP32-C5) |
| `get_zigbee_devices` | `/zg` | ZigBee device list (ESP32-C5) |
| `get_zigbee_status` | `/zs` | ZigBee radio status (ESP32-C5) |
| `get_ble_devices` | `/bd` | BLE device scan/list (ESP32) |
| `get_rainmaker_status` | `/rk` | ESP RainMaker status (ESP32) |
| `backup_sensor_config` | `/sx` | Export sensor/adjustment/monitor configuration |
| `get_system_resources` | `/du` | System memory and storage usage |

### Write / Control Tools

#### Program Management

| Tool | Endpoint | Description |
|------|----------|--------------|
| `change_program` | `/cp` | Create or modify irrigation programs |
| `delete_program` | `/dp` | Delete program(s) |
| `move_program_up` | `/up` | Reorder a program in the list |
| `manual_program_start` | `/mp` | Manually start a saved program |

#### Station Control

| Tool | Endpoint | Description |
|------|----------|--------------|
| `manual_station_run` | `/cm` | Open/close a station manually |
| `run_once` | `/cr` | Run a one-time program with custom durations |
| `change_station` | `/cs` | Change station names and attributes |

#### Controller Management

| Tool | Endpoint | Description |
|------|----------|--------------|
| `change_controller_variables` | `/cv` | Enable/disable, rain delay, reboot |
| `change_options` | `/co` | Time zone, network, sensors, master stations |
| `pause_queue` | `/pq` | Pause/resume the irrigation queue |

#### Sensor Configuration

| Tool | Endpoint | Description |
|------|----------|--------------|
| `configure_sensor` | `/sc` | Add/change/delete sensors |
| `read_sensor_now` | `/sr` | Trigger an immediate sensor read |
| `configure_adjustment` | `/sb` | Configure sensor-based program adjustment |
| `configure_monitor` | `/mc` | Configure a sensor threshold monitor |

#### System

| Tool | Endpoint | Description |
|------|----------|--------------|
| `set_password` | `/sp` | Change the device password |
| `change_script_urls` | `/cu` | Change UI/weather script URLs |
| `delete_log` | `/dl` | Delete log data |

---

## AI-Assisted Program Creation

An AI assistant can create complete irrigation programs from natural-language requests.

### How It Works

1. The AI calls `get_stations` → learns station names and count
2. The AI calls `get_options` → learns time zone, sunrise/sunset settings
3. The AI calls `get_programs` → sees existing programs (conflict avoidance)
4. The AI calls `change_program` with `pid=-1` → creates a new program

### Program Encoding

The `change_program` tool uses this format:

```
v=[flag, days0, days1, [start0,start1,start2,start3], [duration0,duration1,...]]
```

#### Flag Bits

| Bit | Meaning |
|-----|-----------|
| 0 | Enabled (1=on) |
| 1 | Use weather adjustment (1=yes) |
| 2-3 | Restriction: 0=none, 1=odd days, 2=even days |
| 4-5 | Schedule type: 0=weekly, 1=one-time, 2=monthly, 3=interval |
| 6 | Start-time type: 0=repeating, 1=fixed times |
| 7 | Enable date range |

#### Day Encoding

- **Weekly:** days0 = weekday bitmask (Bit0=Mon, Bit1=Tue, … Bit6=Sun)
- **Interval:** days0 = remainder, days1 = interval in days
- **Monthly:** days0 = day of month (1–31, 32=last day)

#### Start Time

- Minutes since midnight (0–1439)
- Sunrise: Bit14 set, Bit12=sign, Bits 0–11=offset
- Sunset: Bit13 set, Bit12=sign, Bits 0–11=offset

### Example

User says: *"Water the lawn (station 0) and the flower beds (station 1) every morning at 6 AM, 15 and 20 minutes, Mon–Fri, with weather adjustment"*

```json
{
  "pid": -1,
  "name": "Morning Irrigation",
  "v": "[67,31,0,[360,-1,-1,-1],[900,1200,0,0,0,0,0,0]]"
}
```

- `flag=67` (enabled + weather + fixed start times)
- `days0=31` (Mon–Fri)
- `start0=360` (6:00 AM)
- `duration0=900` (15 min), `duration1=1200` (20 min)

---

## Sensor-Based Program Adjustments

Automatically scale irrigation duration using live sensor values.

### Adjustment Types

| Type | Name | Behavior |
|-----|------|-----------|
| 1 | LINEAR | Linear interpolation: sensor min→max is mapped to factor1→factor2 |
| 2 | DIGITAL_MIN | If sensor ≤ min: factor1, otherwise: factor2 |
| 3 | DIGITAL_MAX | If sensor ≥ max: factor2, otherwise: factor1 |
| 4 | DIGITAL_MINMAX | If sensor ≤ min OR ≥ max: factor1, otherwise: factor2 |

### Linear Formula (Type 1)

The factor values are irrigation multipliers (1.0 = 100%, 0.5 = 50%, 2.0 = 200%).

If factor1 > factor2 (decreasing): `Result = (max - Sensor) / (max - min) × (factor1 - factor2) + factor2`

If factor1 < factor2 (increasing): `Result = (Sensor - min) / (max - min) × (factor2 - factor1) + factor1`

### Example: Less Watering in Wetter Soil

```json
{
  "nr": 1,
  "type": 1,
  "sensor": 1,
  "prog": 0,
  "min": 10,
  "max": 90,
  "factor1": 2.0,
  "factor2": 0.0,
  "name": "Moisture Adjustment"
}
```

At 10% moisture → 200% watering. At 50% → 100%. At 90% → 0% (skip).

### Example: More Watering at Higher Temperature

```json
{
  "nr": 2,
  "type": 1,
  "sensor": 2,
  "prog": 0,
  "min": 15,
  "max": 40,
  "factor1": 0.5,
  "factor2": 1.5,
  "name": "Temperature Adjustment"
}
```

At 15°C → 50% watering. At 27.5°C → 100%. At 40°C → 150%.

### Example: Rain Shutdown (Digital)

```json
{
  "nr": 3,
  "type": 2,
  "sensor": 3,
  "prog": 0,
  "min": 5,
  "factor1": 0,
  "factor2": 1,
  "name": "Rain Stop"
}
```

Rain ≤ 5 mm → stop watering (factor 0). Rain > 5 mm → normal operation.

---

## Monitor System

Monitors observe sensor values and trigger or block programs based on conditions.

### Monitor Types

| Type | Name | Description |
|-----|------|--------------|
| 1 | MIN | Trigger when sensor ≤ threshold |
| 2 | MAX | Trigger when sensor ≥ threshold |
| 3 | SENSOR12 | Read digital rain/soil sensor |
| 4 | SET_SENSOR12 | Set digital OS sensor |
| 10 | AND | Logical AND of up to 4 monitors |
| 11 | OR | Logical OR of up to 4 monitors |
| 12 | XOR | Logical XOR of up to 4 monitors |
| 13 | NOT | Logical NOT of one monitor |
| 14 | TIME | Time window (weekday + time range) |
| 100 | REMOTE | Monitor on another OpenSprinkler |

### MIN/MAX Parameters (Types 1, 2)

| Parameter | Type | Description |
|-----------|-----|--------------|
| `value1` | double | Threshold |
| `value2` | double | Secondary value (hysteresis) |

### Logic Gate Parameters (Types 10, 11, 12)

| Parameter | Type | Description |
|-----------|-----|--------------|
| `monitor1`–`monitor4` | uint16 | Monitor IDs (up to 4) |
| `invers1`–`invers4` | 0/1 | Invert logic per input |

### TIME Parameters (Type 14)

| Parameter | Type | Description |
|-----------|-----|--------------|
| `from` | uint16 | Start time as HHMM (e.g. 0630 = 6:30) |
| `to` | uint16 | End time as HHMM (e.g. 1800 = 18:00) |
| `wdays` | uint8 | Weekday bitmask (Bit0=Mon … Bit6=Sun) |

### Example: Only Water When Dry AND in the Morning

```
Monitor A (MIN):  sensor=Moisture, value1=30 → triggers when <30%
Monitor B (TIME): from=0600, to=1000, wdays=127 → 6–10 AM daily
Monitor C (AND):  monitor1=A, monitor2=B → program only when both are true
```

### Example: Frost/Heat Protection

```json
{
  "nr": 10,
  "type": 4,
  "sensor": 2,
  "prog": 0,
  "min": 3,
  "max": 35,
  "factor1": 0,
  "factor2": 1,
  "name": "Frost Heat Protection"
}
```

Below 3°C or above 35°C → stop watering. Otherwise → normal operation.

---

## MCP Resources

The MCP server provides two dynamic resources that AI assistants can read for context:

| Resource | URI | Content |
|-----------|-----|--------|
| `api-overview` | `opensprinkler://api-overview` | Complete API reference: program encoding, sensor types, adjustments, monitors |
| `controller-summary` | `opensprinkler://controller-summary` | Live data: firmware, stations, programs, status, WiFi |

These resources give the AI all documentation it needs to understand the system and create programs, configure sensors, and correctly set up adjustments and monitors.

---

## Sensor Type Overview

| ID | Name | Description |
|----|------|--------------|
| 1–5 | SMT100/TH100 | Truebner RS485 sensors (moisture, temperature, permittivity) |
| 9 | MODBUS_RTU | General Modbus RTU sensor |
| 10–11 | ANALOG_EXT | Analog extension board (voltage / percent) |
| 15–18 | SMT50/SMT100 | Analog soil moisture and temperature sensors |
| 30–32 | Vegetronix | VH400, THERM200, Aquaplumb |
| 49 | USERDEF | User-defined (custom formula) |
| 50–54 | OSPI | OSPi analog sensors + internal temperature |
| 60–61 | FYTA | FYTA cloud sensors (moisture, temperature) |
| 90 | MQTT | MQTT subscriber |
| 95 | ZIGBEE | ZigBee sensor (ESP32-C5) |
| 96 | BLE | Bluetooth Low Energy sensor (ESP32) |
| 100 | REMOTE | Remote OpenSprinkler sensor |
| 101–110 | WEATHER | Weather service (temp, humidity, precipitation, wind, ETO, radiation) |
| 1000–1003 | GROUP | Sensor groups (min, max, average, sum) |
| 10000–10001 | DIAG | Diagnostics (free memory, free storage) |
