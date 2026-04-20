# Plattform-Verfügbarkeit

Diese Seite gibt eine Übersicht, welche OpenSprinkler-Funktionen auf welcher Hardware-Plattform verfügbar sind.

---

## Plattformen

| Kürzel | Plattform | MCU | Build-Environment | Beschreibung |
|:-------|:----------|:----|:-------------------|:-------------|
| **ESP32-C5 Zigbee** | ESP32-C5 | RISC-V | `esp32-c5-zigbee` | Neuestes Upgrade-Board mit WiFi 6, Zigbee, BLE, RainMaker |
| **ESP32-C5 Matter** | ESP32-C5 | RISC-V | `esp32-c5-matter` | Wie oben, aber mit Matter statt Zigbee |
| **ESP8266** | ESP8266 | Xtensa LX106 | `os3x_esp8266` | OpenSprinkler v3.0–3.3 (D1 Mini) |
| **OSPi** | Linux (Raspberry Pi) | ARM | `linux` | OpenSprinkler Pi, RPi-basiert |

---

## Kernfunktionen

| Funktion | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Bewässerungssteuerung** (Zonen, Programme, Zeitpläne) | ✅ | ✅ | ✅ | ✅ |
| **Web-Oberfläche** (HTTP) | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** (TLS-verschlüsselt) | ✅ | ✅ | ❌ | ❌ |
| **Let's Encrypt / ACME** (automatische Zertifikate) | ✅ | ✅ | ❌ | ❌ |
| **OTC-Fernzugriff** (OpenThings Cloud) | ✅ | ✅ | ✅ | ✅ |
| **OLED-Display** (128×64, I2C) | ✅ | ✅ | ✅ | ✅ |
| **3-Tasten-Bedienung** | ✅ | ✅ | ✅ | ✅ |
| **Protokollierung** (Flash/Dateisystem) | ✅ | ✅ | ✅ | ✅ |
| **MCP-Server** (eingebaut, `/mcp`) | ✅ | ✅ | ✅ | ✅ |
| **Maximale Zonen** | 72 | 72 | 72 | 200 |

---

## Konnektivität

| Funktion | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **WLAN 2,4 GHz** | ✅ WiFi 6 | ✅ WiFi 6 | ✅ WiFi 4 | ✅ (über RPi) |
| **WLAN 5 GHz** | ✅ WiFi 6 | ✅ WiFi 6 | ❌ | ✅ (über RPi) |
| **Ethernet** (W5500) | ✅ | ✅ | ✅ | ✅ (über RPi) |
| **Bluetooth Low Energy (BLE)** | ✅ | ✅ | ❌ | ✅ (über RPi Bluetooth) |
| **Zigbee** (IEEE 802.15.4) | ✅ | ❌ | ❌ | ❌ |
| **AP-Modus** (Access Point zur Einrichtung) | ✅ | ✅ | ✅ | ❌ |
| **PSRAM** | ✅ (8 MB) | ✅ (8 MB) | ❌ | — (System-RAM) |

---

## Smart-Home-Integration

| Funktion | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **MQTT** (PubSubClient / Mosquitto) | ✅ | ✅ | ✅ | ✅ |
| **E-Mail-Benachrichtigungen** | ✅ | ✅ | ✅ | ✅ |
| **IFTTT** (Webhooks) | ✅ | ✅ | ✅ | ✅ |
| **InfluxDB** | ✅ | ✅ | ✅ | ✅ |
| **Matter** (Apple Home, Google Home nativ) | ❌ | ✅ | ❌ | ❌ |
| **ESP RainMaker** (Alexa, Google Home) | ✅ | ✅ | ❌ | ❌ |
| **Zigbee-Geräte** (Sensoren, Aktoren) | ✅ ¹ | ❌ | ❌ | ❌ |
| **Benachrichtigungsereignisse** (17 Events) | ✅ | ✅ | ✅ | ✅ |

> ¹ Zigbee-Sensoren erfordern eine **Ethernet-Verbindung**, da WiFi und Zigbee das gleiche 2,4-GHz-Band teilen.

---

## Sensoren

| Sensortyp | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:-----------|:---:|:---:|:---:|:---:|
| **Regen-/Bodenfeuchtesensor** (SN1/SN2, binär) | ✅ | ✅ | ✅ | ✅ |
| **Durchflusssensor** (SN1) | ✅ | ✅ | ✅ | ✅ |
| **Programmschalter** (SN1/SN2) | ✅ | ✅ | ✅ | ✅ |
| **RS485/Modbus-Sensoren** (Truebner SMT100, TH100 etc.) | ✅ | ✅ | ✅ | ✅ |
| **ASB Analog Extension Board** (ADS1115, x8 Kanäle) | ✅ | ✅ | ✅ | ❌ ² |
| **OSPi Analog-Eingänge** (PCF8591 / ADS1115) | ❌ | ❌ | ❌ | ✅ |
| **FYTA Cloud-Sensoren** | ✅ | ✅ | ✅ | ✅ |
| **MQTT-Sensoren** (externe Werte subscribed) | ✅ | ✅ | ✅ | ✅ |
| **Remote-Sensoren** (von anderem OpenSprinkler) | ✅ | ✅ | ✅ | ✅ |
| **BLE-Sensoren** (Bluetooth Low Energy) | ✅ | ✅ | ❌ | ✅ |
| **Zigbee-Sensoren** | ✅ ¹ | ❌ | ❌ | ❌ |
| **Wetterservice-Sensoren** (Temperatur, Feuchte, Niederschlag) | ✅ | ✅ | ✅ | ✅ |
| **Interne Temperatur** (Chip-Temperatur) | ✅ | ✅ | ❌ | ✅ |
| **Benutzerdefinierter Sensor** (User Defined, ASB) | ✅ | ✅ | ✅ | ❌ ² |
| **Sensorgruppen & Monitore** | ✅ | ✅ | ✅ | ✅ |

> ² OSPi hat eigene Analog-Eingänge über PCF8591/ADS1115. Das ASB-Board ist für ESP-basierte Controller konzipiert.

---

## Wetter & Bewässerungsanpassung

| Funktion | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **%-Bewässerung** (manuell) | ✅ | ✅ | ✅ | ✅ |
| **Zimmerman-Methode** | ✅ | ✅ | ✅ | ✅ |
| **ETo (Evapotranspiration)** | ✅ | ✅ | ✅ | ✅ |
| **Mehrtagesdurchschnitt** (Intervallprogramme) | ✅ | ✅ | ✅ | ✅ |
| **Wetterbeschränkungen** (Regen, Temperatur, CA-Regel) | ✅ | ✅ | ✅ | ✅ |
| **Wetterdatenanbieter** (Apple, OpenMeteo, AccuWeather, WU, DWD) | ✅ | ✅ | ✅ | ✅ |

---

## Stromversorgung & Hardware

| Funktion | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 < v3.4 | ESP8266 v3.4 | OSPi |
|:---------|:---:|:---:|:---:|:---:|:---:|
| **AC-Betrieb** (24VAC) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **DC-Betrieb** (6–24VDC) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Latch-Betrieb** (Latch-Ventile) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **USB-C Power Delivery (PD/PPS/AVS)** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Strommessung** (Unter-/Überstrom) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **RF-Sender** (433/315 MHz) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Erweiterungsboards** (Expander) | ✅ (bis 72) | ✅ (bis 72) | ✅ (bis 72) | ✅ (bis 72) | ✅ (bis 200) |

---

## Virtuelle Stationen (Zonentypen)

| Zonentyp | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Standard** (physischer Ausgang) | ✅ | ✅ | ✅ | ✅ |
| **RF** (433/315 MHz Funksteckdosen) | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (IP)** | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (OTC)** | ✅ | ✅ | ✅ | ✅ |
| **GPIO** | ✅ | ✅ | ✅ | ✅ |
| **HTTP** | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** | ✅ | ✅ | ❌ | ❌ |

---

## Firmware-Update

| Funktion | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **OTA-Update** (über Web-UI) | ✅ | ✅ | ✅ | ❌ ³ |
| **OTA-Update** (manuell, Datei-Upload) | ✅ | ✅ | ✅ | ❌ ³ |
| **Dual-OTA-Partitionen** (Rollback-Schutz) | ✅ | ✅ | ❌ | — |
| **Update per Skript** (SSH/Shell) | ❌ | ❌ | ❌ | ✅ |

> ³ OSPi-Updates erfolgen über die Kommandozeile (`build.sh` / Git Pull) statt über die Web-UI.

---

## Build-System & Entwicklung

| Eigenschaft | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:------------|:---:|:---:|:---:|:---:|
| **Build-System** | PlatformIO | PlatformIO | PlatformIO | PlatformIO / `build.sh` |
| **Framework** | Arduino (ESP-IDF) | Arduino (ESP-IDF) | Arduino | Native (g++) |
| **Flash-Größe** | 8 MB | 8 MB | 4 MB | — (SD-Karte) |
| **LTO** (Link-Time Optimization) | ✅ | ✅ | ❌ | ❌ |
| **Debug-Modus** (`ENABLE_DEBUG`) | ✅ | ✅ | ✅ | ✅ |
| **Docker-Build** | ❌ | ❌ | ❌ | ✅ |

---

## Legende

| Symbol | Bedeutung |
|:------:|:----------|
| ✅ | Verfügbar und unterstützt |
| ❌ | Nicht verfügbar auf dieser Plattform |
| — | Nicht zutreffend (Plattform-Architektur unterschiedlich) |

---

## Hinweise

- **ESP32-C5 Zigbee vs. Matter:** Es kann immer nur **eines** der beiden Protokolle aktiv sein, da beide das gleiche IEEE 802.15.4-Radio verwenden. Bei der Firmware-Installation muss die gewünschte Variante gewählt werden.
- **BLE auf OSPi:** Verwendet den Bluetooth-Stack des Raspberry Pi (`libbluetooth`), nicht den ESP32-BLE-Stack.
- **MQTT auf OSPi:** Verwendet die native `libmosquitto`-Bibliothek statt PubSubClient (Arduino).
- **InfluxDB auf OSPi:** Verwendet die C++-Implementierung (`influxdb-cpp`) statt der Arduino-Bibliothek.
- **Zigbee + WiFi Koexistenz:** Auf dem ESP32-C5 teilen sich WiFi und Zigbee das 2,4-GHz-Funkmodul. Für Zigbee-Sensoren ist daher eine **Ethernet-Verbindung** erforderlich. Während BLE-Scans wird die Zigbee-PTI (Packet Traffic Information) gesenkt, um Interferenzen zu reduzieren.
- **PSRAM:** Nur ESP32-C5-basierte Controller verfügen über externes PSRAM (8 MB), das für größere Puffer (Web-Seiten, OTF, Zigbee-DB) genutzt wird.

---

## Weiter

- [[de/Optionen]] – Alle Controller-Einstellungen im Detail
- [[de/Installation]] – Hardware und Verkabelung
- [[de/ESP32-Upgrade|ESP32-Upgrade]] – Upgrade auf ESP32-C5
- [[de/Benachrichtigungs-Ereignisse|Benachrichtigungs-Ereignisse]] – Alle 17 Benachrichtigungsereignisse
- [[de/API-Referenz]] – REST API Dokumentation

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
