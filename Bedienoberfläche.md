# Bedienoberfläche (Web UI)

Die OpenSprinkler Web-Oberfläche ist über jeden modernen Browser erreichbar: `http://<controller-ip>`

---

## Startseite

Die Startseite zeigt:
- **Geräteuhr** (Datum/Uhrzeit)
- **Aktiver Wetterdienst** und Wasserstand-%
- **Regen-/Sensor-Status**
- **Zonen-Übersicht**: Welche Zonen aktiv sind

### Zonen-Attribute

| Attribut | Beschreibung |
|----------|-------------|
| **Name** | Frei wählbarer Zonenname |
| **Typ** | Standard, RF, Remote, HTTP, GPIO |
| **Master** | Als Master-Zone verwenden |
| **Regen ignorieren** | Läuft auch bei Regenverzögerung |
| **Sensor 1/2 ignorieren** | Ignoriert Sensor-Sperren |
| **Sequentiell** | Gruppe für sequentielle Ausführung |
| **Deaktiviert** | Zone dauerhaft deaktivieren |

---

## Menü-Funktionen

- **Regenverzögerung**: Alle Bewässerungen für N Stunden verzögern
- **Alle Zonen stoppen / Pause**: Sofort stoppen oder pausieren
- **Manuelles Starten**: Einzelne Zone mit frei wählbarer Dauer

---

## Cloud-Zugriff (OpenThings Cloud)

Mit aktiviertem **OTC-Token** ist Fernzugriff von überall möglich:
- Einstellbar unter **Optionen → OpenThings Cloud**
- Kostenlos, kein Abo

---

## Weiter: [[Programme]] | [[Optionen]] | [[Analog-Sensor-API]]
