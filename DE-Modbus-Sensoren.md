# Modbus RS485 Sensoren

OpenSprinkler unterstützt professionelle Bodensensoren von **Truebner** über RS485 Modbus.

---

## Unterstützte Sensoren

| Sensor | Messwerte |
|--------|----------|
| **Truebner SMT100** | Bodenfeuchte, Bodentemperatur, Permittivität |
| **Truebner Aquaflex** | Bodenfeuchte, Bodentemperatur |
| **Truebner TH100** | Luftfeuchte, Temperatur |

> ⚠️ Nur **RS485 Modbus-Versionen** werden unterstützt (nicht RS485 ASCII).

---

## Hardware-Anschluss

### OpenSprinkler 3.x — Truebner RS485 Adapter

- Flachbandkabel in den Anschluss des RS485 Adapters stecken
- **4 Master-Ports** × 16 Sensoren = max. **64 Sensoren** total
- Strom wird nur während der Messung aktiviert (energieeffizient)

### OSPi — USB RS485 Adapter

```bash
# Gerätepfad ermitteln
ls /dev/ttyUSB*

# Pfad in Datei eintragen
echo "/dev/ttyUSB0" > ~/OpenSprinkler-Firmware/rs485

# Paket installieren
sudo apt install libmodbus-dev
```

---

## Modbus-Adresse festlegen

Jeden Sensor einzeln konfigurieren (alle anderen abklemmen):

1. Sensor anschließen (allein)
2. In **Analog Sensor Konfiguration** neuen Sensor anlegen
3. Gewünschte Adresse im **ID**-Feld eintragen
4. **„Legen Sie die SMT100 Modbus ID fest"** klicken
5. Sensor beschriften
6. Nächsten Sensor anschließen und wiederholen

---

## Verfügbare Messwerte

### SMT100 / Aquaflex

| Modus | Einheit |
|-------|---------|
| moisture mode | % VWC (volumetrischer Wassergehalt) |
| temperature mode | °C |
| permittivity mode | Bodenleifähigkeit/Düngergehalt |

### TH100

| Modus | Einheit |
|-------|---------|
| humidity mode | % rel. Luftfeuchtigkeit |
| temperature mode | °C |

---

## Mehrere Sensoren in einer Gruppe

1. Einzelsensoren anlegen mit jeweiliger Modbus-Adresse
2. Bei jedem Sensor: **Gruppe** = Nummer des Gruppensensors eintragen
3. Gruppensensor anlegen: Typ `Sensor group with min/max/avg/sum value`

> ⚠️ Nur Sensoren mit **gleicher Einheit** gruppieren!

---

## Weiter: [[DE-Analog-Sensor-API]] | [[DE-FYTA-Sensoren]] | [[DE-MQTT-Sensor]]
