# WLAN-Einrichtung

## Ersteinrichtung über Access Point

Beim ersten Start (oder nach Factory Reset) startet OpenSprinkler im **AP-Modus**:

1. WLAN **`OS_xxxxxxx`** erscheint in der Netzwerkliste
2. Verbinde dich mit diesem Netzwerk
3. Browser öffnen → `192.168.4.1`
4. SSID und Passwort deines Heimnetzwerks eingeben
5. Auf **„Verbinden"** klicken

Nach erfolgreichem Verbinden:
- Controller startet neu im Station-Modus
- IP-Adresse mit Taste **B1** anzeigen
- Zugriff über `http://<ip-adresse>`

---

## Kabelgebundenes Ethernet

Ab OpenSprinkler v3.2 als optionales Zubehör verfügbar:

1. Flachbandkabel des Ethernet-Moduls anschließen (polarisiert)
2. RJ45-Kabel anschließen
3. Modul **vor** dem Einschalten anschließen
4. Controller erkennt das Modul automatisch

---

## WLAN zurücksetzen

1. Tasten **B3 + B2** gleichzeitig drücken
2. „Auf AP-Modus zurücksetzen?" erscheint
3. Mit **B3** bestätigen → Neues WLAN einrichten

---

## Statische IP einrichten

**Empfohlen:** DHCP-Reservierung am Router (MAC-Adresse → feste IP).

**Alternativ:** In OpenSprinkler Optionen DHCP deaktivieren und IP/Gateway/DNS manuell eingeben.

---

## Hinweise

| Thema | Info |
|-------|------|
| WLAN-Frequenz | Nur **2.4 GHz** (kein 5 GHz) |
| WPA2/WPA3 | Wird unterstützt |
| Versteckte SSID | Wird unterstützt |

---

## Weiter: [[DE-Bedienoberfläche]] | [[DE-Optionen]] | [[DE-Firmware-Update]]
