# Bewässerungsprogramme

> OpenSprinkler unterstützt bis zu **40 Programme**. Jedes Programm kann individuell konfiguriert werden mit Zeitplänen, Laufzeiten pro Zone, Wetterkorrekturen und Wiederholungen.

---

## Programme verwalten

Zugriff über **Fußzeilenmenü → Programme bearbeiten** (`Alt+P`).

Von hier aus können Sie Programme:
- **Hinzufügen** (➕ oben rechts)
- **Bearbeiten** (auf das Programm tippen)
- **Kopieren** (Kopiersymbol)
- **Löschen** (Löschsymbol)
- **Manuell starten** (Wiedergabe-Symbol)
- **Neu anordnen** (Pfeil-Symbol ⬆️)

---

## Programmeinstellungen

### Grundeinstellungen

| Einstellung | Beschreibung |
|-------------|-------------|
| **Programmname** | Bis zu 32 Zeichen. Unterstützt Anmerkungen (siehe unten). |
| **Aktiviert** | Programm aktivieren/deaktivieren ohne es zu löschen. |
| **Wetterkorrektur verwenden** | Wetterbasierte Anpassungen anwenden: aktueller Bewässerungspegel (%), Wetterbeschränkungen und Mehrtagesdurchschnitt (nur bei Intervallprogrammen). |
| **Datumsbereich aktivieren** | Programmbetrieb auf einen Datumsbereich beschränken. Beispiele: `05/15–09/15` (15. Mai bis 15. Sep.); `11/10–02/20` (10. Nov. bis 20. Feb. des Folgejahres). |
| **Startzeit** | Erste Startzeit (z. B. `8:15 Uhr`). Unterstützt auch **Sonnenauf-/-untergang** mit optionalem Versatz. |

---

### Programmtypen

| Typ | Beschreibung |
|-----|-------------|
| **Wöchentlich** | Läuft an ausgewählten **Wochentagen**. |
| **Intervall** | Läuft **alle N Tage** (1–128). Mit „Beginnt in": Versatz relativ zu heute (0 = heute, 1 = morgen usw.). Mehrtagesdurchschnitt der Wetterkorrektur gilt für diesen Typ. |
| **Einmalig** | Einmaliges Programm, das sich nach Ablauf **automatisch löscht**. |
| **Monatlich** | Läuft an einem bestimmten Tag **jedes Monats** (1 = 1. Tag, 0 = letzter Tag). |
| **Ungerade Tage** | Läuft nur an ungeraden Tagen (überspringt den 31. und den 29. Feb.). |
| **Gerade Tage** | Läuft nur an geraden Tagen. |

---

### Zonen-Laufzeiten

Laufzeit pro Zone, von **1 Sekunde bis 64.800 Sekunden (18 Stunden)**.

Unterstützt auch die Verwendung von **Sonnenaufgang bis -untergang** oder **Sonnenuntergang bis -aufgang** als Laufzeit.

---

### Zusätzliche Startzeiten

| Option | Beschreibung |
|--------|-------------|
| **Fest** | Bis zu 3 weitere Zyklen zu beliebigen Tageszeiten. |
| **Wiederholend** | Wiederholung in regelmäßigen Abständen (z. B. alle 45 Minuten für 8 weitere Zyklen). Nützlich für „Zyklus und Einweichen" (*cycle and soak*) bei langen Bewässerungszeiten. Kann über Mitternacht hinausgehen. |

---

## Programmvorschau

Über **Fußzeilenmenü → Programme voranzeigen** (`Alt+V`) können alle Programme visualisiert werden.

- **Heutiger Zeitplan** wird standardmäßig angezeigt; mit ⬅️/➡️ andere Tage durchsuchen.
- **Aktuelle Uhrzeit** als rosafarbene vertikale Linie. Zoomen und Verschieben möglich.
- **Farbige Balken** zeigen Laufzeiten und Programmnamen; auf einen Balken tippen öffnet den Programmeditor.

**Simulationsgenauigkeit**: Die Vorschau nutzt dieselbe Planungslogik wie die Firmware und berücksichtigt Master-Zonen, Zonenabstand, Master-Ein/Aus-Anpassungen und sequentielle Gruppen.

**Wetter und dynamische Ereignisse**:
- Regenverzögerung und Sensoren werden ignoriert (abhängig von Echtzeit-Bedingungen).
- Programme mit „Wetterkorrektur verwenden" skalieren nach dem aktuellen Bewässerungspegel:
  - **Manuell**: Gleicher % gilt für alle Vorschau-Tage.
  - **Zimmerman/ETo**: Aktueller % gilt nur für heute; alle anderen Tage nehmen 100% an.
  - Wetterbeschränkungen und Mehrtagesdurchschnitte gelten nur für den heutigen Zeitplan.

---

## Programmnamen-Anmerkungen

### Reihenfolge-Anmerkungen

Standardmäßig läuft ein Programm Zonen in aufsteigender Reihenfolge nach Index ab. Fügen Sie dem Programmnamen `>` gefolgt von einem Buchstaben an, um die Reihenfolge zu ändern:

| Kürzel | Reihenfolge |
|--------|------------|
| `>I` | Absteigend nach Zonen-Index |
| `>n` | Aufsteigend nach Zonenname |
| `>N` | Absteigend nach Zonenname |
| `>r` | Zufällige Reihenfolge |
| `>a` | Abwechselnd aufsteigend/absteigend nach Index |
| `>A` | Abwechselnd absteigend/aufsteigend nach Index |
| `>t` | Abwechselnd aufsteigend/absteigend nach Name |
| `>T` | Abwechselnd absteigend/aufsteigend nach Name |

**Beispiel**: Ein Programm mit dem Namen `Sommergarten >t` läuft beim ersten Mal in aufsteigender Reihenfolge nach Name, beim nächsten in absteigender, und wechselt danach ab.

### Neustart-Anmerkungen

Spezielle Programmnamen lösen automatische Neustarts aus:

| Name | Aktion |
|------|--------|
| `:>reboot` | Neustart wenn der Controller im Leerlauf ist (keine Zonen aktiv). |
| `:>reboot_now` | Sofortiger Neustart, unabhängig von laufenden Zonen. |

Beide Aktionen werden **eine Minute nach der geplanten Startzeit** verzögert. Mindestens eine Zone mit nicht-null Laufzeit muss im Programm enthalten sein (läuft aber nicht tatsächlich).

**Beispiel**: Ein Programm namens `:>reboot` täglich um `2:00 Uhr` startet → Controller wird täglich um 2 Uhr neu gestartet.

---

## Wetterkorrektur

### Anpassungsmethoden

| Methode | Beschreibung |
|---------|-------------|
| **Manuell** (Standard) | Bewässerungspegel (%) manuell einstellen. |
| **Zimmerman** | Automatische Berechnung basierend auf Temperatur, Luftfeuchtigkeit und Niederschlag. |
| **ETo (Evapotranspiration)** | Berechnung basierend auf Verdunstungsmessung. |
| **Benutzerdefiniert** | Eigenes Wetterdienstskript. |

### Wetterbeschränkungen

Verfügbar für alle Anpassungsmethoden (einschließlich Manuell):

| Beschränkung | Beschreibung |
|-------------|-------------|
| **Regen** | Bewässerung überspringen, wenn Gesamtregenprognose > eingestellter Wert über N Tage (z. B. 12,7 mm in den nächsten 3 Tagen). Wert 0 deaktiviert diese Regel. |
| **Temperatur** | Bewässerung überspringen, wenn aktuelle Temperatur < eingestelltem Wert (z. B. 10 °C). Wert -40 deaktiviert diese Regel. |
| **Kalifornien-Regel** | Legacy: Bewässerung überspringen wenn >2,54 mm Regen in den letzten 48 Stunden. |

### Wetterdaten-Anbieter

| Anbieter | Besonderheit |
|----------|-------------|
| **Apple** (Standard) | Weltweit, 10 Tage Prognose |
| **OpenMeteo** | Open-Source, weltweit |
| **AccuWeather** | API-Key erforderlich |
| **Weather Underground (WU)** | API-Key + PWS-Standort erforderlich |
| **DWD** | Nur für Deutschland |

---

## Sequentielle Gruppen und Parallelbetrieb

OpenSprinkler unterstützt sowohl **sequentiellen** als auch **parallelen** Zonenbetrieb:

| Gruppe | Verhalten |
|--------|-----------|
| **Gruppe A** (Standard) | Alle Zonen in Gruppe A laufen nacheinander |
| **Gruppen A–D** | Zonen in verschiedenen Gruppen laufen gleichzeitig |
| **Parallel (P)** | Zone läuft unabhängig von allen anderen Zonen |

**Beispiel**: Zonen 1–3 in Gruppe A, Zonen 4–6 in Gruppe B → Gruppe A und B können gleichzeitig bewässern.

> 💡 **Hinweis zu älteren Firmwares**: Frühere Versionen hatten ein einfaches „Sequentiell"-Flag. Dies wurde durch das Mehrgruppen-System ersetzt, das mehr Flexibilität bietet.

---

## Einmal-Programm (Run-Once)

**Fußzeilenmenü → Einmal-Programm** (`Alt+R`):

- Laufzeiten aus einem bestehenden Programm laden oder manuell eingeben.
- Alle relevanten Zonenattribute werden angewendet (Master, Sequentielle Gruppe usw.).
- Option: aktuellen Bewässerungspegel (%) anwenden.
- Falls das Programm als **Wiederholt** eingestellt wird, erstellt das System automatisch ein Einmal-Programm.
- **Planungsoptionen** bei bereits laufenden Zonen:
  - **Anhängen**: Nach vorhandenen Zonen ausführen.
  - **Vorne einfügen**: Jetzt ausführen und andere pausieren.
  - **Ersetzen**: Jetzt ausführen und andere abbrechen.

### Programm per Tasten starten

Programme können auch ohne WLAN über die Controller-Tasten gestartet werden:

1. **B3 gedrückt halten** bis „**Programm starten**" erscheint.
2. Wiederholt **B3 drücken**, um durch verfügbare Programme zu blättern.
3. **B3 gedrückt halten**, um das ausgewählte Programm zu starten.

### Manuell-Programm erstellen

Ein Programm, das nie automatisch läuft, aber manuell gestartet werden kann:

Neues Programm erstellen und auf **Deaktiviert** setzen. Es steht weiterhin für manuelle Starts und Einmal-Programme zur Verfügung.

---

## Weiter

- [[de/Bedienoberfläche]] – Web-UI und Zonensteuerung
- [[de/Optionen]] – Wettereinstellungen und alle Optionen
- [[de/FAQ]] – Häufige Fragen zu Programmen
