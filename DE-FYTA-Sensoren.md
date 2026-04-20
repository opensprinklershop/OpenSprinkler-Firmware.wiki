# FYTA Pflanzensensoren einrichten

FYTA-Sensoren ermöglichen es, Bodenfeuchtigkeit und Temperatur direkt aus dem FYTA-Cloud-Dienst in OpenSprinkler zu integrieren. Die Messwerte können dann für automatische Bewässerungsanpassungen oder Monitore genutzt werden.

---

## Voraussetzungen

- **FYTA-Konto** mit mindestens einer registrierten Pflanze und einem zugeordneten FYTA-Sensor
- OpenSprinkler ESP32 oder OSPi (ESP8266 wird unterstützt, aber nur via HTTP)
- Aktive WLAN-/Netzwerkverbindung des Controllers

---

## Schritt 1: FYTA-Anmeldedaten hinterlegen

Die Verbindung zur FYTA-Cloud erfordert entweder einen **API-Token** (empfohlen) oder deine FYTA-Login-Daten (E-Mail + Passwort).

### API-Token (empfohlen)

1. Öffne [https://web.fyta.de/api-token](https://web.fyta.de/api-token) in deinem Browser.
2. Melde dich mit deinem FYTA-Konto an.
3. Kopiere den angezeigten Token.

### In OpenSprinkler eintragen

1. Öffne die OpenSprinkler-Weboberfläche.
2. Navigiere zu **Einstellungen → Sensor-Einstellungen**.
3. Klappe den Bereich **„FYTA Setup"** aus.
4. Klicke auf **„Setup FYTA credentials"**.

![FYTA Credentials Dialog](assets/fyta-credentials.png)

Im Dialog:

| Feld | Beschreibung |
|------|-------------|
| **API Token** | Füge hier deinen Token aus web.fyta.de ein *(empfohlen)* |
| **E-Mail** | Alternativ: deine FYTA-Login-E-Mail |
| **Passwort** | Alternativ: dein FYTA-Passwort |

> **Hinweis:** Wenn ein API-Token eingetragen ist, werden E-Mail und Passwort ignoriert. Lasse E-Mail und Passwort leer, wenn du einen Token verwendest.

5. Klicke auf **„Submit"** – die Zugangsdaten werden gespeichert.

---

## Schritt 2: FYTA-Sensor anlegen

1. Gehe zu **Einstellungen → Sensor-Einstellungen → Neuer Sensor**.
2. Wähle als Typ:
   - **„FYTA Moisture"** – für Bodenfeuchte (Einheit: %)
   - **„FYTA Temperature"** – für Bodentemperatur (Einheit: °C oder °F je nach FYTA-Kontoeinstellung)
3. Klicke auf den Button **„Select FYTA plant and sensor"**.

OpenSprinkler verbindet sich nun mit der FYTA-Cloud und lädt deine Pflanzenliste.

---

## Schritt 3: Pflanze auswählen

Nach dem Klick auf „Select FYTA plant and sensor" erscheint eine Liste aller Pflanzen deines FYTA-Kontos mit Vorschaubild, Spitzname und wissenschaftlichem Namen.

> Es werden nur Pflanzen angezeigt, denen ein FYTA-Sensor zugeordnet ist.

1. Klicke auf die gewünschte Pflanze.
2. Der **Name** und die **Pflanzen-ID** werden automatisch im Sensor-Formular eingetragen.
3. Passe den Sensor-Namen bei Bedarf an.
4. Klicke auf **Speichern**.

---

## Messwerte und Abfrage-Intervall

| Parameter | Wert |
|-----------|------|
| Bodenfeuchte | 0–100 % |
| Temperatur | °C oder °F (gemäß FYTA-Kontoeinstellung) |
| Abfrage-Quelle | FYTA Cloud API (HTTPS) |
| Abfrage-Intervall | Konfigurierbar im Sensor-Dialog (Empfehlung: 15–60 Minuten) |

Die Daten werden **nicht** direkt vom Sensor abgerufen, sondern von der FYTA-Cloud. Das Intervall sollte daher nicht zu kurz gewählt werden, um das FYTA-API-Limit nicht zu überschreiten.

---

## Sensor in Bewässerungsprogramme integrieren

Sobald ein FYTA-Sensor angelegt ist, kann er in zwei Arten von Automatisierungen genutzt werden:

### Programmanpassungen (Adjustments)
Passt die Bewässerungsdauer automatisch an den aktuellen Messwert an.

→ **Einstellungen → Sensor-Einstellungen → Programmanpassungen**

Beispiel: Bewässerung bei hoher Bodenfeuchte reduzieren.

### Monitore (Monitors)
Startet oder stoppt ein Programm, wenn ein Schwellenwert über- oder unterschritten wird.

→ **Einstellungen → Sensor-Einstellungen → Monitore**

Beispiel: Bewässerung starten, wenn Bodenfeuchte unter 30 % fällt.

---

## Mehrere FYTA-Sensoren

Du kannst für jede Pflanze/jeden Sensor-Typ einen eigenen Sensor-Eintrag anlegen:

- Pflanze A → FYTA Moisture (ID: 12345)
- Pflanze A → FYTA Temperature (ID: 12345)
- Pflanze B → FYTA Moisture (ID: 67890)

Alle Sensoren teilen dieselben Zugangsdaten (Token/Login) aus den FYTA-Einstellungen.

---

## Fehlerbehebung

| Problem | Ursache / Lösung |
|---------|-----------------|
| Pflanzenliste leer | Keine FYTA-Zugangsdaten hinterlegt oder Token abgelaufen → Schritt 1 wiederholen |
| Kein Messwert | Pflanze hat keinen aktiven FYTA-Sensor → in der FYTA-App prüfen |
| Temperatursensor zeigt falsches °C/°F | Wird automatisch aus der FYTA-Kontoeinstellung übernommen → in der FYTA-App unter Kontoeinstellungen ändern |
| Verbindungsfehler | Netzwerkverbindung des Controllers prüfen; FYTA-API unter [web.fyta.de](https://web.fyta.de) erreichbar? |
| ESP8266: Keine HTTPS-Verbindung | ESP8266 verwendet HTTP statt HTTPS – sicherheitsbedingte Einschränkung der Plattform |

---

## Plattform-Verfügbarkeit

| Plattform | Unterstützt | Protokoll |
|-----------|-------------|-----------|
| ESP32 | ✅ | HTTPS |
| ESP8266 | ✅ | HTTP (kein TLS) |
| OSPi (Linux) | ✅ | HTTPS |
