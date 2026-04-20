# Modbus RS485 Sensors

OpenSprinkler supports professional soil sensors from **Truebner** via RS485 Modbus.

---

## Supported Sensors

| Sensor | Measurements |
|--------|----------|
| **Truebner SMT100** | Soil moisture, soil temperature, permittivity |
| **Truebner Aquaflex** | Soil moisture, soil temperature |
| **Truebner TH100** | Air humidity, temperature |

> ⚠️ Only **RS485 Modbus versions** are supported (not RS485 ASCII).

---

## Hardware Connection

### OpenSprinkler 3.x — Truebner RS485 Adapter

- Plug the ribbon cable into the RS485 adapter connector
- **4 master ports** × 16 sensors = max. **64 sensors** total
- Power is enabled only during measurement (energy efficient)

### OSPi — USB RS485 Adapter

```bash
# Determine device path
ls /dev/ttyUSB*

# Write path to file
echo "/dev/ttyUSB0" > ~/OpenSprinkler-Firmware/rs485

# Install package
sudo apt install libmodbus-dev
```

---

## Set the Modbus Address

Configure each sensor individually (disconnect all others):

1. Connect the sensor (by itself)
2. Create a new sensor in **Analog Sensor Configuration**
3. Enter the desired address in the **ID** field
4. Click **"Set the SMT100 Modbus ID"**
5. Label the sensor
6. Connect the next sensor and repeat

---

## Available Measurements

### SMT100 / Aquaflex

| Mode | Unit |
|-------|---------|
| moisture mode | % VWC (volumetric water content) |
| temperature mode | °C |
| permittivity mode | Soil conductivity/fertilizer content |

### TH100

| Mode | Unit |
|-------|---------|
| humidity mode | % relative humidity |
| temperature mode | °C |

---

## Multiple Sensors in One Group

1. Create the individual sensors with their respective Modbus addresses
2. For each sensor: enter the **Group** = number of the group sensor
3. Create the group sensor: type `Sensor group with min/max/avg/sum value`

> ⚠️ Only group sensors with the **same unit**!

---

## Next: [[EN-Analog-Sensor-API|Analog Sensor API]] | [[EN-FYTA-Sensoren|FYTA Sensors]] | [[EN-MQTT-Sensor|MQTT Sensor]]
