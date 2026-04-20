# OpenSprinkler Firmware — Wiki

![OpenSprinkler](https://opensprinkler.com/wp-content/uploads/2012/06/os-logo.png)

## 🌍 Sprachversionen / Languages

| Sprache | Startseite |
|---------|------------|
| Deutsch | [[Home]] |
| English | [[Home-EN]] |
| Français | [[Home-FR]] |
| Italiano | [[Home-IT]] |

Willkommen im offiziellen Wiki des **OpenSprinkler Firmware**-Projekts von [OpenSprinklerShop](https://opensprinklershop.de).

OpenSprinkler ist ein quelloffener, webbasierter Bewässerungscontroller, der als vollwertiger Ersatz für herkömmliche Sprinklersteuerungen konzipiert wurde. Das Gerät bietet eine intuitive Weboberfläche, Fernzugriff, wetterbasierende Bewässerungsanpassung sowie umfangreiche Integrationsmöglichkeiten in Heimautomatisierungssysteme.

---

## 📚 Wiki-Übersicht

### Einstieg

| Seite | Beschreibung |
|-------|-------------|
| [So funktioniert's](So-funktionierts) | Überblick: Einsatzbereiche, Voraussetzungen und Schritt-für-Schritt-Einrichtung |
| [[Schnellstart]] | Gerät anschließen, WLAN einrichten und in Betrieb nehmen (15 Minuten) |
| [[Installation]] | Ausführliche Hardware-Installation: Verkabelung, Erweiterungen, Ethernet-Modul |
| [[WLAN-Einrichtung]] | WiFi konfigurieren, Ethernet-Modul anschließen, statische IP einrichten |
| [[Firmware-Update]] | Over-the-Air (OTA) Firmware-Update für alle Hardwarevarianten |

### Bedienung

| Seite | Beschreibung |
|-------|-------------|
| [[Bedienoberfläche]] | Übersicht der Web-Benutzeroberfläche, LCD-Display und Tastensteuerung |
| [[Programme]] | Bewässerungsprogramme erstellen, Zeitpläne und Wetterkorrekturen |
| [[Optionen]] | Detaillierte Übersicht aller Controller-Einstellungen |
| [Benachrichtigungs-Ereignisse](Benachrichtigungs-Ereignisse) | Alle 17 konfigurierbaren Benachrichtigungsereignisse (MQTT, E-Mail, IFTTT) |

### Sensoren & Erweiterungen

| Seite | Beschreibung |
|-------|-------------|
| [[Analog-Sensor-API]] | Analogsensoren, ASB-Board, Modbus RS485 – vollständige API-Dokumentation |
| [[Modbus-Sensoren]] | Truebner SMT100, Aquaflex, TH100 und weitere Modbus-Bodenfeuchtigkeitssensoren |
| [Truebner Sensoren FAQ](Truebner-FAQ) | Fehlerbehebung bei Truebner Sensoren: Kabel, Spannung, Schnittstellen |
| [[FYTA-Sensoren]] | FYTA Cloud-Pflanzensensoren einrichten und integrieren |
| [[MQTT-Sensor]] | MQTT-Sensor konfigurieren und Daten empfangen |
| [[Remote-Sensor]] | Entfernte OpenSprinkler-Sensoren und Relaiszustände einbinden |

### Integration & API

| Seite | Beschreibung |
|-------|-------------|
| [[API-Referenz]] | Vollständige REST API Dokumentation für eigene Integrationen |
| [[MCP-Server]] | KI-Integration (GitHub Copilot, Claude) über das Model Context Protocol |
| [[RainMaker]] | ESP RainMaker / Alexa / Google Home Integration |
| [[Heimautomatisierung]] | Übersicht aller Heimautomatisierungs-Integrationen (MQTT, HA, Node-RED, IFTTT) |
| [[OpenHAB]] | OpenHAB-Binding für OpenSprinkler einrichten |

### Referenz

| Seite | Beschreibung |
|-------|-------------|
| [Plattform-Verfügbarkeit](Plattform-Verfügbarkeit) | Welche Funktionen auf welcher Hardware verfügbar sind (ESP32-C5, ESP8266, OSPi) |

### Hilfe & Referenz

| Seite | Beschreibung |
|-------|-------------|
| [[FAQ]] | Häufig gestellte Fragen – Vorkauf, Installation, Betrieb |
| [[Troubleshooting]] | Fehlerdiagnose und Schritt-für-Schritt-Lösungen |
| [[CHANGELOG]] | Versionshistorie der Firmware |

---

## Hardware-Varianten

| Modell | Beschreibung | Bild |
|--------|-------------|------|
| **OpenSprinkler v3.4** | Neueste Version mit USB-C (DC-Modell), kompaktes Gehäuse (125×79×25 mm) | ![v3.4](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg) |
| **OpenSprinkler v3.0–3.3** | Bewährt, 140×56×33 mm, Barrel-Jack-Anschluss | ![v3.0–3.3](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg) |
| **OpenSprinkler Pi (OSPi)** | Raspberry-Pi-basiert, bis 200 Zonen erweiterbar | ![OSPi](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg) |

### Strommodelle (v3.x)

| Modell | Spannungsversorgung | Ventiltypen | Besonderheit |
|--------|--------------------|-----------|-----------| 
| **AC** | 24VAC Transformator (Orange/Rot) | 24VAC Standardventile, Pumpenrelais | Einfachster Austausch bei vorhandener 24VAC-Verkabelung |
| **DC** | 6–24VDC (Barrel-Jack / USB-C) | 24VAC + DC-Ventile (nicht schaltend) | Flexibel, netzunabhängig, solar-tauglich |
| **Latch** | 6–24VDC (Barrel-Jack) | Nur Latchventile (polarisiert) | Für latching solenoids mit sehr niedrigem Haltestrom |

---

## Technische Daten (Kurzübersicht)

| Eigenschaft | OpenSprinkler v3.x | OpenSprinkler Pi (OSPi) |
|------------|-------------------|------------------------|
| Anzahl Zonen | 8 (erweiterbar auf 72) | 8 (erweiterbar auf 200) |
| Konnektivität | WLAN 2,4 GHz + optionales LAN | Raspberry Pi (WLAN/LAN) |
| Sensoranschlüsse | 2 × SN (Regen, Boden, Fluss, Schalter) | 2 × SN |
| LCD/Tasten | 128×64 OLED, 3 Tasten | 128×64 OLED, 3 Tasten |
| Firmware-Update | Over-the-Air (OTA) | Skript/Netzwerk |
| Stromverbrauch | 0,5–0,9 W | 0,5 W + RPi |
| Abmessungen v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Nützliche Links

| Link | Beschreibung |
|------|-------------|
| [opensprinklershop.de](https://opensprinklershop.de) | Offizieller Shop für Deutschland/Europa |
| [opensprinkler.com](https://opensprinkler.com) | Hersteller-Website |
| [GitHub Repository](https://github.com/opensprinklershop/OpenSprinkler-Firmware) | Quellcode der Firmware |
| [Support-Portal](https://support.openthings.io) | Offizieller Support |
| [Community-Forum](https://opensprinkler.com/forums/) | Nutzerforum |
| [API-Dokumentation](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) | REST API Referenz (englisch) |
| [Video-Tutorials](https://openthings.freshdesk.com/support/solutions/articles/5000860920) | Einführungsvideos |
