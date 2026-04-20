# OpenHAB Integration

> OpenSprinkler can be integrated into OpenHAB 1.3.0 and newer using the **OpenHAB OpenSprinkler Binding**. This binding supports two operating modes: **GPIO mode** (direct Raspberry Pi GPIO access) and **HTTP mode** (REST API over the network).

---

## Overview

| Property | Details |
|-------------|---------|
| Binding name | OpenSprinkler Binding |
| Supported versions | OpenHAB 1.3.0 and newer |
| OpenSprinkler modes | GPIO (direct via RPi) and HTTP (via REST API) |
| OpenHAB 2.x/3.x/4.x | Separate binding available (recommended for newer versions) |

---

## Requirements

- OpenHAB 1.3.0+ (for the legacy binding) or OpenHAB 2.x+ (for the newer binding)
- OpenSprinkler controller reachable on the same network
- Device IP address and MD5 hash of the device password

### Calculate the MD5 Hash of the Password

The OpenSprinkler REST API requires the **MD5 hash** of the device password (default: `opendoor`):

```bash
# Linux / macOS terminal
echo -n "opendoor" | md5sum | awk '{print $1}'
# Result: de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Or with md5:
echo -n "YourPassword" | md5
```

---

## OpenHAB 1.x Binding – Configuration

### 1. Install the Binding

Copy the binding JAR file into the `addons` folder of your OpenHAB installation:

```
/opt/openhab/addons/org.openhab.binding.opensprinkler-*.jar
```

### 2. Configure openhab.cfg

Add the following lines to your `openhab.cfg` file:

```properties
# OpenSprinkler binding configuration
# Mode: http for network access (recommended), gpio for direct GPIO access (OSPi only)
opensprinkler:mode=http

# IP address of the OpenSprinkler controller
opensprinkler:httpUrl=http://192.168.1.122

# MD5 hash of the device password (default password: opendoor)
opensprinkler:password=de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Refresh interval in milliseconds (default: 60000 = 1 minute)
opensprinkler:refreshInterval=60000
```

> **Note**: In GPIO mode (`opensprinkler:mode=gpio`), the OpenHAB server is installed directly on the Raspberry Pi running OpenSprinkler Pi (OSPi). In that case, the `httpUrl` and `password` parameters are omitted.

### 3. Items Configuration

Create an `.items` file (for example `irrigation.items`) in your `items` folder:

```
// Irrigation zone 1 (zone index starts at 0)
Switch Station_0  "Zone 1 – Front Yard"   { opensprinkler="station:0" }
Switch Station_1  "Zone 2 – Back Yard"    { opensprinkler="station:1" }
Switch Station_2  "Zone 3 – Lawn"         { opensprinkler="station:2" }
Switch Station_3  "Zone 4 – Flowers"      { opensprinkler="station:3" }

// Rain sensor (sensor index starts at 0)
Contact Rain_Sensor "Rain Sensor" { opensprinkler="sensor:0" }
```

**Explanation**:
- `station:N` – Controls zone N (0-based index; Zone 1 in the UI = index 0).
- `sensor:N` – State of sensor N (0-based index; 0 = Sensor 1 in the UI).

### 4. Configure the Sitemap

Add the items to your sitemap:

```
sitemap irrigation label="Irrigation" {
    Frame label="Zones" {
        Switch item=Station_0 label="Zone 1 – Front Yard"
        Switch item=Station_1 label="Zone 2 – Back Yard"
        Switch item=Station_2 label="Zone 3 – Lawn"
        Switch item=Station_3 label="Zone 4 – Flowers"
    }
    Frame label="Sensors" {
        Text item=Rain_Sensor label="Rain Sensor [MAP(rain.map):%s]"
    }
}
```

### 5. Map File for the Rain Sensor

Create the file `transform/rain.map` for readable display:

```
OPEN=No Rain
CLOSED=Rain Detected
-=Unknown
NULL=Unknown
```

---

## OpenHAB 2.x / 3.x / 4.x (recommended for newer installations)

For OpenHAB 2.x and newer, there is an **updated OpenSprinkler binding** that is fully integrated into the OpenHAB UI:

1. **Install binding**: Open the OpenHAB UI → Settings → Bindings → search for "OpenSprinkler" → Install.
2. **Configure thing**: Add a new thing of type "OpenSprinkler Bridge" and enter the IP address and password.
3. **Channels**: Each zone appears automatically as a channel; items can be linked directly.

Detailed documentation: [OpenHAB Community Forum](https://community.openhab.org) or [OpenHAB Add-ons Documentation](https://www.openhab.org/addons/).

---

## Example: Irrigation Rule in OpenHAB

```
// Irrigation every day at 6 AM for 10 minutes
rule "Morning Irrigation"
when
    Time cron "0 0 6 * * ?"
then
    Station_0.sendCommand(ON)   // Turn on zone 1
    Thread::sleep(600000)       // Wait 10 minutes
    Station_0.sendCommand(OFF)  // Turn off zone 1
end

// Skip irrigation when the rain sensor is active
rule "Rain Sensor Lock"
when
    Item Rain_Sensor changed to CLOSED
then
    if (Station_0.state == ON) {
        Station_0.sendCommand(OFF)
        logInfo("Irrigation", "Irrigation stopped due to rain")
    }
end
```

---

## Tips and Notes

- **Zone index**: In the OpenSprinkler API, the index is **0-based** – Zone 1 in the UI corresponds to index 0 in the binding.
- **Password hash**: Make sure you use the MD5 hash of the password, not the plain-text password.
- **Simultaneous zones**: Be aware of the sequential group settings in OpenSprinkler – some zones are sequential by default and cannot run at the same time.
- **MQTT as an alternative**: For easier integration, you can also use [[en/Heimautomatisierung#mqtt-integration|MQTT]], which is supported natively by OpenSprinkler.

---

## Next

- [[en/Heimautomatisierung|Home Automation]] – Overview of all integration options
- [[en/API-Referenz|API Reference]] – Complete REST API documentation
- [[en/MQTT-Sensor|MQTT Sensor]] – Configure MQTT integration
- [OpenHAB Community Forum](https://community.openhab.org) – Help and discussion
