# Schnellstart-Anleitung

> **Ziel:** OpenSprinkler in 15–30 Minuten anschließen, ins WLAN einbinden und das erste Programm einrichten.  
> Ausführliche Informationen finden Sie unter [[DE-Installation]] und [[DE-Bedienoberfläche]].

---

## Hardware-Übersicht

### OpenSprinkler v3.4 (aktuelles Modell)

![OpenSprinkler v3.4 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3 (ältere Modelle)

![OpenSprinkler v3.0–3.3 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

---

## Schritt 1: Verkabelung und Hardware

### Ventile anschließen

![Zonen-Verkabelungsdiagramm](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

Jedes Magnetventil hat **zwei Drähte**:

1. **COM-Draht** (gemeinsame Rückleitung): Verbinden Sie **einen Draht von jedem Ventil** zu einem gemeinsamen Kabel und führen Sie dieses zur **COM-Klemme** am Controller.
2. **Zonendrähte**: Der zweite Draht jedes Ventils geht an die jeweilige Zonenklemme (Zone 1, 2, 3 ...).

> ⚠️ **AC-Modell**: Verwenden Sie einen **24VAC-Transformator** (passend zur Netzspannung Ihres Landes).  
> ⚠️ **DC-/Latch-Modell**: Verwenden Sie einen DC-Adapter (6–24 VDC). Beim **v3.4 DC** ist USB-C der Stromanschluss.  
> ⚠️ **Latch-Modell**: Plusleiter (rot) → COM; Minusleiter (schwarz) → Zonenausgang.  
> ⚠️ OpenSprinkler ist **nicht wasserdicht** – bei Außenmontage ein wetterfestes Gehäuse verwenden.

Die grünen Klemmleisten lassen sich herausziehen, was die Verdrahtung erleichtert.

### Sensoren anschließen (optional)

- Sensordrähte an **SN1 + GND** (oder **SN2 + GND** für zweiten Sensor) anschließen.
- **Achtung**: Sensorkabel **nicht** an COM anschließen, nur an GND!

---

## Schritt 2: Erster Start – Access-Point-Modus

### LCD-Display beim Start

![LCD-Display](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

Beim ersten Start (oder nach einem WLAN-Reset) bootet OpenSprinkler in den **Access-Point-Modus (AP)**:

1. Auf dem LCD erscheint eine SSID wie **`OS_xxxxxx`** (z. B. `OS_A1B2C3`).
2. Am oberen LCD-Rand blinkt ein Punkt schnell – das zeigt den AP-Modus an.

---

## Schritt 3: WLAN einrichten

1. Verbinden Sie Ihr Smartphone oder Laptop mit dem WLAN **`OS_xxxxxx`** (kein Passwort nötig).
   - **Android**: Bei der Meldung „WLAN hat keine Internetverbindung" auf **Ja / Verbunden bleiben** tippen.
2. Öffnen Sie einen Browser und navigieren Sie zu **`http://192.168.4.1`**.
3. Es öffnet sich die **WLAN-Konfigurationsseite**:
   - **SSID**: Wählen Sie Ihr Heimnetzwerk aus der Liste oder geben Sie es manuell ein.
   - **Passwort**: Geben Sie das **Router-WLAN-Passwort** ein (nicht das OpenSprinkler-Passwort!).
   - BSSID und Kanal werden automatisch ausgefüllt.
4. Klicken Sie auf **Verbinden**.
5. OpenSprinkler startet neu und verbindet sich mit Ihrem WLAN.

> 💡 **Tipp**: Stellen Sie das Gerät während der Einrichtung in WLAN-Reichweite des Routers.

---

## Schritt 4: IP-Adresse ermitteln

Nach erfolgreichem WLAN-Login können Sie die zugewiesene IP-Adresse auf zwei Wegen abrufen:

1. **Taste B1 drücken** am Controller → Die IP-Adresse erscheint auf dem LCD (z. B. `192.168.1.122:80`).
2. **Im Router nachschauen**: Öffnen Sie die DHCP-Tabelle Ihres Routers und suchen Sie den Eintrag „OpenSprinkler" oder „esp\_xxxxxx".

---

## Schritt 5: Erster Login

1. Öffnen Sie in einem Browser `http://<IP-Adresse>` (z. B. `http://192.168.1.122`).
2. **Standardpasswort**: `opendoor`

> 🔒 **Sicherheitshinweis**: Ändern Sie das Passwort nach dem ersten Login unter **Optionen bearbeiten → Passwort ändern** im Seitenmenü.

---

## Schritt 6: App installieren

Installieren Sie die kostenlose **OpenSprinkler**-App:

- **iOS**: [App Store](https://apps.apple.com/app/opensprinkler/id1499936106)
- **Android**: [Google Play](https://play.google.com/store/apps/details?id=com.albahra.sprinklers)
- **macOS**: [Mac App Store](https://apps.apple.com/app/opensprinkler/id1499936106)

In der App wählen Sie **Gerät manuell hinzufügen** und geben die IP-Adresse ein.

### Fernzugriff (ohne VPN)

Für den Zugriff von unterwegs konfigurieren Sie einen **OpenThings Cloud (OTC) Token** unter **Optionen → Integration → OTC**. Den Token tragen Sie dann in der App statt der IP-Adresse ein.

---

## Schritt 7: WLAN-Reset (falls nötig)

Falls das falsche WLAN-Passwort eingegeben wurde oder der Router gewechselt wurde:

### Methode 1: Über Tasten (empfohlen)

1. Controller ist eingeschaltet und läuft.
2. Drücken und halten Sie **Taste B3**, dann drücken Sie innerhalb von 1–2 Sekunden auch **Taste B2** (ähnlich wie `Strg+C`).
3. Auf dem LCD erscheint „**Auf AP-Modus zurücksetzen?**".
4. Bestätigen Sie mit **B3**.
5. Führen Sie Schritt 3 erneut aus.

### Methode 2: Über die Web-UI

**Optionen bearbeiten → Reset → WLAN zurücksetzen**

### Methode 3: Factory-Reset (letzter Ausweg)

Falls die obigen Methoden nicht funktionieren:

1. Controller ausschalten, wieder einschalten.
2. Sobald das **OpenSprinkler-Logo** erscheint, **B1 gedrückt halten** bis „**Factory Reset?**" erscheint.
3. Antwort auf **Ja** stellen, dann **B3 gedrückt halten** bis der Controller neu startet.

> ⚠️ **Achtung**: Ein Factory-Reset löscht alle Programme, Einstellungen und Protokolldaten!

---

## Tastenreferenz (Kurzübersicht)

| Taste | Funktion |
|-------|---------|
| B1 kurz drücken | IP-Adresse anzeigen |
| B2 kurz drücken | MAC-Adresse anzeigen |
| B3 kurz drücken | Zwischen Controller (MC) und Expandergruppen wechseln |
| B1 gehalten | Alle Zonen sofort stoppen |
| B2 gehalten | Controller neu starten |
| B3 gehalten | Programm manuell starten |
| B3 + B2 | Zurück in AP-Modus (WLAN-Reset) |
| Beim Start B1 | Factory-Reset starten |

---

## Weiter

- [[DE-Installation]] – Ausführliche Verkabelung und Erweiterungsboards
- [[DE-Bedienoberfläche]] – Web-UI und alle Funktionen im Überblick
- [[DE-Programme]] – Bewässerungsprogramme erstellen
- [[DE-FAQ]] – Häufige Fragen und Antworten
