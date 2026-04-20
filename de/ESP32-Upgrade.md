# ESP32 Upgrade Board

Das **ESP32-C5 Upgrade Board** von OpenSprinklerShop ermöglicht es, das originale ESP8266-Prozessormodul eines **OpenSprinkler 3.2 oder 3.3** durch ein leistungsfähiges ESP32-C5-Modul zu ersetzen — und macht so aus dem bewährten Bewässerungscontroller eine moderne, vernetzte Steuerplattform.

> ⚠️ **Kompatibilität:** Das Upgrade Board passt **nur** in den **OpenSprinkler v3.2 und v3.3**. Es ist **nicht** kompatibel mit dem OpenSprinkler v3.4 (der bereits ab Werk mit einer stärkeren Hardware ausgestattet ist).

[![ESP32 vs ESP8266 Vergleich](https://osshop.b-cdn.net/wp-content/uploads/2026/03/IMG_20260315_185538-600x800.avif)](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
*Vergleich: ESP8266 (unten) und ESP32-C5 Upgrade Board (oben, eingebaut)*

---

## Warum ein Upgrade?

Der originale **ESP8266** im OpenSprinkler 3.x ist bewährt und zuverlässig — stößt aber bei modernen Anforderungen an seine Grenzen:

| Merkmal | ESP8266 (original) | ESP32-C5 (Upgrade) |
|---------|-------------------|-------------------|
| WLAN | 2,4 GHz (WiFi 4) | 2,4 + 5 GHz (**WiFi 6**) |
| Bluetooth | ❌ | ✅ BLE (Sensor-Auslesen) |
| ZigBee | ❌ | ✅ Hub + Client |
| Matter | ❌ | ✅ experimentell |
| Alexa / Google Home | begrenzt | ✅ via ESP RainMaker |
| Flash-Speicher | 4 MB | **16 MB** (+12 MB) |
| KI-Integration (MCP) | ❌ | ✅ eingebaut |
| Zukunftssicherheit | eingeschränkt | ✅ hoch |

> Das ESP32 Upgrade Board ist **100 % API-kompatibel** — alle bestehenden Apps, Programme und Konfigurationen funktionieren nach dem Tausch genauso wie zuvor.

---

## Features im Detail

### 🌐 WiFi 6 (2,4 + 5 GHz)

Das ESP32-C5-Modul unterstützt **WiFi 6** auf beiden Frequenzbändern. Dadurch wird die WLAN-Verbindung stabiler und zukunftssicher, besonders in Umgebungen mit vielen vernetzten Geräten.

### 📡 ZigBee

Zwei Betriebsmodi:

- **ZigBee Hub-Modus**: OpenSprinkler wird zum ZigBee-Koordinator und kann ZigBee-Sensoren und -Geräte direkt verwalten. Erfordert eine **Ethernetverbindung** (W5500 Modul), da das WiFi-Radio für ZigBee genutzt wird.
- **ZigBee Client-Modus**: OpenSprinkler verbindet sich als Gerät mit einem bestehenden ZigBee-Netzwerk (z.B. Home Assistant ZigBee-Hub). WiFi bleibt dabei verfügbar.

### 🔵 Bluetooth BLE

BLE-Sensoren (z.B. Bodenfeuchtesensoren, Temperatur-Tags) können direkt ausgelesen werden — ohne zusätzliches Gateway.

### 🏠 Matter (experimentell)

Matter ermöglicht die direkte Integration in **Apple Home**, **Google Home**, **Amazon Alexa** und andere Matter-kompatible Smart-Home-Plattformen. Alle Zonen und Sensordaten sind über die Matter-Schnittstelle steuerbar und auslesbar.

> ⚠️ Da ZigBee und Matter beide auf **IEEE 802.15.4** basieren, kann jeweils nur **eine Technologie gleichzeitig** aktiv sein. Matter kann auch komplett deaktiviert werden.

### 🗣️ ESP RainMaker (Alexa & Google Home)

Mit **ESP RainMaker** verbindet sich OpenSprinkler nativ mit Amazon Alexa und Google Home — ohne Drittanbieter-Cloud oder IFTTT-Umwege.

Weitere Informationen: [[de/RainMaker]]

### 🤖 KI-Integration (MCP)

Der integrierte **MCP-Endpunkt** (`/mcp`) ermöglicht die direkte Steuerung durch KI-Assistenten wie GitHub Copilot oder Claude.

Weitere Informationen: [[de/MCP-Server]]

---

## Einbau

### Voraussetzungen

- OpenSprinkler **v3.2** oder **v3.3** (mit ESP8266)
- Kleiner Kreuzschlitzschraubendreher
- Antistatisches Arbeitsumfeld empfohlen

### Schritt-für-Schritt

1. **Konfiguration sichern**: Menü → Konfiguration exportieren (JSON-Backup erstellen!)
2. **Controller ausschalten** und Strom trennen
3. Controller öffnen (Schrauben am Gehäusedeckel)
4. **ESP8266-Modul** vorsichtig aus dem Sockel hebeln (gleichmäßig und flach ziehen)
5. **ESP32-C5 Upgrade Board** in den Sockel einsetzen — auf korrekte Ausrichtung achten (Kerbe/Markierung beachten)
6. Gehäuse schließen und Strom anschließen
7. Controller startet automatisch in den **AP-Modus** (neues WLAN `OS_xxxxxx` erscheint)
8. WLAN einrichten: `192.168.4.1` im Browser öffnen → SSID + Passwort eingeben
9. Konfiguration wiederherstellen: Menü → Konfiguration importieren

### Firmware wählen

Nach dem Einbau kann die passende Firmware-Variante gewählt werden:

| Firmware-Variante | Beschreibung |
|------------------|-------------|
| `firmware_zigbee.bin` | ZigBee (Hub oder Client) + BLE |
| `firmware_matter.bin` | Matter (experimentell) + BLE |

Firmware-Update: [[de/Firmware-Update]]

---

## Vergleich: ESP32 Upgrade vs. OSPi

| | ESP32 Upgrade | OSPi (Raspberry Pi) |
|-|--------------|-------------------|
| Formfaktor | Kompakt (direkt im OpenSprinkler) | Separates RPi-System |
| Stromverbrauch | Sehr gering | Höher (Linux-System) |
| Smart-Home | RainMaker, Matter, ZigBee | Über Addons (OpenHAB, HASS) |
| Wartung | Keine Linux-Wartung | Linux-Updates notwendig |
| Zonen | Bis 72 | Bis 200 |
| Setup | Einfach (Plug & Play) | Technisch anspruchsvoll |

> 💡 **Empfehlung:** Wer eine kompakte, stromsparende Lösung mit modernen Smart-Home-Features sucht und keinen Raspberry Pi administrieren möchte, ist mit dem ESP32 Upgrade Board ideal bedient.

---

## Produkt & Bezugsquellen

- 🛒 [ESP32 Board für OpenSprinkler 3.3 — Upgrade](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
- 📝 [Upgrade-Board Blogartikel](https://opensprinklershop.de/2026/04/06/upgrade-board/)

---

## Weiter: [[de/Installation]] | [[de/Firmware-Update]] | [[de/RainMaker]] | [[de/MCP-Server]]
