# Truebner Sensoren – FAQ & Fehlerbehebung

> Truebner Sensoren zeichnen sich durch überragende Qualität aus und sind in der Regel sehr ausfallsicher. Falls ein Sensor dennoch nicht wie erwartet funktioniert, muss das nicht zwingend ein Defekt sein.

---

## Häufige Ursachen für Fehlfunktionen

In nahezu allen bisherigen Fällen waren folgende Ursachen verantwortlich:

- **Beschädigtes Kabel** – beim Einbau oder bei Gartenarbeiten wurde das Kabel beschädigt, oder es liegt Korrosion an den Kontakten vor.  
  👉 Tipp für Kabelreparatur/-verlängerung: [Truebner Anleitung Kabelverlängerung](https://www.truebner.de/de/anleitung_kabelverlaengerung.php) *(Schrumpfschlauch bitte vor dem Löten aufziehen!)*
- **Falsche Schnittstellenvariante** – analoge Sensoren können nicht digital ausgelesen werden und umgekehrt.
- **Falsche Software** – die Auslesesoftware verarbeitet die Messdaten falsch.
- **Falsche Parameter bei der Datenübertragung** – bei RS485-Sensoren müssen Geräteadresse und Übertragungsparameter korrekt gesetzt sein.
- **Falscher Anschluss** – Verdrahtung entspricht nicht den Vorgaben.
- **Falsche Spannung** – analoge Sensoren benötigen mindestens 2 V mehr als die Signalspannung (bei 0–10 V also mind. 12 V). RS485-Sensoren benötigen mind. 5 V. Nur DC, kein AC!

---

## 1. Spannungs- und Kabelprobleme prüfen

### a) Kabelenden (alle Typen)

**Korrosion:** Prüfen Sie die Kabelenden auf Beschädigungen oder Korrosion. Wenn die Enden im Wasser lagen, beginnt das Kupfer zu korrodieren (Kupfer wird schwarz), was zu erhöhtem Widerstand führt. Schneiden Sie die Kabelenden sukzessive ab, bis wieder einwandfreies Kupfer sichtbar ist. Verlegen Sie das Kabel in einem Schutzschlauch oder Rohr. Verwenden Sie [wasserdichte Verbinder](https://opensprinklershop.de/product/scotchlok-3m-314-wasserdichter-kabelverbinder/).

### b) Schnittstellenvariante prüfen

Halten Sie die grüne Messfläche des Sensors gegen das Licht. Sie sehen dann die Kennzeichnung **SMT100 XYZ**, wobei XYZ der Schnittstellenvariante entspricht. *Modbus* und *ASCII/Text* sind beide RS485.

### c) Analoge Sensoren (SMT50 sowie alle analogen Versionen von SMT100, Aquaflex und HT100)

1. Prüfen Sie die Verkabelung und die Spannungsversorgung – es muss eine **DC-Spannungsquelle** verwendet werden.
2. Messen Sie mit einem **Multimeter** die Spannung zwischen Braun (+V) und Weiß (GND) – die Spannung muss der **Versorgungsspannung** entsprechen.
3. Messen Sie dann Grün–Weiß (Temperatur) und Gelb–Weiß (Bodenfeuchte). Hier muss eine Spannung unterhalb der Versorgungsspannung messbar sein. Stecken Sie den Sensor ggf. in ein Wasserglas, damit die Bodenfeuchte messbar wird.
4. Ist keine Spannung messbar, ist das Kabel wahrscheinlich beschädigt.
5. In allen anderen Fällen: weiter mit Abschnitt 2.

### d) Digitale Sensoren (SMT100 RS485 Modbus / TBus / ASCII, LV, TTL, SDI)

1. Prüfen Sie die Verkabelung und die Spannungsversorgung – es muss eine **DC-Spannungsquelle** verwendet werden.
2. Messen Sie mit einem **Multimeter** die Spannung zwischen Braun (+V) und Weiß (GND) – diese muss der **Versorgungsspannung** entsprechen.
3. **RS-485:** Falls ein USB-RS-485-Adapter vorhanden ist, laden Sie die [Truebner Modbus Software](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip) herunter und versuchen Sie damit, die Daten auszulesen. Funktioniert das einwandfrei, ist der Sensor in Ordnung.
4. Andernfalls: Notieren Sie die **Rohwerte** über Ihre bestehende Software.
5. Die Rohmesswerte müssen umgerechnet werden. Lesen Sie auf der [Truebner Support-Seite](https://www.truebner.de/de/smt100.php), wie die **Berechnung** vorgenommen werden muss. Aquaflex und HT100 berechnen sich analog zum SMT100.
6. Passen die Messwerte nicht oder reagiert der Sensor gar nicht mehr, weiter mit Abschnitt 2.

---

## 2. Vorbereitung für den Truebner Support

Bevor Sie den Sensor einsenden, sind einige **Kontrolldaten** erforderlich:

1. Haben Sie die obigen **Hinweise** beachtet?
2. Erstellen Sie **Fotos** von Ihrer Installation und vom Geräteanschluss.
3. Verwenden Sie **Verteiler**? Wenn ja, welche und wie angeschlossen?
4. Notieren Sie bei **Adaptern/Controllern** (den Geräten, an denen die Sensoren angeschlossen sind) den Namen und Typ.
5. Notieren Sie die gemessenen **Spannungswerte**.
6. Hat es bereits funktioniert, oder ist das eine neue **Konfiguration**?
7. Bei falschen Werten: Erklären Sie, welcher Wert nicht korrekt ist und was Sie erwarten würden.

📧 Diese Informationen senden Sie an: **support@opensprinklershop.de**

---

## Weiterführende Links

- [Truebner SMT100 Produktseite & Dokumentation](https://www.truebner.de/de/smt100.php)
- [Modbus Tool (Download)](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip)
- [Anleitung Kabelverlängerung](https://www.truebner.de/de/anleitung_kabelverlaengerung.php)
- [Truebner Sensoren im Shop](https://opensprinklershop.de)
- [[de/Modbus-Sensoren|Modbus-Sensoren in OpenSprinkler konfigurieren]]
