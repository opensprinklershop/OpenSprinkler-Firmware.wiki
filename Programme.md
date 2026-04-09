# Bewässerungsprogramme

OpenSprinkler unterstützt bis zu **40 Programme** mit flexibler Zeitplanung.

---

## Programm erstellen

Unter **Programme → Neues Programm**:

### Zeitplan-Typen

| Typ | Beschreibung |
|-----|-------------|
| **Wochentage** | Feste Wochentage |
| **Gerade/Ungerade Tage** | Gerade oder ungerade Monatstage |
| **Intervall** | Alle N Tage |
| **Einmalig** | Genau ein Datum |

### Startzeiten

- Bis zu **4 feste Startzeiten** pro Programm
- **Wiederholungsstartzeiten**: Start + Intervall + Anzahl Wiederholungen

### Zonendauern

- 0 s bis 18 h (**1-Sekunden-Genauigkeit**)
- Dauer 0 = Zone im Programm überspringen

---

## Sequentielle Zonengruppen

| Gruppe | Verhalten |
|--------|-----------|
| **Sequential (S)** | Zonen laufen nacheinander |
| **Parallel (P)** | Zonen laufen gleichzeitig |
| **Gruppe 1–3** | Innerhalb einer Gruppe sequentiell, Gruppen parallel |

> Empfehlung: Nicht mehr als 4 Zonen gleichzeitig.

---

## Wetter-basierte Anpassungen

- **Wasserstand (%)**: Skaliert alle Programmdauern automatisch
- **Wettereinschränkungen**: Überspringen bei Frost, Regen oder Wind

---

## Weiter: [[Optionen]] | [[Analog-Sensor-API]] | [[FAQ]]
