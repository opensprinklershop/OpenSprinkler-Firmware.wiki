# Installation

## Wichtige Sicherheitshinweise

> ⚠️ **OpenSprinkler ist NICHT wasserdicht.** Für den Außenbereich ist ein wasserdichtes Gehäuse erforderlich.

> ⚠️ **AC-Modell (international):** Verwende einen 24VAC-Transformator, der dem Netzspannungsstandard deines Landes entspricht.

---

## Zonenverkabelung

Jedes Magnetventil hat **zwei Drähte**:

| Draht | Anschluss |
|-------|-----------|
| Gemeinsamer Draht (von allen Ventilen) | **COM** |
| Einzelner Ventildraht | **Zone 1, 2, 3, ...** |

- Alle Ventile teilen sich **einen COM-Draht** (NICHT GND!)
- OpenSprinkler hat **zwei COM-Klemmen** (intern verbunden)
- Bei **polarisierten Ventilen** (DC/Latch): Plusdraht → COM, Minusdraht → Zone

---

## Schritt-für-Schritt

### 1. Kabel beschriften und alten Controller abklemmen

Beschrifte alle Kabel: Strom, COM, Zonen 1–8, Master/Pumpe, Sensorkabel.

### 2. OpenSprinkler montieren

Die grünen Klemmenblöcke sind **abnehmbar** — für einfachere Verkabelung vollständig abziehen und im abgezogenen Zustand verschrauben.

- **AC-Modell v3.4:** 24VAC-Transformator in den roten Stromanschluss
- **AC-Modell v3.0-3.3:** 24VAC-Kabel in den orangefarbenen Anschlussblock
- **DC / LATCH-Modell:** DC-Adapter in den schwarzen Stromanschluss (COM = positiv)

**Sensor-Anschluss:**
- Signalkabel → SN1 und GND (oder SN2 für zweiten Sensor)
- ⚠️ Sensor-Signalkabel NICHT an COM anschließen!

### 3. Zonen-Erweiterungen (optional)

> Hauptcontroller **ausschalten** bevor Expander angeschlossen werden!

**DIP-Schalter-Einstellungen:**

| Expander | DIP-Position |
|----------|-------------|
| 1. Expander | DOWN DOWN |
| 2. Expander | UP DOWN |
| 3. Expander | DOWN UP |
| 4. Expander | UP UP |

**Zonen-Zuordnung:**
- Hauptcontroller: Zonen 1–8
- 1. Expander: Zonen 9–24
- 2. Expander: Zonen 25–40

### 4. WLAN oder Ethernet einrichten

Siehe [[Schnellstart]] und [[WLAN-Einrichtung]].

---

## OpenSprinkler Pi (OSPi) — Besonderheiten

- Raspberry Pi wird separat benötigt
- Unterstützt bis zu **200 Zonen**
- USB RS485 Modbus Adapter für Sensoren empfohlen

---

## Weiter: [[WLAN-Einrichtung]] | [[Bedienoberfläche]] | [[Programme]]
