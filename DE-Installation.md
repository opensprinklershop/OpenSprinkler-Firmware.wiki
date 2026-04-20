# Installation und Verkabelung

> Diese Seite beschreibt die vollständige Hardware-Installation von OpenSprinkler: Sicherheitshinweise, Verkabelung, Erweiterungsboards und das optionale Ethernet-Modul.

---

## Sicherheitshinweise

> ⚠️ **AC-Modell (internationale Nutzer)**: Verwenden Sie ausschließlich einen **24VAC-Transformator**, der der **Netzspannung Ihres Landes** entspricht. Ein ungeeigneter Transformator kann den Controller beschädigen. Falls kein passender 24VAC-Transformator verfügbar ist, wählen Sie stattdessen das **DC-Modell** (6–24 VDC; v3.4 nutzt USB-C). Schließen Sie **niemals** Netzspannung direkt an den Controller an.

> ⚠️ **OpenSprinkler ist nicht wasserdicht**: Bei Außenmontage unbedingt in einem [wetterfesten Gehäuse](https://www.amazon.com/Orbit-57095-Weather-Resistant-Outdoor-Mounted-Controller/dp/B000VYGMF2) montieren.

> 💡 **Video-Anleitungen**: Auf der [OpenSprinkler-Supportseite](https://support.opensprinkler.com) stehen Video-Tutorials zur Verfügung.

---

## Hardware-Schnittstelle

### OpenSprinkler v3.4 (aktuelles Modell)

![OpenSprinkler v3.4 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3

![OpenSprinkler v3.0–3.3 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

### OpenSprinkler Pi (OSPi)

![OpenSprinkler Pi Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg)

---

## Zonen-Verkabelungsdiagramm

![Zonen-Verkabelungsdiagramm](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

### Grundlagen

- Jedes Ventilmagnet hat **zwei Drähte**. Sammeln Sie **einen Draht von jedem Ventil** (über Hauptcontroller und alle Erweiterungen) und bündeln Sie diese zu einem **COM-Kabel (gemeinsame Rückleitung)**. Schließen Sie dieses an die **COM-Klemme** des Controllers an (nicht an GND).
- OpenSprinkler hat **zwei COM-Klemmen**: Diese sind intern verbunden; Sie können jede davon nutzen.
- Der zweite Draht jedes Ventils geht an den jeweiligen Zonenanschluss (1, 2, 3 ...).

### Polarität

- **AC-Ventile** haben keine Polarität – jeder Leiter kann COM oder Zonenleiter sein.
- **Latch-Ventile sind polarisiert** – verbinden Sie den **positiven Leiter** (üblicherweise Rot) mit **COM** und den negativen Leiter (üblicherweise Schwarz) mit einem Zonenanschluss.
- Manche DC-Non-Latch-Ventile sind ebenfalls polarisiert: Positiv → COM, Negativ → Zonenausgang.

### Master-Ventil / Pumpenrelais

Falls Sie ein Master-Ventil oder Pumpenstartrelais haben, schließen Sie es an einen beliebigen Zonenanschluss an – OpenSprinkler definiert Master-/Pumpen-Zonen per Software.

---

## Schritt 1: Vorbereitung

Beschriften und entfernen Sie sorgfältig alle Drähte von Ihrem bisherigen Bewässerungscontroller. Typischerweise finden Sie:

- **Stromversorgungsdrähte** (falls Sie die vorhandene Stromversorgung weiterverwenden möchten)
- Einen **COM-Draht** (gemeinsame Rückleitung)
- Einen oder mehrere **Zonendrähte**
- (Optional) Einen **Master-Zone/Pumpenstartrelais**-Draht
- (Optional) **Regen-/Boden-/Durchfluss-Sensor**-Drähte

---

## Schritt 2: OpenSprinkler verdrahten

Beachten Sie die Hardware-Schnittstellen-Abbildungen oben sowie das Zonen-Verkabelungsdiagramm.

OpenSprinkler verwendet **abnehmbare Klemmenblöcke** für einfache Verdrahtung. Um einen Block abzuziehen, fassen Sie ihn fest an einem Ende, wackeln leicht und ziehen heraus. Drähte vollständig einstecken und Schrauben fest anziehen.

### Stromversorgung

| Modell | Anschluss |
|--------|-----------|
| **v3.4 AC** | 24VAC-Transformator an den **roten** Barrel-Jack. Bei Kabelenden: mitgelieferten Schraubklemmenadapter verwenden. |
| **v3.0–3.3 AC** | 24VAC-Drähte an den **orangefarbenen** Klemmenblock. Keine Polarität (AC). |
| **v3.4 DC** | USB-C-Kabel an den USB-C-Anschluss (PWR). |
| **v3.0–3.3 DC und Latch** | DC-Adapter in den **schwarzen** Barrel-Jack. Hinweis: Die **COM**-Klemme ist **positiv (+)**. |

### Sensoranschlüsse

- **Sensordrähte an SN1 + GND** (oder **SN2 + GND** für zweiten Sensor) anschließen.
- OpenSprinkler verwendet **GND** (nicht COM) als gemeinsamen Anschluss für Sensoreingänge. **Sensorkabel NICHT an COM** anschließen.
- Beim **AC-Modell**: Falls ein Sensor 24VAC-Versorgung benötigt (z. B. Funksensoren), können die Stromdrähte an COM und GND angeschlossen werden (liefert 24VAC).
- **DC- und Latch-Modelle** liefern **kein 24VAC** – solche Sensoren können hier nicht direkt betrieben werden.

---

## Schritt 3: Erweiterungsboards (optional)

> ⚠️ **Controller vor dem Verdrahten von Erweiterungen immer ausschalten!**

> ⚠️ **Richtigen Anschluss prüfen**: Erweiterungsboards **nicht** in den „Ether"-Anschluss stecken (dieser ist für das Ethernet-Modul). Nur in den mit „Expander" beschrifteten Anschluss stecken.

![Expander vs. Ethernet-Anschluss](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

### Verkabelung der Erweiterung

1. Stecken Sie ein Ende des Verbindungskabels in den **Zonen-Erweiterungs-Port** des OpenSprinkler-Controllers (kodiert; passt nur in eine Richtung).
2. Das andere Ende:
   - **OpenSprinkler v3**: An eine der beiden Seiten des Erweiterungsboards (beide Seiten gleichwertig). Für mehrere Erweiterungen: Boards mit weiteren Kabeln verketten.
   - **OpenSprinkler Pi (OSPi)**: An den **IN**-Port des Erweiterungsboards. Für mehrere Boards: nach dem **OUT → IN**-Prinzip hintereinander schalten.

### DIP-Schalter konfigurieren

![DIP-Schalter Konfiguration](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/dip_switch.png)

Für **OpenSprinkler v3** muss jedes Erweiterungsboard einen **eindeutigen Index (1–4)** haben. Der DIP-Schalter befindet sich auf der Rückseite des Erweiterungsboards:

| Erweiterung | Index | DIP-Schalter Stellung |
|-------------|-------|----------------------|
| 1. Erweiterung | Index 1 | UNTEN – UNTEN |
| 2. Erweiterung | Index 2 | OBEN – UNTEN |
| 3. Erweiterung | Index 3 | UNTEN – OBEN |
| 4. Erweiterung | Index 4 | OBEN – OBEN |

> Für **OSPi** gibt es keinen DIP-Schalter – der Index ergibt sich aus der Reihenfolge der Verkettung.

### Zonenzuordnung

| Gerät | Zonen |
|-------|-------|
| Hauptcontroller | Zonen 1–8 |
| 1. Erweiterung | Zonen 9–24 |
| 2. Erweiterung | Zonen 25–40 |
| 3. Erweiterung | Zonen 41–56 |
| 4. Erweiterung | Zonen 57–72 |

### Zonenanzahl in der Software festlegen

Die Firmware erkennt automatisch den höchsten Erweiterungs-Index. Die **Gesamtzahl der Zonen muss jedoch manuell** in den Softwareeinstellungen gesetzt werden:

**Optionen bearbeiten → Zonenbehandlung → Anzahl Zonen**

Sie können auch mehr Zonen aktivieren als physisch vorhanden sind – diese werden dann als **virtuelle Zonen** genutzt (Remote/HTTP(S)/RF). Siehe [[DE-Bedienoberfläche]].

---

## Schritt 4: WLAN / Ethernet einrichten

### WLAN (alle OpenSprinkler v3 Versionen)

1. Beim ersten Start (oder nach WLAN-Reset) startet OpenSprinkler im **AP-Modus (Access Point)** und sendet eine SSID wie `OS_xxxxxx`, die auf dem LCD angezeigt wird.
2. Verbinden Sie Ihr Smartphone/Computer mit dieser offenen SSID.
   - *Android*: Bei „WLAN hat keine Internetverbindung" → **Akzeptieren** wählen.
3. Öffnen Sie einen Browser unter `192.168.4.1` für die **WLAN-Konfigurationsseite**.
4. SSID und Passwort Ihres Heimnetzwerks eingeben. BSSID und Kanal werden automatisch ausgefüllt.
5. **Verbinden** klicken. Bei erfolgreicher Verbindung startet der Controller im WLAN-Stationsmodus neu.
6. Drücken Sie Taste **B1** am Controller, um die zugewiesene **Geräte-IP** anzuzeigen. Diese IP im Browser oder in der OpenSprinkler-App eingeben.
   - Das Standard-Gerätepasswort lautet **opendoor**. Aus Sicherheitsgründen sofort nach der Einrichtung ändern!

### LAN (verkabeltes Ethernet) – ab OpenSprinkler v3.2

![Kabelgebundenes Ethernet](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_wired_ether.png)

1. **Hauptcontroller ausschalten**.
2. **OpenSprinkler v3.4**: Das Flachbandkabel fest in den mit **Ether** beschrifteten Anschluss stecken (rechts am Controller). **Nicht** in den Erweiterungs-Anschluss stecken!
3. **OpenSprinkler v3.2–3.3**: Das Flachbandkabel in das Ethernet-Modul stecken (kodiert; nur eine Richtung möglich).
4. Ein RJ45-Netzwerkkabel vom Router in das Modul stecken.
5. Controller einschalten. Er erkennt das Netzwerk und verbindet sich automatisch.

---

## WLAN zurücksetzen

So kehren Sie ohne Löschung anderer Einstellungen in den AP-Modus zurück:

- Controller eingeschaltet lassen; **B3 drücken und halten**, dann innerhalb von 1–2 Sekunden **B2 drücken** (wie `Strg+C`), bis „**Auf AP-Modus zurücksetzen?**" erscheint.
- Mit **B3** bestätigen.
- Alternativ über die App/Web-UI: **Optionen bearbeiten → Reset → WLAN zurücksetzen**.
- Falls beides nicht funktioniert: Factory-Reset durchführen (siehe unten).

---

## Passwort zurücksetzen

Falls Sie das Gerätepasswort vergessen haben:

1. Controller ausschalten und wieder einschalten.
2. Sobald das **OpenSprinkler-Logo** erscheint, **B3 gedrückt halten** bis „**Setup-Optionen**" angezeigt wird.
3. Wiederholt **B3 drücken** bis „**Passwort ignorieren**" erscheint. **B1** drücken, um **Ja** zu wählen.
4. **B3 gedrückt halten** bis der Controller neu startet.
5. Sie können sich jetzt mit einem beliebigen Passwort (oder leer) einloggen.
6. Aus Sicherheitsgründen sofort ein neues Passwort setzen und „Passwort ignorieren" wieder auf **Nein** stellen.

---

## Factory-Reset

> ⚠️ Ein Factory-Reset löscht alle Programme, Einstellungen, Protokolle und Daten. Falls Sie Zugang zum Controller haben, exportieren Sie vorher Ihre Konfiguration (**Seitenmenü → Konfiguration exportieren**).

**OpenSprinkler v3.x:**
1. Controller ausschalten und wieder einschalten.
2. Sobald das **OpenSprinkler-Logo** erscheint, **B1 gedrückt halten** bis „**Factory Reset?**" erscheint.
3. Antwort auf **Ja** stellen.
4. **B3 gedrückt halten** bis der Controller neu startet.

Nach dem Reset: Standardpasswort ist `opendoor`, WLAN ist im AP-Modus.

**OSPi:**
1. Terminal öffnen, in den Firmware-Ordner navigieren: `cd ~/OpenSprinkler-Firmware`
2. `done.dat` löschen: `sudo rm -f done.dat`
3. Raspberry Pi neu starten.

---

## Sensor-Einrichtung (Übersicht)

OpenSprinkler unterstützt **zwei unabhängige Sensoreingänge** (SN1, SN2):

| Sensortyp | Beschreibung | Anschluss |
|-----------|-------------|-----------|
| **Regensensor** | Stoppt Bewässerung bei Regen | SN1/SN2 + GND |
| **Bodenfeuchtesensor** | Stoppt bei ausreichend feuchtem Boden (binäres Signal) | SN1/SN2 + GND |
| **Programmschalter** | Startet Programm 1 (SN1) oder Programm 2 (SN2) per Tastendruck | SN1/SN2 + GND |
| **Durchflusssensor** | Misst Durchflussmenge in Echtzeit (nur SN1) | SN1 + GND (2-Draht) oder GND/+5V/SN1 (3-Draht) |

Für **analoge Sensoren** (z. B. analoge Bodenfeuchtemessung) verwenden Sie einen [Analog-Digital-Adapter](https://opensprinkler.com/product/a2dadapter/).

---

## Expander-Erkennung prüfen

![Expander-Erkennung im Web-UI](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

Nach dem Anschließen eines Erweiterungsboards:

1. Controller neu starten, damit Erweiterungen erkannt werden.
2. In der Web-UI: **Optionen bearbeiten → Zonenbehandlung → Anzahl Zonen** prüfen.
   - Wenn mehr als 8 Zonen angezeigt werden, wurde die Erweiterung erkannt.
   - Gewünschte Zonenanzahl aus der Dropdown-Liste auswählen.

---

## Technische Daten

| Eigenschaft | OpenSprinkler v3.x | OSPi |
|------------|-------------------|----|
| Eingangsspannung AC | 22–28 VAC | 22–28 VAC |
| Eingangsspannung DC | 6–24 VDC | — |
| Stromverbrauch | 0,5–0,9 W | 0,5 W + RPi |
| Anzahl Zonen | 8 (erweiterbar auf 72) | 8 (erweiterbar auf 200) |
| Ventiltreiber AC | 1 A/Zone (Triac) | 1 A/Zone (Triac) |
| Ventiltreiber DC | 2 A/Zone (MOSFET) | — |
| Ventiltreiber Latch | 6 A momentan/Zone | — |
| Abmessungen v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Weiter

- [[DE-Schnellstart]] – Kurzanleitung für die erste Inbetriebnahme
- [[DE-WLAN-Einrichtung]] – Erweiterte Netzwerkkonfiguration
- [[DE-Bedienoberfläche]] – Web-UI-Übersicht
- [[DE-Troubleshooting]] – Häufige Installationsprobleme und Lösungen
