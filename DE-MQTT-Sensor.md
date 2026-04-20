# MQTT-Sensor

Der MQTT-Sensor liest Messwerte von einem MQTT-Broker und stellt sie als Sensorwerte in OpenSprinkler zur Verfügung.

---

## Voraussetzungen

- Aktive MQTT-Verbindung (**Optionen → MQTT**)
- MQTT-Broker im Netzwerk (z.B. Mosquitto)

## MQTT konfigurieren

**Optionen → MQTT:**

| Feld | Beispiel |
|------|---------|
| Broker-IP | `192.168.0.100` |
| Port | `1883` |
| Benutzername/Passwort | optional |
| Topic-Präfix | `opensprinkler` |

---

## MQTT-Sensor anlegen

**Analog Sensor Konfiguration → Sensor hinzufügen:**

1. **Typ:** MQTT subscription
2. **Name:** Frei wählbar
3. **MQTT Topic:** z.B. `garden/soil/moisture`
4. **MQTT Filter:** JSON-Pfad falls JSON-Payload, z.B. `$.temperature`

---

## Payload-Formate

**Direkter Zahlenwert:**
```
Topic: garden/soil/moisture
Payload: 42.5
```

**JSON mit Filter:**
```
Topic: garden/sensors
Payload: {"temperature": 22.3, "humidity": 65}
Filter: $.temperature
```

---

## Weiter: [[DE-Analog-Sensor-API]] | [[DE-Remote-Sensor]] | [[DE-Optionen]]
