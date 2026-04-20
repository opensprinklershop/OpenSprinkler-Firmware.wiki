# Heimautomatisierung – Integrationsübersicht

> OpenSprinkler lässt sich in verschiedene Heimautomatisierungssysteme integrieren. Diese Seite gibt einen Überblick über alle unterstützten Integrationsarten.

---

## Übersicht der Integrationsmöglichkeiten

| Integration | Methode | Komplexität | Beschreibung |
|-------------|---------|-------------|-------------|
| **MQTT** | Eingebaut | Einfach | Nativer MQTT-Support für Events und Befehle |
| **Home Assistant** | MQTT oder HA-Integration | Einfach | Offizieller HA-Integrations-Support |
| **OpenHAB** | Binding | Mittel | OpenHAB 1.x Binding + moderne Alternative |
| **Node-RED** | HTTP-API / MQTT | Einfach | Flexibles Flow-basiertes Automatisierungstool |
| **IFTTT** | Webhooks | Einfach | Einfache webbasierte Automatisierung |
| **Alexa / Google Home** | ESP RainMaker | Mittel | Sprachsteuerung via Amazon/Google |
| **REST-API** | HTTP | Für Entwickler | Vollständige API für eigene Integrationen |

---

## MQTT-Integration

OpenSprinkler unterstützt **MQTT nativ**. Der Controller kann Bewässerungsereignisse an einen MQTT-Broker publizieren und Steuerbefehle über MQTT empfangen.

### MQTT konfigurieren

1. **Optionen bearbeiten** (`Alt+O`) → **Integration** → **MQTT**.
2. Folgende Parameter eingeben:

| Parameter | Beschreibung | Beispiel |
|-----------|-------------|---------|
| **Broker-Host** | IP oder Hostname des MQTT-Brokers | `192.168.1.10` |
| **Broker-Port** | MQTT-Port | `1883` |
| **Benutzername** | MQTT-Authentifizierung (optional) | `mqttuser` |
| **Passwort** | MQTT-Passwort (optional) | `geheim` |
| **Client-ID** | Eindeutige ID für den Controller | `opensprinkler_01` |

3. **Benachrichtigungsereignisse** wählen: Welche Ereignisse sollen publiziert werden?
   - Programmstart/-stopp
   - Zonen ein/aus
   - Regenverzögerung
   - Sensortriggerwechsel
   - Durchflussrate

### MQTT-Topics

OpenSprinkler publiziert auf folgenden Topics (Standard-Präfix: `opensprinkler/`):

| Topic | Inhalt | Richtung |
|-------|--------|---------|
| `opensprinkler/availability` | `online` / `offline` | Publish |
| `opensprinkler/station/N` | `1` (ein) / `0` (aus) für Zone N | Publish |
| `opensprinkler/sensor/1` | Sensor-1-Status | Publish |
| `opensprinkler/raindelay` | Regenverzögerung aktiv/inaktiv | Publish |
| `opensprinkler/flowrate` | Durchflussrate (bei Durchflusssensor) | Publish |

> **Hinweis**: Die genauen Topics hängen von der Firmware-Version ab. Details in der [[de/API-Referenz]].

---

## Home Assistant (HA) Integration

### Methode 1: Offizielle HA-Integration (empfohlen)

OpenSprinkler wird von Home Assistant nativ unterstützt:

1. In Home Assistant: **Einstellungen → Geräte & Dienste → Integration hinzufügen**.
2. „OpenSprinkler" suchen und auswählen.
3. IP-Adresse und Passwort des Controllers eingeben.
4. Alle Zonen, Programme und Sensoren erscheinen automatisch als HA-Entities.

Die offizielle Integration ermöglicht:
- Zonen manuell ein-/ausschalten
- Programme starten
- Regenverzögerung setzen
- Sensor-Status überwachen
- Automatisierungen erstellen

### Methode 2: MQTT-Integration

Falls die native Integration nicht verfügbar ist oder mehr Flexibilität gewünscht wird:

```yaml
# configuration.yaml (Beispiel)
switch:
  - platform: mqtt
    name: "Bewässerung Zone 1"
    state_topic: "opensprinkler/station/0"
    command_topic: "opensprinkler/station/0/set"
    payload_on: "1"
    payload_off: "0"

sensor:
  - platform: mqtt
    name: "Regensensor"
    state_topic: "opensprinkler/sensor/1"
    value_template: "{{ value }}"
```

### Automatisierungsbeispiel

```yaml
# Bewässerung bei Regen automatisch stoppen
automation:
  - alias: "Bewässerung bei Regen stoppen"
    trigger:
      platform: state
      entity_id: sensor.opensprinkler_rain_sensor
      to: "1"
    action:
      service: opensprinkler.stop_all_stations
```

---

## Node-RED Integration

Node-RED ist ein visuelles Flow-basiertes Programmiertool, das sich ideal für die Steuerung von OpenSprinkler eignet.

### Über HTTP-API

```json
// Flow-Beispiel: Zone 1 für 5 Minuten einschalten
[
    {
        "id": "start-zone",
        "type": "http request",
        "method": "GET",
        "url": "http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300",
        "name": "Zone 1 starten (5 Min)"
    }
]
```

**API-Parameter**:
- `pw`: MD5-Hash des Passworts
- `sid`: Zonen-ID (0-basiert)
- `en`: `1` = einschalten, `0` = ausschalten
- `t`: Laufzeit in Sekunden

### Über MQTT

Node-RED MQTT-Nodes können direkt auf OpenSprinkler-Topics subscriben und publizieren. Dies ist die flexibelste Methode für komplexe Automatisierungen.

### Beispiel: Bewässerungsplan mit Wetterprüfung

```
[Inject: Täglich 7 Uhr] 
  → [HTTP: Wetter-API abfragen]
  → [Function: Regen prüfen]
  → [Wenn kein Regen: HTTP-API Zone starten]
  → [Delay 10 Min]
  → [HTTP-API Zone stoppen]
  → [MQTT: Status publizieren]
```

---

## OpenHAB-Integration

Vollständige Anleitung unter [[de/OpenHAB]].

**Kurzfassung**:
- **OpenHAB 1.x**: Legacy-Binding mit `openhab.cfg`-Konfiguration
- **OpenHAB 2.x+**: Modernes Binding über die OpenHAB UI installierbar
- Unterstützt GPIO-Modus (OSPi direkt) und HTTP-Modus (über REST-API)

---

## IFTTT-Integration

OpenSprinkler unterstützt **IFTTT Webhooks** für einfache webbasierte Automatisierungen.

### Konfiguration

1. **Optionen bearbeiten → Integration → IFTTT** → Webhooks-API-Key eingeben.
2. IFTTT-Applet erstellen mit dem Trigger „Webhooks → Receive a web request".
3. Ereignisname wählen, der mit OpenSprinkler übereinstimmt.

### Anwendungsbeispiele

- Bewässerungsbenachrichtigung an Smartphone senden
- Bewässerungsstart protokollieren (z. B. in Google Sheets)
- Wenn Regen vorhergesagt → Bewässerung deaktivieren

---

## Alexa & Google Home (via ESP RainMaker)

OpenSprinkler unterstützt **ESP RainMaker** für die Integration mit Amazon Alexa und Google Home.

Vollständige Anleitung unter [[de/RainMaker]].

**Schnellstart**:
1. **Optionen → Integration → RainMaker** konfigurieren.
2. Die ESP RainMaker-App installieren und den Controller verknüpfen.
3. In der Alexa- oder Google-Home-App den RainMaker-Skill aktivieren.
4. Sprachbefehle wie „Alexa, starte Zone 1" sind nun möglich.

---

## REST-API für eigene Integrationen

OpenSprinkler bietet eine vollständige REST-API für Entwickler:

```bash
# Alle Daten abrufen
GET http://192.168.1.122/ja?pw=HASH

# Zone 1 für 5 Minuten starten
GET http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300

# Alle Zonen stoppen
GET http://192.168.1.122/cv?pw=HASH&rsn=1

# Programm 1 starten
GET http://192.168.1.122/mp?pw=HASH&pid=0&uwt=0
```

Vollständige API-Dokumentation unter [[de/API-Referenz]].

---

## MCP-Server für KI-Integration

OpenSprinkler unterstützt das **Model Context Protocol (MCP)** für die Integration mit KI-Assistenten wie GitHub Copilot und Claude.

Vollständige Anleitung unter [[de/MCP-Server]].

---

## Tipps und Best Practices

| Tipp | Beschreibung |
|------|-------------|
| **MQTT für Echtzeit** | MQTT eignet sich am besten für Echtzeit-Events und schnelle Statusupdates. |
| **HTTP-API für Befehle** | Für direkte Steuerungsbefehle (Zone starten/stoppen) ist die HTTP-API oft einfacher. |
| **Sicherheit** | Für Fernzugriff immer HTTPS oder einen sicheren Tunnel (VPN/OTC) verwenden. |
| **Passwort-Hash** | Die API verwendet den MD5-Hash des Passworts – niemals das Klartext-Passwort in Skripten speichern. |
| **DHCP-Reservierung** | Weisen Sie dem Controller eine feste IP über DHCP-Reservierung zu, damit Integrationen nicht durch IP-Änderungen brechen. |

---

## Weiter

- [[de/OpenHAB]] – Detaillierte OpenHAB-Binding-Konfiguration
- [[de/RainMaker]] – Alexa/Google Home via ESP RainMaker
- [[de/MCP-Server]] – KI-Integration (GitHub Copilot, Claude)
- [[de/API-Referenz]] – Vollständige REST-API-Dokumentation
- [[de/MQTT-Sensor]] – MQTT-Sensoren konfigurieren
