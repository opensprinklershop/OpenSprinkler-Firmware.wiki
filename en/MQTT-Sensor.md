# MQTT Sensor

The MQTT sensor reads measurements from an MQTT broker and makes them available as sensor values in OpenSprinkler.

---

## Requirements

- Active MQTT connection (**Options → MQTT**)
- MQTT broker on the network (e.g. Mosquitto)

## Configure MQTT

**Options → MQTT:**

| Field | Example |
|------|---------|
| Broker IP | `192.168.0.100` |
| Port | `1883` |
| Username/Password | optional |
| Topic prefix | `opensprinkler` |

---

## Create an MQTT Sensor

**Analog Sensor Configuration → Add Sensor:**

1. **Type:** MQTT subscription
2. **Name:** Freely selectable
3. **MQTT Topic:** e.g. `garden/soil/moisture`
4. **MQTT Filter:** JSON path if using a JSON payload, e.g. `$.temperature`

---

## Payload Formats

**Direct numeric value:**
```
Topic: garden/soil/moisture
Payload: 42.5
```

**JSON with filter:**
```
Topic: garden/sensors
Payload: {"temperature": 22.3, "humidity": 65}
Filter: $.temperature
```

---

## Next: [[en/Analog-Sensor-API|Analog Sensor API]] | [[en/Remote-Sensor|Remote Sensor]] | [[en/Optionen|Options]]
