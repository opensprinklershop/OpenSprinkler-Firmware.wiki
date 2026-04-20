# Firmware-Update

> Halten Sie die Firmware stets aktuell, um von neuen Funktionen, Fehlerbehebungen und Sicherheitsverbesserungen zu profitieren. OpenSprinkler v3.x unterstützt **Over-the-Air (OTA)**-Updates direkt über den Browser.

---

## Wichtige Hinweise vor dem Update

> ⚠️ **Sicherung vor dem Update**: Exportieren Sie immer Ihre aktuelle Konfiguration, bevor Sie ein Update durchführen. Gehen Sie dazu in das Seitenmenü (☰) und wählen Sie **Konfiguration exportieren**.

### Versionstypen

| Update-Typ | Beispiel | Auswirkung |
|-----------|---------|-----------|
| **Versions-Update** (Punkt-Version) | `2.2.0` → `2.2.1` | Löst einen **Factory-Reset** aus – alle Einstellungen und Programme werden gelöscht! |
| **Build-Nummer-Update** | `2.2.1(2)` → `2.2.1(4)` | Einstellungen bleiben erhalten – sicheres Update. |

> ⚠️ **Wichtig**: Ein **Punkt-Versions-Update** (z. B. von 2.1.x auf 2.2.x) löscht alle Einstellungen, Programme und Protokolle. Sichern Sie vorher!

---

## Firmware-Version und Hardware-Version ermitteln

**Über die App/Web-UI:**

1. Seitenmenü öffnen (☰ oben links oder nach rechts wischen).
2. **Über** antippen.
3. Dort stehen: **Hardware-Version** (z. B. `v3.3`), **Firmware-Version** (z. B. `2.2.1(3)`).

**Während des Neustarts:**

- Controller aus- und wieder einschalten → Hardware- und Firmware-Version werden kurz auf dem LCD angezeigt.

**Versionen verstehen:**

| Version | Bedeutung |
|---------|-----------|
| **Hardware** | Physische Version (z. B. `v3.4`, `OSPi`). Nur durch Kauf neuer Hardware änderbar. |
| **Firmware** | Software auf dem Controller (z. B. `2.2.1(3)`). Aus Punkt-Version und Build-Nummer. |
| **App** | Mobil-App / Web-UI (z. B. `2.4.90`). Aktualisiert sich automatisch. |

---

## OTA-Update für OpenSprinkler v3.x

### Methode 1: Update über die Web-UI (empfohlen)

1. Seitenmenü öffnen (☰) → **Über**.
2. Falls eine neuere Firmware verfügbar ist, erscheint ein **Update-Button**.
3. Auf **Update** klicken und den Anweisungen folgen.
4. Der Controller lädt die neue Firmware herunter und startet neu.
5. Nach dem Neustart die Versionsnummer überprüfen (wieder unter **Über**).

### Methode 2: Manuelle Firmware-Datei hochladen

Falls kein automatisches Update verfügbar ist oder der Controller keinen Internet-Zugang hat:

1. Aktuelle Firmware-Datei von [GitHub Releases](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases) oder der [Upgrade-Seite](https://opensprinklershop.de/upgrade/) herunterladen.
2. Web-UI öffnen → Seitenmenü → **Über** → **Firmware hochladen**.
3. Die heruntergeladene `.bin`-Datei auswählen und hochladen.
4. Controller startet nach erfolgreichem Upload automatisch neu.

---

## Firmware-Update für OpenSprinkler Pi (OSPi)

OSPi nutzt **Skript-basierte Updates** über die Kommandozeile:

```bash
# In den Firmware-Ordner wechseln
cd ~/OpenSprinkler-Firmware

# Hintergrundservice stoppen
sudo systemctl stop OpenSprinkler.service

# Aktuellen Stand sichern (optional)
cd ~ && tar -czf opensprinkler_backup_$(date +%Y%m%d).tar.gz OpenSprinkler-Firmware/

# Firmware aktualisieren
cd ~/OpenSprinkler-Firmware
git pull
sudo ./build.sh ospi

# Service neu starten
sudo systemctl start OpenSprinkler.service
```

---

## Fehlerbehebung beim Update

### Update schlägt fehl / Controller antwortet nicht mehr

1. **Warten**: Manchmal dauert der Update-Prozess bis zu 5 Minuten. Geduldig warten, nicht unterbrechen.
2. **Stromversorgung prüfen**: Sicherstellen, dass der Controller stabil mit Strom versorgt wird.
3. **Neustart versuchen**: Controller aus- und wieder einschalten. Falls das LCD erscheint und der Controller bootet, war das Update erfolgreich.
4. **Verbindungsprobleme**: Falls der Browser keine Verbindung herstellen kann, Taste **B1** drücken, um die aktuelle IP zu prüfen. IP hat sich möglicherweise geändert.
5. **OTA per Ethernet**: Falls WLAN instabil ist, das optionale Ethernet-Modul verwenden.

### Nach einem Update sind alle Einstellungen weg

- Das ist bei einem **Versions-Update** (Punkt-Version) normal.
- Falls Sie vorher eine Sicherung erstellt haben: Seitenmenü → **Konfiguration importieren** → gespeicherte Datei auswählen.

### Leere Seite nach dem Update

Mögliche Ursache: Alte Firmware-Version (<2.2.0) konnte neuere Wetterdatenformate nicht verarbeiten. Lösung: Firmware auf die neueste Version aktualisieren. Ausführliche Schritte unter [[DE-Troubleshooting]].

### Falsches Firmware-Paket geladen

Falls versehentlich eine inkompatible Firmware-Datei geladen wurde:

- Für **ESP8266-basierte Controller**: Firmware für ESP8266 verwenden (nicht ESP32).
- Für **OSPi**: Firmware für OSPi/Linux verwenden (nicht Arduino/ESP).
- Im Zweifelsfall: Factory-Reset durchführen und erneut die korrekte Firmware hochladen.

---

## CHANGELOG

Die vollständige Versionshistorie finden Sie unter [[DE-CHANGELOG]].

**Zusammenfassung der letzten Änderungen** (Firmware 2.2.1):

- Unterstützung für DC-betriebenen OpenSprinkler v3.4 mit USB-C und USB PD (Power Delivery).
- Präemptiver Betrieb für manuelle Aktionen: Optionen „Anhängen", „Vorne einfügen", „Ersetzen".
- OSPi GPIO-Backend: Wechsel von `libgpio` zu `lgpio` (kompatibel mit Raspbian Trixie).
- Stabilere Strommessung via exponentiellem gleitendem Durchschnitt (EMA).
- Flexibler Wetterdienst-URL: unterstützt http/https und benutzerdefinierte Ports.
- Optimierte statische Seiten: komprimierte AP-Homepage und Firmware-Update-Seiten.

---

## Weiter

- [[DE-CHANGELOG]] – Vollständige Versionshistorie
- [[DE-Troubleshooting]] – Update-Probleme lösen
- [[DE-FAQ]] – Häufige Fragen zum Firmware-Update
