# Fehlerbehebung (Troubleshooting)

> Diese Seite enthält die häufigsten Fehlerbehebungsschritte. Für weitere technische Unterstützung besuchen Sie das [Support-Portal](https://support.openthings.io) oder das [Community-Forum](https://opensprinkler.com/forums/). Lesen Sie vor einer Support-Anfrage bitte die [[de/FAQ]] und die häufigen Probleme auf dieser Seite.

---

## Hardware- und Firmware-Version ermitteln

Bevor Sie Support suchen, müssen Sie die Hardware- und Firmware-Version Ihres OpenSprinkler kennen.

**Hardware-Version finden:**
- **App/Web-UI**: Seitenmenü (☰) öffnen → **Über** antippen.
- **Beim Neustart**: Controller kurz aus- und einschalten – die Hardware-Version wird beim Booten kurz auf dem LCD angezeigt.
- **Aufkleber**: Auf der Rückseite des Gehäuses befindet sich oft ein Aufkleber mit der Version.

**Firmware-Version finden:**
- **App/Web-UI**: Seitenmenü (☰) → **Über** → Firmware-Version steht dort.
- **Beim Neustart**: Firmware-Version wird beim Booten kurz auf dem LCD angezeigt.

**Versionen verstehen:**

| Begriff | Beispiel | Beschreibung |
|---------|---------|-------------|
| **Hardware** | `v3.3`, `OSPi` | Physische Version; nur durch neuen Controller änderbar. |
| **Firmware** | `2.2.1(3)` | Software auf dem Controller; aus Punkt-Version und Build-Nummer. |
| **App** | `2.4.90` | Mobil-App / Web-UI; aktualisiert sich automatisch. |

---

## Verkabelung und Magnetventile

### Ventilwiderstand messen (Solenoid-Widerstandstest)

Bevor Sie das System zum ersten Mal einschalten, führen Sie einen **Widerstandstest** durch. Dazu benötigen Sie ein **Multimeter** im Widerstandsmessmodus (Ω).

1. System ausschalten. Widerstand **nie** bei eingeschaltetem System messen!
2. Widerstand zwischen **COM-Leiter** und **jedem Zonen-Leiter** einzeln messen.
3. Ergebnisse prüfen:

| Messwert | Bedeutung |
|----------|-----------|
| **20–60 Ω** | Normal – 24VAC-Standardventil |
| **~0 Ω** | Kurzschluss – defektes Ventil oder Kabelfehler |
| **>1000 Ω** | Durchgebranntes Ventil oder unterbrochenes Kabel |
| **4–10 Ω** | Wahrscheinlich ein Latch-Ventil – Ventil auf „Latch/Latching"-Beschriftung prüfen |

---

### AC-Spannung zwischen COM und Zone obwohl Zone aus

Falls kein Verbraucher (Magnetventil) angeschlossen ist, ist das Messen von **Streuspannung** normal – auch wenn keine Zone eingeschaltet ist. Das ist **kein Fehler des Controllers**. Die Streuspannung verschwindet, sobald Ventile angeschlossen sind.

---

### Mehrere Zonen schalten sich beim Einschalten sofort ein

Wahrscheinlich wurde ein **DC-Adapter** an einem **AC-Modell** verwendet. AC-Modelle benötigen einen **Wechselstrom-Adapter** (24VAC). Prüfen Sie den Aufkleber am Adapter: Die Ausgangsspannung muss als **24V AC** angegeben sein. Bei Unsicherheit mit einem Multimeter messen.

---

### Zonen schalten sich ein, aber nicht aus (nur durch Stromtrennung)

Gleiche Ursache: **DC-Adapter** an einem **AC-Modell** verwendet. Adapter wechseln.

---

### Keine Zone schaltet sich ein / Stromaufnahme sehr niedrig (<100 mA)

- Prüfen ob Controller eingeschaltet ist (LCD aktiv?). Falls nicht: Stromadapter mit Multimeter prüfen.
- **COM-Leiter** prüfen: Loser oder defekter COM-Leiter verhindert das Schalten aller Zonen.
- **Sicherung prüfen**: Stromversorgung trennen, Gehäuse öffnen, Sicherung (unten links auf der Platine) prüfen. Durchgebrannte Sicherung deutet auf einen Kurzschluss hin.
- Sofortiger Widerstandstest empfohlen!

---

### Einige Zonen funktionieren, andere nicht

Zuerst Solenoid-Widerstandstest durchführen. Bei normalen Widerstandswerten: Gehäuse öffnen, Platine auf Beschädigungen fotografieren (Brandstellen, Verfärbungen, aufgeblähte Bauteile). Support-Ticket mit Foto öffnen.

---

## Stromversorgung und Erweiterungen

### Controller startet nicht

1. **Alles trennen**: Stromversorgung trennen, alle Peripheriegeräte entfernen (Erweiterungen, Ethernet-Modul, Sensoren).
2. **Stromadapter prüfen**: Mit Multimeter prüfen. 24VAC-Adapter sollte ~24–30 VAC ausgeben; 7,5VDC-Adapter sollte 7,5 VDC ausgeben. Bei 0 oder sehr niedrigem Wert: Adapter ersetzen.
3. **Sichtprüfung**: Gehäuse öffnen, Sicherung und sichtbare Beschädigungen prüfen.
4. **Support kontaktieren**: Falls Adapter in Ordnung und kein Schaden sichtbar – Strom anschließen (ohne Peripherie), Problem beschreiben und klares Foto der Platine beifügen.

---

### Nach Anschluss des Erweiterungsboards startet der Controller nicht mehr

Das passiert, wenn das Erweiterungsboard versehentlich in den **Ethernet-Modul-Anschluss** gesteckt wurde statt in den **Expander-Anschluss**.

**Sofort Strom trennen**, Erweiterungsboard entfernen und in den richtigen Anschluss (beschriftet „Expander") stecken.

![Expander vs. Ethernet-Anschluss](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

---

### Erweiterungsboard wird vom Controller nicht erkannt

![Erweiterungserkennung im Web-UI](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

1. **Anschluss prüfen**: Steckt das Board im richtigen Port (siehe oben)?
2. **Controller neu starten**: Ermöglicht die erneute Erkennung.
3. **In der UI prüfen**: **Optionen bearbeiten → Zonenbehandlung → Anzahl Zonen**:
   - Mehr als 8 verfügbare Zonen = Erweiterung wurde erkannt. Gewünschte Zonenanzahl aus Dropdown wählen.
   - Immer noch 8 = Kabel oder Erweiterungsboard defekt → Support-Ticket mit Austauschbitte öffnen.

---

### Erweiterungsboard erkannt, aber Zonen funktionieren nicht

1. **Erkennung bestätigen** (siehe oben).
2. **COM-Leiter prüfen**: Alle Zonen (auch auf Erweiterungen) benötigen einen gemeinsamen COM-Leiter an der **COM-Klemme des Hauptcontrollers**.
3. **Solenoid-Widerstandstest** durchführen.
4. **Zonen am Hauptcontroller testen**: Falls die ersten 8 Zonen dasselbe Problem zeigen, liegt es wahrscheinlich an einer defekten Sicherung oder dem COM-Leiter. Andernfalls ist es ein erweiterungsspezifisches Problem.

---

### Mehrere Erweiterungen anschließen

1. **Controller ausschalten** (immer vor dem Ändern der Erweiterungen).
2. **Erweiterungen verketten**: Mitgeliefertes Flachbandkabel verwenden.
3. **Eindeutigen DIP-Index setzen**: Jedes Board **muss** einen einzigartigen Index haben (1–4). Bei doppeltem Index kann der Controller die Boards nicht unterscheiden.
4. **Einschalten und prüfen**: Alle Erweiterungen sollten erkannt werden.

---

## Reset und Konfiguration

### Standard-Gerätepasswort

Nach einem Factory-Reset ist das Standard-Passwort `opendoor`. Es gibt **keinen Benutzernamen**. Dies ist das Passwort für die OpenSprinkler-Homepage – nicht Ihr opensprinkler.com-Login oder Ihr WLAN-Passwort.

> 🔒 Aus Sicherheitsgründen sofort nach dem ersten Login ein neues Passwort setzen!

---

### Passwort vergessen – Zugang zum Controller wiederherstellen

1. Controller neu starten.
2. Sobald das **OpenSprinkler-Logo** erscheint, **B3 gedrückt halten** bis „**Setup-Optionen**" angezeigt wird.
3. Wiederholt **B3 drücken** bis „**Passwort ignorieren**" erscheint. **B1** oder **B2** drücken, um **Ja** zu wählen.
4. **B3 gedrückt halten** bis der Controller neu startet.
5. Sie können sich jetzt mit beliebigem Passwort (oder leer) einloggen.
6. Sicherheitshinweis: Sofort neues Passwort setzen und „Passwort ignorieren" wieder auf **Nein** stellen.

---

### WLAN nach Router-/SSID-/Passwort-Wechsel zurücksetzen

**In AP-Modus zurücksetzen**: **B3** halten, dann innerhalb von 1–2 Sekunden **B2** drücken (wie `Strg+C`). Bestätigen. Controller startet im AP-Modus. Dann [[de/WLAN-Einrichtung]] in der Schnellstartanleitung folgen.

Falls das nicht funktioniert: Factory-Reset durchführen (siehe unten).

---

### Factory-Reset durchführen

> ⚠️ Ein Factory-Reset löscht alle Programme, Einstellungen, Protokolle und Daten. Falls Sie noch Zugang haben, vorher **Konfiguration exportieren** (Seitenmenü).

**OpenSprinkler v3.x:**
1. Controller neu starten; sobald das **OpenSprinkler-Logo** erscheint, **B1 gedrückt halten** bis „**Factory Reset?**" erscheint.
2. Antwort auf **Ja** bestätigen.
3. **B3 gedrückt halten** bis Controller neu startet.
4. Nach Reset: Standard-Passwort `opendoor`, WLAN im AP-Modus.

**OSPi:**
1. Terminal öffnen: `cd ~/OpenSprinkler-Firmware`
2. `sudo rm -f done.dat`
3. Pi neu starten.

---

### Konfiguration sichern

Regelmäßige Exporte erleichtern die Wiederherstellung nach Updates oder Resets.

**Normaler Zugang**:  
Seitenmenü (☰) → **Konfiguration exportieren** → Datei speichern.

**Kein normaler Zugang (Blank-Page-Problem)**:  
Auf `/ja` zugreifen: `http://<IP>/ja` im Browser aufrufen und den JSON-Inhalt speichern.

---

## WLAN und Netzwerk

### WLAN-Verbindungsprobleme

Falls Ihr OpenSprinkler v3.x sich nicht mit Ihrem WLAN verbinden kann, prüfen Sie:

1. **Modus prüfen**: Befindet sich der Controller noch im **AP-Modus**? (LCD zeigt 4 Zeilen, schnell blinkender Punkt). Falls ja: WLAN-Konfiguration aus der Schnellstartanleitung folgen.
2. **Router/SSID/Passwort geändert?** [[de/Schnellstart#schritt-7-wlan-reset-falls-nötig|WLAN-Reset]] durchführen.
3. **Router-Kompatibilitäts-Checkliste** (ESP8266/ESP32 benötigt):

| Einstellung | Empfehlung |
|-------------|-----------|
| **Frequenzband** | Nur **2,4 GHz** (kein 5 GHz!). Unterschiedliche SSIDs für 2,4 und 5 GHz verwenden. |
| **Sicherheit** | **WPA2-PSK (AES)** oder WPA2/WPA gemischt. **WPA3-only und Enterprise vermeiden**. |
| **Funkmodus** | 2,4 GHz auf Wi-Fi-Modus **b/g/n (kein ax)** stellen. |
| **Kanalbreite** | **20 MHz**; bevorzugt Kanal **1, 6 oder 11**. |
| **Band-Steering** | **Deaktivieren** (Smart Connect / Band-Steering aus). |
| **PMF/802.11w** | Auf **Optional** setzen (nicht „Erforderlich"). |
| **AP-Isolation** | **Deaktivieren** (Client-Isolation, MAC-Filterung, Captive Portal aus). |
| **Legacy-Modus** | 2,4 GHz Legacy-Modus **aktivieren**, WMM und Airtime-Fairness **deaktivieren**. |

4. **Weiteres Troubleshooting**: Falls weiterhin Probleme:
   - Mit einem anderen WLAN (z. B. WLAN-Hotspot vom Smartphone, 2,4 GHz) testen.
   - Ihr Router-Modell + „ESP8266" googeln für bekannte Kompatibilitätsprobleme.
5. **LAN-Modul verwenden**: Das optionale [Ethernet-Modul](https://opensprinkler.com/product/wired_ethernet/) umgeht WLAN vollständig.

---

### LAN-Verbindungsprobleme (kabelgebundenes Ethernet)

1. **LEDs prüfen**: Am RJ-45-Stecker: eine LED sollte dauerhaft leuchten (Link), die andere blinkt (Traffic). Falls nicht: anderes Kabel und anderen Router-/Switch-Port versuchen.
2. **PoE deaktivieren**: OpenSprinkler ist **nicht PoE-kompatibel**. PoE am betreffenden Port im Router deaktivieren.
3. **DHCP-Einstellung**: DHCP aktiviert lassen; **DHCP-Reservierung** (IP-zu-MAC) im Router für feste IP-Zuweisung nutzen. Bei statischer IP: Gateway-IP, DNS und Subnetzmaske alle korrekt und kompatibel setzen.
4. **Dedizierten Router nutzen**: Bei sehr ausgelastetem Netzwerk kann ein dedizierter Router für OpenSprinkler helfen.
5. **Auto-Neustart-Programm**: Falls der Controller anfangs verbindet, aber die Verbindung verliert, kann ein tägliches Neustart-Programm helfen (`:>reboot`).

---

### Lokaler Zugriff funktioniert, aber kein Fernzugriff

Fernzugriff erfordert einen **OpenThings Cloud (OTC) Token**.

Prüfen: Seitenmenü → **Systemdiagnose** → OTC-Status muss **Verbunden** sein.

In der OpenSprinkler-App: OTC-Token statt IP-Adresse verwenden.

---

## UI, App, Uhrzeit und LCD

### Leere Seite beim Öffnen des Controllers

1. **Firmware zu alt**: Firmware-Version älter als `2.2.0`? Update auf die neueste Version durchführen.
2. **Fehler prüfen**: Desktop-Browser öffnen → **Entwicklerkonsole** aktivieren (z. B. Chrome: F12 → Konsole). Controller-Homepage öffnen und Fehler notieren.
3. **UI-Quelle zurücksetzen**: Falls benutzerdefiniertes UI verwendet wird: `http://<ip>/su` aufrufen und **UI Source** auf Standard zurücksetzen.
4. **API-Test**: `http://<ip>/ja` im Browser aufrufen. Falls **INVALID JSON** erscheint: gespeicherte Daten sind beschädigt.
5. **Beschädigung reparieren**: JSON-Daten prüfen (JSON-Validator nutzen), defektes Feld korrigieren und die reparierte `.json`-Datei als Konfiguration importieren.
6. **Factory-Reset**: Falls Daten nicht reparierbar, Factory-Reset durchführen.

---

### Programm-Änderungen werden nicht gespeichert

Typischerweise ein Problem mit älteren Firmware-Versionen. Firmware auf die neueste Version aktualisieren.

---

### Uhrzeit falsch

OpenSprinkler bezieht die Uhrzeit automatisch aus **Standortdaten** (Zeitzone) und **NTP** (Netzwerkzeit).

1. **Standort und Internet prüfen**:
   - **Optionen bearbeiten → Standort** korrekt eingetragen?
   - Bei statischer IP: Gateway-IP, DNS und Subnetzmaske korrekt?
   - Hat der Controller Internet-Zugang (kein Firewall-Block)?
2. **Zeitzone manuell setzen** (falls nötig):
   - Standort-Feld leeren (X-Symbol) → Zeitzone-Dropdown wird editierbar.
3. **NTP-Einstellungen prüfen**:
   - **Optionen bearbeiten → Erweitert → NTP-Sync** aktiviert?
   - NTP-Server `0.0.0.0` = automatisch (empfohlen).
4. **Kein Internet? Zeit manuell setzen**:
   - **NTP-Sync deaktivieren** → **Gerätezeit** wird editierbar. Manuell setzen.

---

### Zone läuft obwohl Regenverzögerung oder Regensensor aktiv

Die Zone hat wahrscheinlich das Attribut **„Regen ignorieren"** oder **„Sensor ignorieren"** aktiviert. ⚙️-Icon neben dem Zonennamen antippen → Attributdialog öffnet sich.

---

### Programm läuft nicht wie geplant

- Ist das Programm **aktiviert**?
- Ist die **Gerätezeit korrekt**?
- Gibt es eine aktive **Regenverzögerung** oder einen **aktiven Regensensor**?
- Ist **„Wetterkorrektur verwenden"** aktiviert und der **Bewässerungspegel 0%**?
- Benachrichtigungen aktivieren (E-Mail, MQTT oder IFTTT) → **Programmstart**-Ereignis – Sie werden informiert, wenn ein Programm aufgrund von 0% Bewässerungspegel oder aktiver Wetterbeschränkung übersprungen wird.

---

### LCD-Display funktioniert nicht / Ersatz

**Unter Garantie** (Kauf innerhalb eines Jahres): Support-Ticket öffnen, kostenlosen Ersatz anfragen.

**Außerhalb der Garantie**: Ersatz bei [Amazon](https://www.amazon.com) oder [AliExpress](https://www.aliexpress.com) suchen. Für OpenSprinkler v3.x und OSPi v2.x: `"I2C OLED 0.96"` suchen (Teilenummer `SSD1315` oder `SSD1306`). **Pin-Reihenfolge muss `GND, VCC, SCL, SDA`** sein (häufigster Typ). Nicht `VCC, GND, SCL, SDA` verwenden!

Austausch: Controller ausschalten, Gehäuse öffnen, vorhandenes LCD vorsichtig abziehen, neues LCD einstecken, einschalten und testen.

---

## OSPi-spezifische Probleme

### Kompilierungsfehler

OpenSprinkler-Firmware kompiliert auf modernem Raspberry Pi OS (Debian Bullseye/Bookworm/Trixie). Die meisten Fehler entstehen durch ein veraltetes OS/Toolchain. **Raspberry Pi OS aktualisieren** sollte die Fehler beheben. Falls weiterhin Probleme: Fehlermeldung googeln.

---

### GPIO-Fehler

Falls die Firmware läuft, aber GPIO-Fehler auftreten:

- **Berechtigungsproblem**: Als root ausführen (`sudo ...`) oder GPIO-Geräte für den Nutzer freigeben.
- In Docker: `--privileged`-Parameter hinzufügen oder GPIO-Geräte mappen.

---

### Stromversorgungsprobleme bei OSPi

1. **OSPi ausschalten**, Peripheriegeräte entfernen, RPi vom OSPi trennen.
2. **RPi direkt per USB betreiben**: Falls er normal startet und WLAN stabil ist, liegt das Problem am OSPi.
3. **Stromadapter prüfen**: Multimeter an 24VAC-Adapter → sollte ~24–30 VAC ausgeben.
4. **Kurzschluss prüfen**: Widerstand zwischen **+5V/VIN** und **GND** messen (rote Messspitze an +5V, schwarze an GND). Sollte sich auf >4,5 kΩ einpendeln. Bei <4 kΩ liegt ein Kurzschluss vor.
5. **Sichtprüfung**: Sicherung und sichtbare Beschädigungen prüfen.
6. **+5V-Rail prüfen**: Adapter in Ordnung, kein Kurzschluss, kein sichtbarer Schaden? RPi getrennt lassen, Strom anschließen → LED auf OSPi sollte leuchten, DC-Spannung zwischen +5V und GND sollte ~5,0 V sein.
7. **Stromaufnahme des RPi**: Falls alle Tests bestanden – RPi wieder anschließen, einschalten. Falls Problem weiterhin besteht: RPi zieht zu viel Strom. RPi zusätzlich per USB mit Strom versorgen. Besonders RPi 4 & 5 benötigen extra Stromzufuhr.

---

### Factory-Reset bei OSPi

```bash
cd ~/OpenSprinkler-Firmware
sudo rm -f done.dat
sudo reboot
```

Alternativ: gesamten Ordner löschen und Firmware neu installieren.

---

### Debug-Meldungen aktivieren

```bash
cd ~/OpenSprinkler-Firmware
sudo systemctl stop OpenSprinkler.service
# In defines.h: #define ENABLE_DEBUG einkommentieren
sudo ./build.sh ospi
sudo ./OpenSprinkler  # Im Vordergrund ausführen → Debug-Meldungen erscheinen
# Nach Debug: defines.h wiederherstellen, neu bauen, Service neu starten
sudo systemctl start OpenSprinkler.service
```

---

## Weiter

- [[de/FAQ]] – Häufige Fragen und Antworten
- [[de/Installation]] – Hardware und Verkabelung
- [[de/Firmware-Update]] – OTA-Update-Anleitung
- [Support-Portal](https://support.openthings.io) – Offizieller Support
