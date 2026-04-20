# Häufig gestellte Fragen (FAQ)

> Hier finden Sie Antworten auf die häufigsten Fragen zu OpenSprinkler. Für technischen Support besuchen Sie das [Support-Portal](https://support.openthings.io) oder das [Community-Forum](https://opensprinkler.com/forums/).

---

## Vor dem Kauf

**Was ist OpenSprinkler?**

OpenSprinkler ist ein quelloffener, webbasierter Bewässerungscontroller – ein vollwertiger Ersatz für herkömmliche Sprinklersteuerungen. Vorteile:

- **Intuitive Benutzeroberfläche**: Bedienung über Browser und kostenlose Apps statt Knöpfen und Schaltern.
- **Fernzugriff**: Zugriff von überall – zuhause, im Büro oder unterwegs.
- **Smarte Steuerung**: Nutzt Echtzeit-Wetterdaten für automatische Bewässerungsanpassungen (stoppt bei Regen, passt an Temperatur und Luftfeuchtigkeit an).
- **Konnektivitätsoptionen**: WLAN und kabelgebundenes Ethernet. Funktioniert lokal ohne Cloud oder mit optionalem Cloud-Fernzugriff.
- **Erweiterbar**: Hauptcontroller mit 8 Zonen, erweiterbar auf bis zu 72 (OS v3.x) oder 200 (OSPi).
- **Erweiterte Funktionen**: MQTT, Remote-Zonen, HTTP(S)-Zonen, E-Mail-Benachrichtigungen, RF-Stationen, Durchflusssensor, zwei Master-Zonen, wiederholende Startzeiten, Mehrsprachenunterstützung.

---

**Für wen ist OpenSprinkler geeignet?**

Für Privat- und Geschäftskunden: Gärtner, Landwirte, Golfplätze, Serviceprofis und Elektronik-Enthusiasten. Das System skaliert von wenigen Zonen bis zu großen Multi-Zonen-/Multi-Controller-Anlagen.

---

**Welche Hardware-Varianten gibt es?**

| Modell | Beschreibung |
|--------|-------------|
| **OpenSprinkler 3.x AC** | 24VAC-Transformator (Orange/Rot), Standard-Magnetventile und Pumpenrelais |
| **OpenSprinkler 3.x DC** | DC-Adapter (6–24 VDC; v3.4: USB-C), Standard-24VAC-Ventile + DC-Non-Latch |
| **OpenSprinkler 3.x Latch** | DC-Adapter, nur für schaltende (Latch-) Magnetventile |
| **OpenSprinkler Pi (OSPi)** | Raspberry-Pi-basiert, bis zu 200 Zonen, mehr Konfigurationsfreiheit |

---

**Wie wähle ich zwischen AC/DC/Latch-Modell?**

- **Pumpenrelais vorhanden?** → AC-Modell (unterstützt alle 24VAC-Pumpenrelais). DC mit Festkörperrelais (SSR) auch möglich.
- **Latch-Ventile?** → Nur das Latch-Modell unterstützt Latch-Magnetventile.
- **Sonst**: AC oder DC wählen. Beide funktionieren mit Standard-24VAC-Ventilen. DC ist flexibler (netzunabhängig, solar-tauglich); AC einfachster Austausch bei vorhandener 24VAC-Verkabelung.

---

**Wie viele Zonen werden unterstützt?**

Der Hauptcontroller unterstützt **8 Zonen**; jede Erweiterung fügt **16 Zonen** hinzu. Maximal: **72 Zonen** auf OS 3.x und **200 Zonen** auf OSPi.

---

**Ich habe 12 Zonen. Was brauche ich?**

Einen Hauptcontroller (8 Zonen) und eine Erweiterung (16 weitere) = 24 Zonen. Hinweis: OpenSprinkler verwendet softwareseitig definierte Master-Zonen, d. h. eine Master-Zone zählt als eigene Zone (z. B. 12 Zonen + Master = 13 Zonen).

---

**Wie viele Programme und Startzeiten werden unterstützt?**

Bis zu **40 Programme**. Jedes Programm unterstützt:
- Pro-Station-Laufzeiten (0–18 h, **Sekundengenauigkeit**)
- Wöchentliche, monatliche, einmalige oder Intervallzeitpläne
- Bis zu 4 beliebige feste Startzeiten, oder wiederholende Startzeiten mit beliebiger Anzahl Wiederholungen

---

**Funktioniert die Wetterfunktion außerhalb Nordamerikas?**

Ja. Sie können unter verschiedenen Wetterdaten-Anbietern wählen (Apple, OpenMeteo, AccuWeather, Weather Underground, DWD usw.), die meisten weltweit verfügbar.

---

**Benötigt es eine Cloud-Verbindung?**

Nein. Standardmäßig verbindet es sich nur mit Ihrem lokalen WLAN und ist **nicht auf das Internet angewiesen**. Cloud-Verbindung ist optional und nur für Fernzugriff nötig.

---

**Gibt es Abonnementgebühren?**

Nein. OpenSprinkler ist ein Einmalkauf. Alle Funktionen sind **kostenlos** ohne laufende Gebühren.

---

**Welches WLAN wird unterstützt?**

OS v3.x ist kompatibel mit **2,4 GHz WLAN**. **5 GHz wird derzeit nicht unterstützt**. Stellen Sie sicher, dass Ihr Router 2,4 GHz ausstrahlt (die meisten Dual-Band-Router unterstützen beide Frequenzen).

---

**Was unterscheidet OpenSprinkler von Mitbewerbern?**

- Eingebaute Weboberfläche für lokale Steuerung – kein Cloud-Zwang.
- Erweiterte Funktionen: Sekundengenauigkeit, parallele Zonenbetrieb, mehrere Sensoren und Master-Zonen, Pause, Durchflusssensor, E-Mail-Benachrichtigungen, spezielle Zonentypen (Remote, RF, HTTP(S)).
- WLAN und kabelgebundenes Ethernet.
- Günstige Erweiterung auf 72 Zonen (oder 200 mit OSPi).
- Cloud-Zugriff optional – Controller funktioniert auch ohne Internet.
- **Open-Source-Hardware und -Software**: Design-Dateien öffentlich zugänglich.

---

## Hardware & Modelle

**Was sind die Unterschiede zwischen den Versionen?**

| Eigenschaft | OS v3.x AC/DC/Latch | OSPi |
|-------------|---------------------|------|
| Ventilkompatibilität | AC/DC: 24VAC. DC: auch DC-Non-Latch. Latch: nur Latch-Ventile | 24VAC |
| Stromquelle | AC: 24VAC; DC/Latch: DC 6–24V | 24VAC |
| Anzahl Stationen | 8 (erweiterbar auf 72) | 8 (erweiterbar auf 200) |
| Prozessor | ESP8266 / ESP32-C5 | Raspberry Pi |
| Konnektivität | WLAN 2,4 GHz + opt. LAN | RPi-Konnektivität |
| Assembly | Vollständig montiert | RPi vom Nutzer beizustellen |

---

**Welche Ventile werden unterstützt?**

- **AC-Modell (inkl. OSPi)**: Standard-24VAC-Magnetventile, motorisierte Kugelventile (24VAC), Pumpenstartrelais, Funksensoren mit 24VAC.
- **DC-Modell**: Standard-24VAC-Magnetventile, DC-Non-Latch-Ventile, motorisierte Kugelventile (DC), DC-Festkörperrelais.
- **Latch-Modell**: Ausschließlich Latch-Magnetventile (zwei verschiedenfarbige Drähte, z. B. schwarz und rot).

---

**Werden motorisierte Kugelventile unterstützt?**

Ja. Die Typen „2-Draht Auto-Return" und „2-Draht 9–24V AC/DC" sind direkt kompatibel. Der Typ „3-Draht 9–24V AC/DC" ist ebenfalls kompatibel, benötigt jedoch 2 Zonen (für Auf und Zu).

---

**Gibt es Master-/Pumpen-Stationen?**

Ja: **zwei unabhängige**, softwareseitig definierte Master-/Pumpen-Zonen. Jede Zone kann als Master definiert werden.

---

**Kann ich zwei Drähte in einen Zonenanschluss stecken?**

Ja, diese beiden Zonen schalten dann immer gemeinsam.

---

**Welche Sensoren werden unterstützt?**

OpenSprinkler hat zwei Sensor-Ports, jeder unabhängig konfigurierbar als:
- **Regensensor** (Öffner oder Schließer)
- **Durchflusssensor** (2-Draht-Trockenkontakt; einige 3-Draht-Typen)
- **Digitaler Bodenfeuchtesensor** (binäres Signal)
- **Programmstart-Schalter**

---

**Werden analoge Bodenfeuchtesensoren unterstützt?**

Nicht direkt. OpenSprinkler akzeptiert nur Sensoren mit digitalem (High/Low) Signal. Für analoge Sensoren nutzen Sie den [Analog-Digital-Adapter](https://opensprinkler.com/product/a2dadapter/).

---

**Maximale Kabellänge zwischen Controller und Ventilen?**

| Kabelquerschnitt | Maximale Länge |
|-----------------|---------------|
| 0,5 mm² (20 AWG) | ca. 200 m (700 ft) |
| 0,75 mm² (18 AWG) | ca. 300 m (1000 ft) |
| 1,0 mm² (16 AWG) | ca. 450 m (1500 ft) |

---

**Maximale Kabellänge zwischen Hauptcontroller und Erweiterungsboard?**

Abhängig vom Kabelquerschnitt. Das mitgelieferte Kabel ist 24 AWG, ca. 38 cm lang. Längere Verbindungen sind mit angepasster Verkabelung möglich (z. B. Ethernet-Kabel).

---

## Installation & Verkabelung

**Ich bin neu bei Bewässerungssystemen. Wie installiere ich es?**

OpenSprinkler ersetzt einen vorhandenen Controller. DIY-Installation ist einfach:
1. Drähte am alten Controller sorgfältig beschriften und entfernen.
2. OpenSprinkler montieren und Drähte wieder anschließen.
3. Mit Router verbinden (WLAN oder LAN).
4. Video-Tutorials auf der [Supportseite](https://opensprinkler.com/support/) ansehen.

Bei Neuinstallation ohne vorhandene Verkabelung: jedes Ventil hat zwei Drähte – einer an COM, einer an eine Zonenausgang.

---

**Ist der Controller wasserdicht?**

Nein. Für Außeninstallationen ein wetterfestes Gehäuse verwenden.

---

**Wozu dienen LCD und Tasten?**

Das LCD zeigt Uhrzeit, Zonen-/Controller-/Sensorstatus. Mit den Tasten können Sie die IP anzeigen, einen Factory-Reset durchführen und Programme manuell starten.

---

**Wie rufe ich die IP-Adresse ab?**

Taste **B1** drücken → IP-Adresse wird auf dem LCD angezeigt.

---

**Wie starte ich ein Programm über die Tasten?**

**B3 gedrückt halten** bis „Programm starten" erscheint, dann Anweisungen auf dem LCD folgen.

---

**Was passiert bei Stromausfall?**

Programme und Einstellungen sind im nichtflüchtigen Speicher (Flash) gespeichert und bleiben bei Stromausfall erhalten.

---

**Können mehrere Zonen gleichzeitig laufen?**

Ja. Zonen der **Parallel (P)**-Gruppe können gleichzeitig mit anderen Zonen laufen. Getestete Anzahl intern: bis zu 8. Empfehlung: maximal 4 gleichzeitig (abhängig von Adapter-Leistung und Ventilstromaufnahme).

---

**Kann OpenSprinkler andere Geräte schalten?**

Ja. Die Firmware unterstützt GPIO/HTTP(S)/RF-Stationen: GPIO-Pin schalten, HTTP(S)-Befehl senden oder RF-Funksteckdosen ansprechen. Damit können Lampen, Heizungen, Pumpen und Ventilatoren gesteuert werden. Auch 24VAC-Relais sind nutzbar.

---

**Gibt es Über-/Unterstromschutz?**

Ja. Die aktuelle Firmware unterstützt einen einstellbaren Überstrom-Grenzwert (stoppt Zonen bei Überschreitung) sowie eine Unterstrom-Warnung. Beide helfen bei der Diagnose defekter Ventile und Verkabelung.

---

## WiFi & Netzwerk

**Habe ich eingebautes WLAN? Was ist mit kabelgebundenem Ethernet?**

Ja, OpenSprinkler v3.x enthält WLAN (ESP8266). Ein optionales Ethernet-Modul ist erhältlich. Die Netzwerkoptionen von OSPi hängen vom verwendeten Raspberry Pi ab.

---

**Brauche ich einen WLAN-Router?**

Typischerweise verbinden Sie den Controller mit einem Router (WLAN oder LAN). Ohne Router kann OS v3.x im **AP-Modus** laufen (eigener Hotspot). Internet-abhängige Funktionen (wie Wetter) funktionieren im reinen AP-Modus nicht.

---

**Wie greife ich auf OpenSprinkler zu?**

OpenSprinkler hat eine eingebaute Weboberfläche, die in jedem modernen Browser funktioniert. IP-Adresse im Browser eingeben. Oder kostenlose OpenSprinkler-App (iOS, Android, macOS) nutzen.

Für Fernzugriff: **OTC (OpenThings Cloud)**-Token in den Einstellungen aktivieren.

---

**Kann OpenSprinkler offline ohne Internet laufen?**

Ja. Nach der Konfiguration führt OpenSprinkler alle Programme offline aus. Der Controller hat eine eingebaute Echtzeituhr mit Batterie. Programme können auch manuell über die Tasten gestartet werden.

---

**Werden Push-Benachrichtigungen unterstützt?**

Ja. Aktuelle Firmware unterstützt Benachrichtigungen per **E-Mail**, **MQTT** und **IFTTT**.

---

**Können mehrere OpenSprinkler miteinander kommunizieren?**

Ja. Die Firmware unterstützt „Remote Stations": Ein OpenSprinkler agiert als Master und sendet Befehle an andere Controller.

---

## Programme & Bewässerung

**Wie stelle ich eine statische IP ein?**

Empfohlen: **DHCP-Reservierung** am Router (IP-zu-MAC-Bindung). Alternativ: DHCP am Controller deaktivieren und statische IP + Gateway-IP manuell setzen.

---

**Laufen Zonen gleichzeitig oder nacheinander?**

Standardmäßig nacheinander (alle Zonen in Gruppe A). Sie können Zonen verschiedenen Gruppen (A–D) oder der Parallel-Gruppe (P) zuweisen, um Gleichzeitigkeit zu ermöglichen.

---

**Was bedeutet „% Bewässerung"?**

Ein globaler Skalierungsfaktor für alle Laufzeiten. Bei 75%: alle Laufzeiten werden mit 0,75 multipliziert. Gilt nur für Programme, bei denen „Wetterkorrektur verwenden" aktiviert ist.

---

**Wie erstelle ich ein einmaliges Programm?**

**Fußzeilenmenü → Einmal-Programm** (`Alt+R`). Laufzeiten eingeben und starten. Das Programm wird nicht dauerhaft gespeichert.

---

**Was passiert wenn ein Programm und manueller Start gleichzeitig laufen?**

Sie können wählen: **Anhängen** (nach vorhandenen Zonen), **Vorne einfügen** (sofort, andere pausieren) oder **Ersetzen** (sofort, andere abbrechen).

---

## Sensoren

**Welche Sensorkombinationen sind möglich?**

Zwei unabhängige Sensor-Ports (SN1, SN2). Jeder kann unabhängig konfiguriert werden als: Regensensor, Bodenfeuchtesensor, Programm-Schalter oder Durchflusssensor.

---

**Wie verwende ich einen Durchflusssensor?**

2-Draht-Trockenkontakt-Durchflusssensor an **SN1 + GND** anschließen. **Impulse/Volumen** aus dem Datenblatt des Sensors in den Optionen eingeben. Die Firmware protokolliert dann automatisch die Durchflussmenge nach jedem Zonenlauf.

---

**Kann ich analoge Sensoren verwenden?**

Nicht direkt. Den [Analog-Digital-Adapter](https://opensprinkler.com/product/a2dadapter/) verwenden, um ein analoges Signal in ein digitales ON/OFF-Signal mit einstellbarer Schaltschwelle umzuwandeln.

Für erweiterte Analog-Sensor-Unterstützung: [[DE-Analog-Sensor-API]].

---

## Cloud & Fernzugriff

**Wie richte ich Fernzugriff ein?**

OTC (OpenThings Cloud) Token in den Optionen konfigurieren (Optionen → Integration → OTC). Den Token in der OpenSprinkler-App statt der IP-Adresse eingeben. Kein Port-Forwarding nötig.

---

**Wie integriere ich OpenSprinkler in mein Smart-Home-System?**

- **MQTT**: Bewässerungsereignisse werden über MQTT publiziert (Optionen → Integration → MQTT).
- **Home Assistant**: Über MQTT oder über die offizielle HA-Integration.
- **OpenHAB**: Über das OpenSprinkler-Binding (siehe [[DE-OpenHAB]]).
- **Node-RED**: Über HTTP-API oder MQTT.
- **Alexa/Google Home**: Über ESP RainMaker (siehe [[DE-RainMaker]]).
- **IFTTT**: Webhooks-Key in den Integrationsoptionen eintragen.

Vollständige Übersicht unter [[DE-Heimautomatisierung]].

---

## Technisches

**Wie führe ich ein Firmware-Update durch?**

- **OS v3.x**: Over-the-Air (OTA) Update über WLAN oder LAN.
- **OSPi**: Netzwerk- oder Skript-basierte Updates.

Ausführliche Anleitung unter [[DE-Firmware-Update]].

---

**Löscht ein Firmware-Update meine Einstellungen?**

- **Punkt-Versions-Updates** (z. B. `2.2.0` → `2.2.1`): Lösen automatisch einen **Factory-Reset** aus.
- **Build-Nummer-Updates** (z. B. `2.2.1(2)` → `2.2.1(4)`): Einstellungen bleiben erhalten.

> ⚠️ Vor jedem Update Konfiguration sichern!

---

**Wie führe ich einen Factory-Reset durch?**

- **OS v3.x**: Controller neu starten; sobald OpenSprinkler-Logo erscheint, **B1 gedrückt halten** bis „Factory Reset?" erscheint; Ja bestätigen; **B3 gedrückt halten** bis Neustart.
- **OSPi**: `done.dat` im Firmware-Ordner löschen und Pi neu starten.

---

**Kann ich meine eigene App / Home-Assistant-Integration bauen?**

Ja. Die vollständige [OpenSprinkler API-Dokumentation](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) steht zur Verfügung. Auch eine [[DE-API-Referenz]] im Wiki.

---

**Wie helfe ich bei der Übersetzung?**

OpenSprinkler-Sprachlokalisierung ist Community-getrieben. **Über**-Seite in der Web-UI öffnen → Link zur Lokalisierung finden.

---

**Wo finde ich Dokumentation und Quellcode?**

| Ressource | Link |
|-----------|------|
| Benutzerhandbuch | [[DE-Installation]], [[DE-Bedienoberfläche]], [[DE-Programme]] |
| API-Referenz | [[DE-API-Referenz]] |
| GitHub Repository | [github.com/opensprinklershop/OpenSprinkler-Firmware](https://github.com/opensprinklershop/OpenSprinkler-Firmware) |
| Video-Tutorials | [Support-Seite](https://openthings.freshdesk.com/support/solutions/articles/5000860920) |
| Community-Forum | [opensprinkler.com/forums](https://opensprinkler.com/forums/) |

---

## Weiter

- [[DE-Schnellstart]] – Schnelle Inbetriebnahme
- [[DE-Troubleshooting]] – Fehlerbehebung
- [[DE-Installation]] – Ausführliche Installationsanleitung
