# Firmware-Update (OTA)

> ⚠️ **Konfiguration sichern** (Menü → Konfiguration exportieren) vor dem Update!

---

## Update über die Web-Oberfläche

1. Neue Firmware von [opensprinklershop.de](https://opensprinklershop.de) herunterladen
2. Browser → `http://<controller-ip>/update`
3. Firmware-Datei auswählen, Passwort eingeben, **Submit**
4. Ca. 20–40 Sekunden warten
5. Controller startet automatisch neu

---

## Online-Update (ESP32, ab Firmware 2.4.0)

1. Menü → **System → Firmware-Update**
2. Verfügbare Versionen werden automatisch geladen
3. Version auswählen und bestätigen

---

## Firmware-Varianten (ESP32-C5)

| Variante | Beschreibung |
|----------|-------------|
| `firmware_zigbee.bin` | ZigBee + BLE |
| `firmware_matter.bin` | Matter + BLE |
| `firmware_esp8266.bin` | OpenSprinkler 3.x (ESP8266) |

---

## OSPi — Update

```bash
cd ~/OpenSprinkler-Firmware
git pull && ./build.sh
```

---

## Factory Reset

**v3.x:** Beim OS-Logo **B1** gedrückt halten → „Reset All?" → **B3** bestätigen.

**OSPi:**
```bash
systemctl stop OpenSprinkler
rm ~/OpenSprinkler-Firmware/done.dat
systemctl start OpenSprinkler
```

---

## Weiter: [[WLAN-Einrichtung]] | [[Optionen]] | [[FAQ]]
