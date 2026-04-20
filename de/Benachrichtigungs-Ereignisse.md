# Benachrichtigungs-Ereignisse

OpenSprinkler unterstützt insgesamt **17 konfigurierbare Benachrichtigungsereignisse**, die über die Integrationskanäle **MQTT**, **E-Mail** und **IFTTT** gesendet werden können.

> 📍 Erreichbar über: **Optionen bearbeiten → Integrationen → Benachrichtigungsereignisse** (im UI: „Ereignisse konfigurieren")

---

## Übersicht aller Ereignisse

| Nr. | Ereignis | Firmware-Konstante | UI-Schlüssel | Beschreibung |
|:---:|:---------|:-------------------|:-------------|:-------------|
| 0 | **Programmstart** | `NOTIFY_PROGRAM_SCHED` (0x0001) | `program` | Benachrichtigung bei Beginn eines geplanten Programms. |
| 1 | **Aktualisierung von Sensor 1** | `NOTIFY_SENSOR1` (0x0002) | `sensor1` | Statusänderung von Sensor 1 (Regen/Boden/Programm). |
| 2 | **Durchflusssensor aktualisieren** | `NOTIFY_FLOWSENSOR` (0x0004) | `flow` | Aktualisierung der Durchflussmesswerte. |
| 3 | **Wetterdienst aktualisieren** | `NOTIFY_WEATHER_UPDATE` (0x0008) | `weather` | Anpassung der Bewässerungsrate durch den Wetterdienst. |
| 4 | **Controller Neustart** | `NOTIFY_REBOOT` (0x0010) | `reboot` | Benachrichtigung, wenn der Controller neu gestartet wird. |
| 5 | **Bewässerungskreis beendet** | `NOTIFY_STATION_OFF` (0x0020) | `run` | Eine Station hat ihren Lauf beendet. Enthält Laufzeit und ggf. Durchflussvolumen. |
| 6 | **Aktualisierung von Sensor 2** | `NOTIFY_SENSOR2` (0x0040) | `sensor2` | Statusänderung von Sensor 2. |
| 7 | **Aktualisierung der Regenverzögerung** | `NOTIFY_RAINDELAY` (0x0080) | `rain` | Regenverzögerung wurde aktiviert, geändert oder deaktiviert. |
| 8 | **Start Bewässerungskreis** | `NOTIFY_STATION_ON` (0x0100) | `station` | Eine Station wurde eingeschaltet. |
| 9 | **Strömungswarnung** | `NOTIFY_FLOW_ALERT` (0x0200) | `flow_alert` | Durchfluss überschreitet den im Stationsnamen definierten Schwellenwert. |
| 10 | **Unter-/Überstrom-Fehler** | `NOTIFY_CURR_ALERT` (0x0400) | `curr_alert` | Unterstrom oder Überstrom erkannt – möglicher Hardware-Fehler. |
| 11 | **Monatlicher Wasserverbrauch** | `NOTIFY_MONTHLY_REPORT` (0x0800) | `monthly_report` | Monatliche Zusammenfassung des Wasserverbrauchs. |
| 12 | **Kein Durchfluss Alarm** | `NOTIFY_NOFLOW` (0x1000) | `noflow` | Kein Durchfluss erkannt trotz aktiver Zone – mögliche Verstopfung oder Pumpenausfall. |
| 13 | **Rohrbruch Alarm** | `NOTIFY_PIPE_BURST` (0x2000) | `pipe_burst` | Anomal hoher Durchfluss erkannt – möglicher Rohrbruch. |
| 14 | **Überwachung Warnstufe niedrig** | `NOTIFY_MONITOR_LOW` (0x4000) | `warning_low` | Monitoring-Sensor meldet niedrige Warnstufe. |
| 15 | **Überwachung Warnstufe mittel** | `NOTIFY_MONITOR_MID` (0x8000) | `warning_med` | Monitoring-Sensor meldet mittlere Warnstufe. |
| 16 | **Überwachung Warnstufe hoch** | `NOTIFY_MONITOR_HIGH` (0x10000) | `warning_high` | Monitoring-Sensor meldet hohe Warnstufe. |

---

## Benachrichtigungskanäle

Alle Ereignisse werden über die konfigurierten Integrationskanäle gesendet:

| Kanal | Konfiguration | Beschreibung |
|:------|:-------------|:-------------|
| **MQTT** | Server, Port, Benutzer, Passwort | Nachrichten an ein MQTT-Topic senden. Ideal für Heimautomatisierung (z. B. Home Assistant, Node-RED). |
| **E-Mail** | SMTP-Server, Absender, Empfänger | E-Mail-Benachrichtigungen bei ausgelösten Ereignissen. |
| **IFTTT** | Webhooks-Schlüssel | Integration mit IFTTT-Applets für benutzerdefinierte Automatisierungen. |
| **InfluxDB** | Server-URL, Token, Bucket | Messdaten an eine InfluxDB-Instanz senden (z. B. für Grafana-Dashboards). |

---

## Technische Details

Die Benachrichtigungsereignisse werden als **Bitmasken** in den Controller-Optionen gespeichert:

| Bitmaske | Abdeckung |
|:---------|:----------|
| **Option `o49` (`ife`)** | Bits 0–7 (Ereignisse 0–7) |
| **Option `ife2`** | Bits 8–15 (Ereignisse 8–15) |
| **Option `ife3`** | Bits 16+ (Ereignisse 16+) |

Jedes Bit repräsentiert ein Ereignis. Ist das Bit gesetzt, wird die Benachrichtigung aktiviert.

### Beispiel: Bitmaske berechnen

Um z. B. **Programmstart** (Bit 0), **Controller Neustart** (Bit 4) und **Überstrom** (Bit 10) zu aktivieren:

```
Bit 0 = 0x0001 = 1
Bit 4 = 0x0010 = 16
Bit 10 = 0x0400 = 1024

Gesamtmaske = 1 + 16 + 1024 = 1041

→ o49 (ife)  = 1 + 16 = 17   (Bits 0–7)
→ ife2       = 1024 >> 8 = 4  (Bits 8–15)
```

---

## Empfohlene Konfiguration

### Für die meisten Benutzer

Nur die wichtigsten Ereignisse aktivieren:

| Ereignis | Grund |
|:---------|:------|
| **Unter-/Überstrom-Fehler** (`curr_alert`) | Erkennung von Kabelbruch oder defektem Magnetventil |
| **Rohrbruch Alarm** (`pipe_burst`) | Sofortige Warnung bei anomal hohem Durchfluss |
| **Controller Neustart** (`reboot`) | Erkennung unerwarteter Neustarts |

### Für fortgeschrittene Überwachung

Zusätzlich:

| Ereignis | Grund |
|:---------|:------|
| **Bewässerungskreis beendet** (`run`) | Protokollierung aller Bewässerungszyklen mit Laufzeit und Durchfluss |
| **Durchflusssensor** (`flow`) | Durchflussüberwachung in Echtzeit |
| **Monatlicher Wasserverbrauch** (`monthly_report`) | Regelmäßige Verbrauchsübersicht |

### Empfehlung

> ⚠️ **Vermeiden Sie** die gleichzeitige Aktivierung aller Ereignisse, insbesondere **Start Bewässerungskreis** (`station`) bei kurzen Laufzeiten, da dies zu Nachrichtenflut und erheblichen Verzögerungen führen kann. Bei zu vielen Benachrichtigungen können kurze Bewässerungszyklen übersprungen werden.

---

## Weiter

- [[de/Optionen|Optionen]] – Zurück zur Optionenübersicht
- [[de/Heimautomatisierung]] – MQTT, Home Assistant, Node-RED, IFTTT
- [[de/MCP-Server]] – KI-Integration mit Benachrichtigungsdaten
- [[de/API-Referenz]] – REST API Dokumentation

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
