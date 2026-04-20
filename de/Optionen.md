# Controller-Optionen

> Erreichbar über: Fußzeilenmenü → **Optionen bearbeiten** (`Alt+O`)

Auf dieser Seite finden Sie eine vollständige Beschreibung aller Einstellungen des OpenSprinkler-Controllers.

---

## Systemeinstellungen

- **Standort:** Tippen Sie auf *Standort*, um eine Karte zu öffnen und Ihre Adresse zu suchen; oder klicken Sie auf das Stiftsymbol ✏️, um GPS-Koordinaten manuell einzugeben.
  - **PWS-Standort:** Bei Verwendung von **WUnderground (WU)** als Wetterdatenanbieter muss ein **Personal Weather Station (PWS)**-Standort ausgewählt werden.
    1. Geben Sie zunächst einen gültigen **WU-API-Schlüssel** auf der Registerkarte [Wetter und Sensoren](#wetter--sensoren) ein und senden Sie ihn ab.
    2. Kehren Sie zur Standorteinstellung zurück – verfügbare PWS-Standorte erscheinen als **blaue Punkte** auf der Karte.
    3. Klicken Sie auf einen der blauen Punkte als Ihren PWS-Standort.
- **Zeitzone:** Zeitzone und Sommerzeit werden automatisch anhand Ihres Standorts erkannt (über Wetterabfragen; erfordert Internet), daher ist die Dropdown-Liste standardmäßig ausgegraut.
  - Zum **manuellen Überschreiben** löschen Sie das Standort-Feld (Kreuzsymbol ✖️) – dann wird die Zeitzone editierbar.
- **Protokollierung aktivieren:** Speichert Protokolldaten im internen Flash-Speicher (standardmäßig aktiviert).

---

## App-Einstellungen

Diese Einstellungen werden lokal in der App/Benutzeroberfläche gespeichert und haben keinen Einfluss auf den Controller.

| Einstellung | Beschreibung |
|:------------|:-------------|
| **Metrisch / 24-Stunden-Zeit verwenden** | Bevorzugtes Einheitensystem (imperial oder metrisch) und Zeitformat (12-Std. oder 24-Std.) wählen. Automatische Erkennung ist Standard. |
| **Stationen nach Gruppen / Namen sortieren** | Zonen auf der Startseite nach sequentiellen Gruppen und/oder Namen sortieren (statt nur nach Zonenindex). |
| **Deaktivierte anzeigen** | Sichtbarkeit deaktivierter Stationen und Programme umschalten. |
| **Stationsnummer anzeigen** | Numerischen Index neben dem Zonennamen anzeigen. |

---

## Master konfigurieren

Die Firmware unterstützt bis zu **zwei unabhängige Master-Stationen** mit jeweils anpassbaren Einstellungen:

| Einstellung | Beschreibung |
|:------------|:-------------|
| **Masterstation** | Wählen Sie eine Zone als Master (Pumpenrelais). Jede Zone kann festgelegt werden. Eine Masterzone wird zusammen mit anderen Zonen aktiviert. |
| **Master-Ein-Einstellung** | Feinabstimmung, wann der Master **einschaltet** (`−600` bis `+600` Sekunden, in 5-Sekunden-Schritten). Beispiel: `+15` → Master schaltet 15 Sekunden **nach** Start einer zugehörigen Zone ein. `−60` → Master schaltet 60 Sekunden **vor** Zonenstart ein. |
| **Master-Aus-Einstellung** | Wie oben, aber für die Master-**Ausschaltzeit**. |

---

## Zonenbehandlung

| Einstellung | Beschreibung |
|:------------|:-------------|
| **Anzahl der Stationen** | OpenSprinkler erkennt automatisch die verfügbaren Zonen (inkl. Expander), aber die Anzahl muss manuell konfiguriert werden. Sie darf die physischen Zonen überschreiten, um **Virtuelle Zonen** einzuschließen (Remote, HTTP, RF, GPIO). Standard: `8` Zonen. |
| **Stationsverzögerung** | Zeitlücke zwischen aufeinanderfolgenden Zonen (`−600` bis `+600` s, in 5-Sekunden-Schritten). Standard: `0`. Beispiel: `+60` → Nächste Zone startet 1 Minute **nach** der vorherigen. `−15` → Nächste Zone startet 15 Sekunden **vor** Ende der vorherigen (Überlappung). |

---

## Wetter & Sensoren

### Anpassungsmethode

| Methode | Beschreibung |
|:--------|:-------------|
| **Manuell** (Standard) | **%-Bewässerung** manuell einstellen. |
| **Zimmerman** | Automatische Berechnung basierend auf Temperatur, Luftfeuchtigkeit und Niederschlag. |
| **ETo (Evapotranspiration)** | Berechnung basierend auf Verdunstungsmessung. |
| **Benutzerdefiniert** | Eigenes Wetterdienstskript (benutzerdefinierte URL). |

Ausführliche Erläuterungen finden Sie auf [OpenSprinkler Support](https://openthings.freshdesk.com/support/solutions/articles/5000823370).

### Intervallprogramme anhand von Mehrtagesdurchschnitt anpassen

Verfügbar für **Zimmerman** oder **ETo**. Ermöglicht es Intervallprogrammen, den **durchschnittlichen Bewässerungswert** über das gesamte Programmintervall zu verwenden statt nur den des Vortags.

- **Beispiel:** Ein 4-Tage-Intervallprogramm nutzt den 4-Tage-Durchschnitt.
- Gilt nur bei aktivierter Wetteranpassung für das Programm.
- Begrenzt durch historische Daten des Anbieters (z. B. Apple = 10 Tage).
- Die Mehrtagesdurchschnitte werden in der **Systemdiagnose** angezeigt.

### Wetterbeschränkungen

Verfügbar für alle Anpassungsmethoden (einschließlich Manuell):

| Beschränkung | Beschreibung |
|:-------------|:-------------|
| **Regen** | Bewässerung überspringen, wenn die **Gesamtregenvorhersage** eine festgelegte Menge über eine Anzahl von Tagen überschreitet (z. B. 0,5 Zoll in den nächsten 3 Tagen). Wert `0` deaktiviert die Regel. |
| **Temperatur** | Bewässerung überspringen, wenn die **aktuelle Temperatur** unter einen Wert fällt (z. B. 10 °C). Wert `−40` deaktiviert die Regel. |
| **Kalifornien-Regel** | Ältere Regel – überspringt Bewässerung bei >0,1" Niederschlag in den letzten 48 Stunden. |

Aktive Wetterbeschränkungen werden auf der Startseite und in der Systemdiagnose angezeigt.

### Wetterdatenanbieter

| Anbieter | Beschreibung |
|:---------|:-------------|
| **Apple** (Standard) | Weltweit, 10 Tage Prognose |
| **OpenMeteo** | Open-Source, weltweit |
| **AccuWeather** | API-Key erforderlich |
| **Weather Underground (WU)** | API-Key + PWS-Standort erforderlich |
| **DWD** | Nur für Deutschland |

### %-Bewässerung

Globaler Skalierungsfaktor für Bewässerungszeiten. Standard: `100%`.

- Nur bei **Manueller** Anpassungsmethode direkt editierbar.
- Beispiel: `75%` → Alle Bewässerungszeiten werden mit 0,75 multipliziert.
- Gilt nur für Programme mit aktivierter **Wetteranpassung**.

---

## Sensor-Einrichtung

OpenSprinkler unterstützt **zwei unabhängige Sensoren** (`SN1`, `SN2`) mit konfigurierbaren Typen:

| Sensortyp | Funktion | Anschluss |
|:----------|:---------|:----------|
| **Regensensor** | Stoppt Bewässerung bei Regen | SN1/SN2 + GND |
| **Bodenfeuchtesensor** | Stoppt bei ausreichend feuchtem Boden (binäres Signal) | SN1/SN2 + GND |
| **Programmschalter** | Startet Programm 1 (SN1) oder Programm 2 (SN2) per Tastendruck | SN1/SN2 + GND |
| **Durchflusssensor** | Misst Durchflussrate und Gesamtvolumen (nur SN1) | SN1 + GND (2-Draht) oder GND/+5V/SN1 (3-Draht) |

> ⚠️ **Wichtig:** Sensorkabel an **SN + GND** anschließen. Sensordrähte **NICHT** an **COM** anschließen! OpenSprinkler verwendet **GND** (nicht COM) als gemeinsamen Anschluss für Sensoreingänge.

### Regen-/Bodensensor

- Wählen Sie **Normalerweise offen** oder **Normalerweise geschlossen** (häufigster Typ).
- Unterstützt nur Sensoren mit **binären EIN/AUS-Signalen** (Trockenkontaktschalter).
  - Für **Analogsensoren**: Verwenden Sie einen [Analog-Digital-Adapter](https://opensprinkler.com/product/a2dadapter/), der ein analoges Signal mit einstellbarem Schwellenwert in EIN/AUS umwandelt.
- **Verzögertes Einschalten:** Sensor muss Mindestdauer aktiv sein, bevor Auslösung (verhindert Fehlauslösungen).
- **Verzögertes Ausschalten:** Haltezeit nach Sensor-Deaktivierung (verlängert Sensoraktivierung).

### Durchflusssensor

- Unterstützt alle **2-Draht-Durchflusssensoren mit Trockenkontakt** (empfohlen): Beide Drähte an **SN1 + GND** anschließen.
- Unterstützt auch **3-Draht-Sensoren** mit +5V: `GND` (schwarz) → `GND`, `5V` (rot) → `+5V` (VIN), `Daten` (gelb) → `SN1`.
- **Durchflussimpulsrate:** Im Datenblatt des Sensors zu finden (zur Umrechnung von Impulszahl in Wasservolumen).
- Die Signalfrequenz sollte **50 Hz nicht überschreiten**, da höhere Frequenzen zu Ungenauigkeiten führen können.
- Für **analoge Bodenfeuchtemessung** verwenden Sie einen [Analog-Digital-Adapter](https://opensprinkler.com/product/a2dadapter/).

---

## Integrationen

| Integration | Beschreibung |
|:------------|:-------------|
| **OTC** | OpenThings Cloud Token für Fernzugriff. Siehe [OTC-Supportartikel](https://openthings.freshdesk.com/support/solutions/articles/5000879535). |
| **MQTT** | MQTT-Broker konfigurieren (Server, Port, Benutzer, Passwort, Topic). Siehe [MQTT-Supportartikel](https://openthings.freshdesk.com/support/solutions/articles/5000859089). |
| **E-Mail** | SMTP-Server, Absender, Empfänger für E-Mail-Benachrichtigungen. Siehe [E-Mail-Supportartikel](https://openthings.freshdesk.com/support/solutions/articles/5000889759). |
| **IFTTT** | Webhooks-Schlüssel für IFTTT-Applets. Siehe [IFTTT-Supportartikel](https://openthings.freshdesk.com/support/solutions/articles/5000716372). |
| **Benachrichtigungsereignisse** | Konfigurieren Sie Ereignisse, die Benachrichtigungen auslösen. Siehe [[de/Benachrichtigungs-Ereignisse|Benachrichtigungs-Ereignisse]]. |

> ⚠️ **Nutzungshinweis:** Die Aktivierung zu vieler Ereignisse oder Benachrichtigungsmethoden kann zu erheblichen Verzögerungen, fehlenden Antworten oder sogar übersprungenen kurzen Bewässerungszyklen führen.

- **Gerätename:** Ein benutzerdefinierter Name für diesen Controller, der auf der Startseite und in Benachrichtigungen angezeigt wird.

---

## LCD-Bildschirm

| Einstellung | Beschreibung |
|:------------|:-------------|
| **Helligkeit im Leerlauf** | LCD-Helligkeit einstellen, wenn der Controller inaktiv ist. Verringern verlängert die LCD-Lebensdauer. Wert `0` schaltet das LCD bei Inaktivität vollständig aus. Durch Drücken einer beliebigen Taste wird das LCD wieder aktiviert. |

---

## Erweiterte Einstellungen

| Einstellung | Beschreibung |
|:------------|:-------------|
| **HTTP-Port** | HTTP-Port des Geräts ändern. Standard: `80`. |
| **Unterstromschwelle** | Löst eine Unterstrom-Benachrichtigung aus, wenn der Stromverbrauch einer Zone (`mA`) am Ende ihres Betriebs unter diesen Wert fällt (z. B. gebrochener Draht oder defektes Magnetventil). Standard: `100 mA`. Wert `0` deaktiviert die Erkennung. |
| **Überstromgrenze** | Löst Überstrom-Alarm aus, wenn der Stromverbrauch `mA` jederzeit diesen Wert überschreitet. Bei Erkennung beim Zonenstart: betroffene Zone wird sofort abgeschaltet. Bei Erkennung im laufenden Betrieb: alle aktiven Zonen werden abgeschaltet. Wert `0` = Systemstandard. Wert `2550` (max.) deaktiviert die Funktion (⚠️ **nicht empfohlen**). |
| **Boost-Zeit** *(nur DC/Latch)* | Spannungsanhebungsdauer (`0–1000 ms`). Standard: `320 ms`. Erhöhen bei Verwendung eines schwachen DC-Adapters. |
| **Soll-PD-Spannung** *(nur DC v3.4)* | Gewünschte USB-C PD (Power Delivery) Spannung. Wert `0` = Systemstandard. Idealer Wert: Haltestrom × Spulenwiderstand (z. B. 0,25 A × 30 Ω = 7,5 V). Wird nur angezeigt, wenn das Netzteil PD/PPS/AVS unterstützt. |
| **Latch Ein-/Aus-Spannung** *(nur Latch)* | Boost-Spannungen zum Aktivieren/Deaktivieren von Verriegelungs-Magnetventilen. Maximum: `24V`. |
| **NTP-IP-Adresse** | Benutzerdefinierter NTP-Server. `0.0.0.0` = Systemstandard. |
| **Passwort ignorieren** | Bei Aktivierung wird jedes Gerätepasswort akzeptiert. |
| **Auto-Update spezielle Stationen** | Sendet periodisch Befehle an virtuelle Stationen (RF/Remote/HTTP), um sie mit dem Hauptcontroller zu synchronisieren. |
| **NTP-Synchronisierung** | Automatische Zeitsynchronisation. Zum manuellen Einstellen der Gerätezeit: deaktivieren. |
| **DHCP verwenden** | IP-Adresse automatisch vom Router beziehen. **Empfehlung: Aktiviert lassen.** Für feste IP: DHCP-Reservierung am Router verwenden. Bei Deaktivierung müssen Statische IP, Gateway, Subnetz und DNS manuell eingegeben werden. |

---

## Zurücksetzen

| Aktion | Beschreibung |
|:-------|:-------------|
| **Protokolldaten löschen** | Alle gespeicherten Protokolle löschen. |
| **Alle Optionen zurücksetzen** | Alle Optionen auf Werkseinstellungen zurücksetzen. |
| **Alle Programme löschen** | Alle Programme löschen. |
| **Stationsattribute zurücksetzen** | Alle Stationseinstellungen auf Werksstandards zurücksetzen. |
| **WLAN zurücksetzen** *(nur v3)* | Auf WLAN-AP-Modus zurücksetzen zur Neukonfiguration. |

---

## Konfiguration sichern

- **Export:** Seitenmenü → Konfiguration exportieren → JSON-Datei
- **Import:** Seitenmenü → Konfiguration importieren → JSON-Datei auswählen

> 💡 **Tipp:** Vor jedem Firmware-Update Konfiguration sichern!

---

## Weiter

- [[de/Benachrichtigungs-Ereignisse|Benachrichtigungs-Ereignisse]] – Alle 17 konfigurierbaren Benachrichtigungsereignisse
- [[de/Programme|Programme]] – Bewässerungsprogramme erstellen und verwalten
- [[de/Firmware-Update|Firmware-Update]] – Firmware aktualisieren
- [[de/Analog-Sensor-API|Analog-Sensor-API]] – Analoge Sensoren und Modbus RS485

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
