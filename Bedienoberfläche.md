# Bedienoberfläche

> OpenSprinkler bietet eine vollständige webbasierte Benutzeroberfläche, die auf Smartphones, Tablets und Desktop-Computern in jedem modernen Browser funktioniert. Zusätzlich können Sie die kostenlose **OpenSprinkler-App** (iOS, Android, macOS) verwenden.

---

## LCD-Display und Tastensteuerung

![LCD-Display](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

Das 128×64-OLED-Display zeigt Uhrzeit, Zonenstatus, Systemstatus und Sensorinformationen.

### Anzeigesymbole auf dem LCD

- **Master 1** (falls aktiviert) wird als Buchstabe `M` angezeigt; **Master 2** als `N`.
- Standardmäßig zeigt das LCD den Status der ersten 8 Zonen am Hauptcontroller (`MC`). Jede laufende Zone wird mit einer dreizeichigen Animation dargestellt: `. o O`
- **B3 drücken**, um zwischen Gruppen zu wechseln: `MC` (Hauptcontroller), `E1`, `E2`, `E3` ... (Erweiterungsgruppen).
- Bei inaktivem System wird `(System Idle)` oben angezeigt.
- Im **Remote-Extension-Modus** wird ein Radar-Symbol 📡 angezeigt.
- Bei aktivem **Pause-Queue** oder **Regenverzögerung** wird ein Uhrsymbol 🕒 angezeigt.
- Bei konfiguriertem **Sensor 1** erscheint ein Buchstabe für den Typ:
  - `r`: Regensensor
  - `s`: Bodenfeuchtesensor
  - `p`: Programmschalter
  - `f`: Durchflusssensor
  - Aktivierter Regensensor: 🌧️, aktiver Bodenfeuchtesensor: 💧
- **Sensor 2** folgt demselben Schema.

---

### Tastenbelegung (vollständige Referenz)

| Taste / Kombination | Funktion |
|---------------------|---------|
| **B1 kurz drücken** | IP-Adresse, Port und OTC-Status anzeigen |
| **B2 kurz drücken** | MAC-Adresse anzeigen |
| **B3 kurz drücken** | Zwischen Hauptcontroller (`MC`) und Expandergruppen (`E1`, `E2` ...) wechseln |
| **B1 gehalten** | Alle Zonen sofort stoppen |
| **B2 gehalten** | Controller neu starten |
| **B3 gehalten** | Programm manuell starten |
| **B1 + B2** | B1 halten, dann B2 drücken (wie `Strg+C`) → Gateway-IP (Router) anzeigen |
| **B2 + B1** | Externe (WAN) IP anzeigen |
| **B2 + B3** | Zeitstempel der letzten Wetterdienst-Antwort anzeigen |
| **B3 + B2** | In AP-Modus zurücksetzen (WLAN-Neukonfiguration) |
| **B1 + B3** | *(Nur intern)* Schnelltestprogramm starten (2 s pro Zone) |
| **B3 + B1** | Zeitstempel des letzten Neustarts und Neustartgrund anzeigen |

**Beim Booten – solange das OpenSprinkler-Logo zu sehen ist:**

| Taste beim Start | Funktion |
|-----------------|---------|
| **B1** | Factory-Reset starten |
| **B2** | Internen Testmodus starten |
| **B3** | Setup-Optionen aufrufen |

---

## Web-Oberfläche – Übersicht

### Lokal zugreifen

1. Taste **B1** drücken, um die Geräte-IP und den HTTP-Port anzuzeigen (z. B. `192.168.1.122:80`).
2. Browser öffnen und `http://<IP-Adresse>` eingeben.
3. Standardpasswort: **`opendoor`** (nach dem ersten Login sofort ändern).
4. In der OpenSprinkler-App: **Gerät manuell hinzufügen** → IP-Adresse eingeben.

### Fernzugriff (via OTC)

1. In den Optionen einen **OpenThings Cloud (OTC) Token** konfigurieren.
2. In der App: statt der IP den **OTC-Token** eingeben.
3. Über den Browser: `https://cloud.openthings.io/forward/v1/<token>` aufrufen.
4. Kein Port-Forwarding am Router erforderlich.

---

## Startseite (Homepage)

Die Startseite bietet eine Übersicht aller Zonen, den aktuellen Systemstatus und Wetterbedingungen:

- **Wetter-Icon** und aktuelle **Temperatur/Niederschlagsinfo**
- **Gerätezeit**
- **Bewässerungspegel (% Watering)** – globale Skalierung der Laufzeiten
- **Zonenkarten** – Status jeder Zone
- **Gerätestatus** – am unteren Rand

Das **Glocken-Icon 🔔** (oben rechts) erscheint bei verfügbaren Benachrichtigungen.  
Das **Menü-Icon ☰** (oben links) öffnet das Seitenmenü.

### Gerätestatus-Fußzeile

Die Fußzeile zeigt in dieser Prioritätsreihenfolge:

1. System-Aktivierungs-/Deaktivierungsstatus
2. Aktuell laufende Zonen
3. Aktiver Pause-Queue / Regenverzögerungsstatus
4. Bei Inaktivität: letzte gelaufene Zone oder „System Idle"

Zusätzlich bei aktivierten Funktionen:
- **Aktueller Durchfluss** (wenn Durchflusssensor aktiviert)
- **Gesamtstromaufnahme** (wenn Zonen aktiv)
- **Überstromwarnung** (bei erkanntem Überstrom)

---

## Seitenmenü

Das Seitenmenü öffnen Sie jederzeit durch **Wischen von links nach rechts** oder Tippen auf das **☰-Icon** oben links.

| Menüpunkt | Funktion |
|-----------|---------|
| **Sites verwalten** | Mehrere Controller verwalten (nur in der mobilen App) |
| **Konfiguration exportieren/importieren** | Einstellungen und Programme sichern oder wiederherstellen |
| **Über** | App-Version, Firmware-Version und Hardware-Version anzeigen |
| **Lokalisierung** | Anzeigesprache ändern |
| **OpenSprinkler.com Login** | (Optional) Cloud-Synchronisation für Zonenfotos und Konfigurationssync |
| **Betrieb deaktivieren** | Zonenbetrieb deaktivieren (z. B. bei längerer Pause) |
| **Passwort ändern** | Gerätepasswort ändern |
| **OpenSprinkler neu starten** | Software-Neustart durchführen |
| **Systemdiagnose** | Detaillierte Diagnosedaten: letzter Neustart, letzter Wetterabruf, OTC-Status |

---

## Zonenkarten

Jede Zone (Station) wird als Karte dargestellt. Das **⚙️-Icon** neben dem Zonennamen öffnet den **Attributdialog**.

### Basiseinstellungen

- **Zonenname**: Bis zu 32 Zeichen. Enthält der Name als letzte 5 Zeichen einen Zahlenwert, wird beim Überschreiten des Durchflusses eine **Durchfluss-Warnung** ausgelöst (z. B. `Vorgarten 1.357`).
- **Master verwenden**: Falls aktiviert, wird die zugeordnete Masterzone gleichzeitig mit dieser Zone aktiviert.
- **Regen/Sensor1/Sensor2 ignorieren**: Zone ignoriert manuelle Regenverzögerung oder Sensor(en).
- **Deaktivieren**: Zone deaktivieren und ausblenden.

### Erweiterte Einstellungen

- **Sequentielle Gruppe**: Zone einer **sequentiellen Gruppe** (`A–D`) oder der **Parallel-Gruppe** (`P`) zuweisen.
  - Zonen in derselben Gruppe laufen **nacheinander**.
  - Zonen in verschiedenen Gruppen können **gleichzeitig** laufen.
  - **Parallel (P)**: Läuft unabhängig von allen anderen Zonen.

### Zonentypen (Virtuelle Zonen)

| Typ | Beschreibung |
|-----|-------------|
| **Standard** | Normaler Bewässerungsausgang (Standard) |
| **RF** | Steuert RF-Funksteckdosen via externem Sender (433/315 MHz) |
| **Remote Station (IP)** | Steuert eine Zone auf einem anderen OpenSprinkler (IP + Port + Zonen-Index) |
| **Remote Station (OTC)** | Wie IP-Remote, aber via OpenThings Cloud Token (geräteübergreifend) |
| **GPIO** | Schaltet einen GPIO-Pin direkt (High/Low konfigurierbar) |
| **HTTP** | Sendet HTTP-GET-Anfrage beim Aktivieren/Deaktivieren der Zone |
| **HTTPS** | Wie HTTP, aber verschlüsselt |

---

## Fußzeilenmenü

Das **Fußzeilenmenü** (Raster-Icon #️⃣, unten rechts) bietet schnellen Zugriff auf häufige Aktionen:

| Aktion | Tastenkürzel |
|--------|-------------|
| Programme voranzeigen | `Alt+V` |
| Protokolle anzeigen | `Alt+L` |
| Regenverzögerung ändern | `Alt+D` |
| Zonenbetrieb pausieren | `Alt+U` |
| Einmal-Programm starten | `Alt+R` |
| Programme bearbeiten | `Alt+P` |
| Optionen bearbeiten | `Alt+O` |
| Alle Zonen stoppen | — |
| Deaktivierte Zonen anzeigen/ausblenden | — |

> 💡 Auf Laptop/Desktop können Sie das Menü auch mit der Taste `M` öffnen.

---

## Zone manuell starten / stoppen

**Starten**: Zonenkarte antippen → Laufzeit eingeben → Bestätigen.  
Falls eine andere Zone der **gleichen sequentiellen Gruppe** läuft, erscheint ein **„Sofort starten"**-Kontrollkästchen.

**Stoppen**: Laufende Zonenkarte antippen → Bestätigen.  
Bei weiteren Zonen in der Warteschlange derselben Gruppe erscheint **„Verbleibende Zonen vorrücken"**.

---

## Regenverzögerung

Über **Fußzeilenmenü → Regenverzögerung ändern** eine benutzerdefinierte Verzögerung (in Stunden) setzen.  
Betroffene Zonen stoppen sofort. Zum Aufheben: Statusbalken unten klicken oder Verzögerung auf `0` setzen.

---

## Zonenbetrieb pausieren

Pausiert alle aktiven und wartenden Zonen:

- Laufende Zonen stoppen sofort und werden beim Ablauf des Timers wieder aufgenommen.
- Programme, deren Startzeit in das Paus-Fenster fällt, werden verschoben.
- Die Fußzeile zeigt den **Paus-Status**.

Pausierung ändern oder aufheben: Statusbalken klicken oder **Fußzeilenmenü → Pause ändern**.

---

## Protokolle (Logs)

OpenSprinkler zeichnet auf: **Zonenaktivitäten**, **Regenverzögerungen**, **Sensors-Events**, **Durchflussvolumen** und **Änderungen des Bewässerungspegels**.

Zugriff: **Fußzeilenmenü → Protokolle anzeigen** (`Alt+L`)

- **Optionen-Tab**: Start- und Enddatum wählen (Standard: letzte 7 Tage).
- **Tabellen-Tab**: Tabellarische Ansicht.

---

## Optionen bearbeiten

Über **Fußzeilenmenü → Optionen bearbeiten** (`Alt+O`) alle Controller-Einstellungen konfigurieren. Ausführliche Beschreibung aller Optionen unter [[Optionen]].

---

## Einmal-Programm (Run-Once)

**Fußzeilenmenü → Einmal-Programm** (`Alt+R`) startet ein **einmaliges** Programm ohne es dauerhaft zu speichern. Laufzeiten aus einem bestehenden Programm laden oder manuell eingeben.

---

## Weiter

- [[Programme]] – Bewässerungsprogramme erstellen und verwalten
- [[Optionen]] – Alle Einstellungsoptionen im Detail
- [[Installation]] – Hardware und Verkabelung
- [[Troubleshooting]] – Probleme beheben
