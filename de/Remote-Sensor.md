# Remote-Sensor

Mit dem Remote-Sensor können Sensordaten eines entfernten OpenSprinklers lokal verwendet werden.

---

## Voraussetzung

- Beide Controller im selben Netzwerk
- **Gleiches Passwort** auf beiden Controllern

---

## Remote-Sensor anlegen

**Analog Sensor Konfiguration → Sensor hinzufügen:**

| Feld | Wert |
|------|------|
| **Typ** | Remote opensprinkler |
| **IP** | IP des Remote-Controllers |
| **Port** | Port (Standard: `80`) |
| **ID** | Sensor-Nummer auf dem Remote-Controller |

---

## Anwendungsfall

Controller A (Hauptgarten) nutzt Bodenfeuchtigkeit von Controller B (Nebengebäude):

1. Controller B: Sensor als Nr. 1 anlegen
2. Controller A: Remote-Sensor mit IP=Controller B, ID=1 anlegen
3. Controller A: Programmanpassung oder Monitor konfigurieren

---

## Weiter: [[de/Analog-Sensor-API]] | [[de/MQTT-Sensor]] | [[de/Programme]]
