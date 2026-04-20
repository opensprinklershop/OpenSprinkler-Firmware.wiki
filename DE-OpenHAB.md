# OpenHAB-Integration

> OpenSprinkler lässt sich über das **OpenHAB OpenSprinkler Binding** in OpenHAB 1.3.0 und neuere Versionen integrieren. Dieses Binding unterstützt zwei Betriebsmodi: **GPIO-Modus** (direkter Raspberry-Pi-GPIO-Zugriff) und **HTTP-Modus** (REST-API über Netzwerk).

---

## Überblick

| Eigenschaft | Details |
|-------------|---------|
| Binding-Name | OpenSprinkler Binding |
| Unterstützte Versionen | OpenHAB 1.3.0 und neuer |
| OpenSprinkler-Modi | GPIO (direkt via RPi) und HTTP (via REST-API) |
| OpenHAB 2.x/3.x/4.x | Separates Binding verfügbar (empfohlen für neuere Versionen) |

---

## Voraussetzungen

- OpenHAB 1.3.0+ (für Legacy-Binding) oder OpenHAB 2.x+ (für neues Binding)
- OpenSprinkler-Controller im selben Netzwerk erreichbar
- Geräte-IP-Adresse und MD5-Hash des Gerätepassworts

### MD5-Hash des Passworts berechnen

Die OpenSprinkler-REST-API benötigt den **MD5-Hash** des Gerätepassworts (Standard: `opendoor`):

```bash
# Linux / macOS Terminal
echo -n "opendoor" | md5sum | awk '{print $1}'
# Ergebnis: de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Oder mit md5:
echo -n "IhrPasswort" | md5
```

---

## OpenHAB 1.x Binding – Konfiguration

### 1. Binding installieren

Kopieren Sie die Binding-JAR-Datei in den `addons`-Ordner Ihrer OpenHAB-Installation:

```
/opt/openhab/addons/org.openhab.binding.opensprinkler-*.jar
```

### 2. openhab.cfg konfigurieren

Fügen Sie folgende Zeilen zu Ihrer `openhab.cfg`-Datei hinzu:

```properties
# OpenSprinkler Binding Konfiguration
# Modus: http für Netzwerkzugriff (empfohlen), gpio für direkten GPIO-Zugriff (nur OSPi)
opensprinkler:mode=http

# IP-Adresse des OpenSprinkler-Controllers
opensprinkler:httpUrl=http://192.168.1.122

# MD5-Hash des Gerätepassworts (Standard-Passwort: opendoor)
opensprinkler:password=de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Aktualisierungsintervall in Millisekunden (Standard: 60000 = 1 Minute)
opensprinkler:refreshInterval=60000
```

> **Hinweis**: Beim GPIO-Modus (`opensprinkler:mode=gpio`) ist der OpenHAB-Server direkt auf dem Raspberry Pi mit OpenSprinkler Pi (OSPi) installiert. Die `httpUrl`- und `password`-Parameter entfallen dann.

### 3. Items-Konfiguration

Erstellen Sie eine `.items`-Datei (z. B. `irrigation.items`) in Ihrem `items`-Ordner:

```
// Bewässerungszone 1 (Zonen-Index beginnt bei 0)
Switch Station_0  "Zone 1 – Vorgarten"   { opensprinkler="station:0" }
Switch Station_1  "Zone 2 – Hintergarten" { opensprinkler="station:1" }
Switch Station_2  "Zone 3 – Rasen"        { opensprinkler="station:2" }
Switch Station_3  "Zone 4 – Blumen"       { opensprinkler="station:3" }

// Regensensor (Sensor-Index beginnt bei 0)
Contact Rain_Sensor "Regensensor" { opensprinkler="sensor:0" }
```

**Erklärung**:
- `station:N` – Steuerung der Zone N (0-basierter Index; Zone 1 in der UI = Index 0).
- `sensor:N` – Zustand des Sensors N (0-basierter Index; 0 = Sensor 1 in der UI).

### 4. Sitemap konfigurieren

Fügen Sie die Items in Ihre Sitemap ein:

```
sitemap irrigation label="Bewässerung" {
    Frame label="Zonen" {
        Switch item=Station_0 label="Zone 1 – Vorgarten"
        Switch item=Station_1 label="Zone 2 – Hintergarten"
        Switch item=Station_2 label="Zone 3 – Rasen"
        Switch item=Station_3 label="Zone 4 – Blumen"
    }
    Frame label="Sensoren" {
        Text item=Rain_Sensor label="Regensensor [MAP(rain.map):%s]"
    }
}
```

### 5. Map-Datei für den Regensensor

Erstellen Sie die Datei `transform/rain.map` für die leserliche Darstellung:

```
OPEN=Kein Regen
CLOSED=Regen erkannt
-=Unbekannt
NULL=Unbekannt
```

---

## OpenHAB 2.x / 3.x / 4.x (empfohlen für neuere Installationen)

Für OpenHAB 2.x und neuere Versionen existiert ein **aktualisiertes OpenSprinkler Binding**, das vollständig in die OpenHAB UI integriert ist:

1. **Binding installieren**: OpenHAB UI öffnen → Einstellungen → Bindings → „OpenSprinkler" suchen → Installieren.
2. **Thing konfigurieren**: Neues Thing vom Typ „OpenSprinkler Bridge" hinzufügen und IP-Adresse sowie Passwort eingeben.
3. **Channels**: Jede Zone erscheint automatisch als Channel; Items können direkt verknüpft werden.

Ausführliche Dokumentation: [OpenHAB Community Forum](https://community.openhab.org) oder [OpenHAB Add-ons Dokumentation](https://www.openhab.org/addons/).

---

## Beispiel: Bewässerungsregel in OpenHAB

```
// Bewässerung täglich um 6 Uhr morgens für 10 Minuten
rule "Morgendliche Bewässerung"
when
    Time cron "0 0 6 * * ?"
then
    Station_0.sendCommand(ON)   // Zone 1 einschalten
    Thread::sleep(600000)       // 10 Minuten warten
    Station_0.sendCommand(OFF)  // Zone 1 ausschalten
end

// Bewässerung bei aktivem Regensensor überspringen
rule "Regensensor-Sperre"
when
    Item Rain_Sensor changed to CLOSED
then
    if (Station_0.state == ON) {
        Station_0.sendCommand(OFF)
        logInfo("Bewässerung", "Bewässerung aufgrund von Regen gestoppt")
    }
end
```

---

## Tipps und Hinweise

- **Zonenindex**: In der OpenSprinkler-API ist der Index **0-basiert** – Zone 1 in der UI entspricht Index 0 im Binding.
- **Passwort-Hash**: Stellen Sie sicher, dass Sie den MD5-Hash des Passworts verwenden, nicht das Klartext-Passwort.
- **Gleichzeitige Zonen**: Beachten Sie die sequentiellen Gruppen-Einstellungen in OpenSprinkler – manche Zonen sind standardmäßig sequentiell und können nicht gleichzeitig laufen.
- **MQTT als Alternative**: Für einfachere Integration können Sie auch [[DE-Heimautomatisierung#mqtt-integration|MQTT]] verwenden, das nativ von OpenSprinkler unterstützt wird.

---

## Weiter

- [[DE-Heimautomatisierung]] – Übersicht aller Integrationsmöglichkeiten
- [[DE-API-Referenz]] – Vollständige REST-API-Dokumentation
- [[DE-MQTT-Sensor]] – MQTT-Integration konfigurieren
- [OpenHAB Community Forum](https://community.openhab.org) – Hilfe und Diskussionen
