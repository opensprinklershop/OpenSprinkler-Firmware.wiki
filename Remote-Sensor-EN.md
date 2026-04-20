# Remote Sensor

With the remote sensor, sensor data from a remote OpenSprinkler can be used locally.

---

## Prerequisite

- Both controllers on the same network
- **The same password** on both controllers

---

## Create a remote sensor

**Analog Sensor Configuration → Add Sensor:**

| Field | Value |
|------|------|
| **Type** | Remote OpenSprinkler |
| **IP** | IP address of the remote controller |
| **Port** | Port (default: `80`) |
| **ID** | Sensor number on the remote controller |

---

## Use case

Controller A (main garden) uses soil moisture from Controller B (outbuilding):

1. Controller B: Create sensor as No. 1
2. Controller A: Create remote sensor with IP=Controller B, ID=1
3. Controller A: Configure program adjustment or monitor

---

## Next: [[Analog-Sensor-API-EN]] | [[MQTT-Sensor-EN]] | [[Programme-EN]]
