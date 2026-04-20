# Notification Events

OpenSprinkler supports a total of **17 configurable notification events** that can be sent through the **MQTT**, **email**, and **IFTTT** integration channels.

> 📍 Available under: **Edit Options → Integrations → Notification Events** (in the UI: “Configure Events”)

---

## Overview of All Events

| No. | Event | Firmware Constant | UI Key | Description |
|:---:|:------|:------------------|:-------|:------------|
| 0 | **Program Start** | `NOTIFY_PROGRAM_SCHED` (0x0001) | `program` | Notification when a scheduled program begins. |
| 1 | **Sensor 1 Update** | `NOTIFY_SENSOR1` (0x0002) | `sensor1` | Status change of Sensor 1 (rain/soil/program). |
| 2 | **Flow Sensor Update** | `NOTIFY_FLOWSENSOR` (0x0004) | `flow` | Update of the flow measurement values. |
| 3 | **Weather Service Update** | `NOTIFY_WEATHER_UPDATE` (0x0008) | `weather` | Adjustment of the watering level by the weather service. |
| 4 | **Controller Reboot** | `NOTIFY_REBOOT` (0x0010) | `reboot` | Notification when the controller restarts. |
| 5 | **Station Finished** | `NOTIFY_STATION_OFF` (0x0020) | `run` | A station has finished running. Includes runtime and, if available, flow volume. |
| 6 | **Sensor 2 Update** | `NOTIFY_SENSOR2` (0x0040) | `sensor2` | Status change of Sensor 2. |
| 7 | **Rain Delay Update** | `NOTIFY_RAINDELAY` (0x0080) | `rain` | Rain delay was enabled, changed, or disabled. |
| 8 | **Station Start** | `NOTIFY_STATION_ON` (0x0100) | `station` | A station was turned on. |
| 9 | **Flow Alert** | `NOTIFY_FLOW_ALERT` (0x0200) | `flow_alert` | Flow exceeds the threshold defined in the station name. |
| 10 | **Under-/Overcurrent Error** | `NOTIFY_CURR_ALERT` (0x0400) | `curr_alert` | Undercurrent or overcurrent detected — possible hardware fault. |
| 11 | **Monthly Water Usage** | `NOTIFY_MONTHLY_REPORT` (0x0800) | `monthly_report` | Monthly summary of water usage. |
| 12 | **No-Flow Alarm** | `NOTIFY_NOFLOW` (0x1000) | `noflow` | No flow detected despite an active station — possible blockage or pump failure. |
| 13 | **Pipe Burst Alarm** | `NOTIFY_PIPE_BURST` (0x2000) | `pipe_burst` | Abnormally high flow detected — possible pipe burst. |
| 14 | **Monitoring Warning Level Low** | `NOTIFY_MONITOR_LOW` (0x4000) | `warning_low` | Monitoring sensor reports a low warning level. |
| 15 | **Monitoring Warning Level Medium** | `NOTIFY_MONITOR_MID` (0x8000) | `warning_med` | Monitoring sensor reports a medium warning level. |
| 16 | **Monitoring Warning Level High** | `NOTIFY_MONITOR_HIGH` (0x10000) | `warning_high` | Monitoring sensor reports a high warning level. |

---

## Notification Channels

All events are sent through the configured integration channels:

| Channel | Configuration | Description |
|:--------|:--------------|:------------|
| **MQTT** | Server, port, username, password | Send messages to an MQTT topic. Ideal for home automation (e.g. Home Assistant, Node-RED). |
| **Email** | SMTP server, sender, recipient | Email notifications when events are triggered. |
| **IFTTT** | Webhooks key | Integration with IFTTT applets for custom automations. |
| **InfluxDB** | Server URL, token, bucket | Send metrics to an InfluxDB instance (e.g. for Grafana dashboards). |

---

## Technical Details

The notification events are stored as **bitmasks** in the controller options:

| Bitmask | Coverage |
|:--------|:---------|
| **Option `o49` (`ife`)** | Bits 0–7 (events 0–7) |
| **Option `ife2`** | Bits 8–15 (events 8–15) |
| **Option `ife3`** | Bits 16+ (events 16+) |

Each bit represents one event. If the bit is set, the notification is enabled.

### Example: Calculating a Bitmask

To enable **Program Start** (bit 0), **Controller Reboot** (bit 4), and **Overcurrent** (bit 10), for example:

```
Bit 0 = 0x0001 = 1
Bit 4 = 0x0010 = 16
Bit 10 = 0x0400 = 1024

Total mask = 1 + 16 + 1024 = 1041

→ o49 (ife)  = 1 + 16 = 17   (bits 0–7)
→ ife2       = 1024 >> 8 = 4  (bits 8–15)
```

---

## Recommended Configuration

### For Most Users

Enable only the most important events:

| Event | Reason |
|:------|:-------|
| **Under-/Overcurrent Error** (`curr_alert`) | Detect broken wires or faulty solenoids |
| **Pipe Burst Alarm** (`pipe_burst`) | Immediate warning on abnormally high flow |
| **Controller Reboot** (`reboot`) | Detect unexpected restarts |

### For Advanced Monitoring

Additionally:

| Event | Reason |
|:------|:-------|
| **Station Finished** (`run`) | Log all watering cycles with runtime and flow |
| **Flow Sensor** (`flow`) | Monitor flow in real time |
| **Monthly Water Usage** (`monthly_report`) | Regular usage overview |

### Recommendation

> ⚠️ **Avoid** enabling all events at the same time, especially **Station Start** (`station`) for short runtimes, because this can cause message flooding and significant delays. If too many notifications are sent, short watering cycles may be skipped.

---

## Next

- [[en/Optionen|Options]] – Back to the options overview
- [[en/Heimautomatisierung|Home Automation]] – MQTT, Home Assistant, Node-RED, IFTTT
- [[en/MCP-Server|MCP Server]] – AI integration with notification data
- [[en/API-Referenz|API Reference]] – REST API documentation

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
