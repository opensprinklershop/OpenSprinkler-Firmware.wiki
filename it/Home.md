# OpenSprinkler Firmware — Wiki

![OpenSprinkler](https://opensprinkler.com/wp-content/uploads/2012/06/os-logo.png)

## 🌍 Sprache / Language

| Sprache | Startseite |
|---------|------------|
| Deutsch | [[de/Home|Deutsch]] |
| English | [[en/Home|English]] |
| Français | [[fr/Home|Français]] |
| Italiano | [[it/Home|Italiano]] |

Benvenuto nel wiki ufficiale del progetto **OpenSprinkler Firmware** di [OpenSprinklerShop](https://opensprinklershop.de).

OpenSprinkler è un controller di irrigazione open source basato sul web, progettato come sostituto completo dei tradizionali programmatori per irrigazione. Il dispositivo offre un'interfaccia web intuitiva, accesso remoto, regolazione dell'irrigazione in base al meteo e ampie possibilità di integrazione nei sistemi di domotica.

---

## 📚 Panoramica del wiki

### Per iniziare

| Pagina | Descrizione |
|-------|-------------|
| [[it/So-funktionierts|Come funziona]] | Panoramica: ambiti di utilizzo, requisiti e configurazione passo dopo passo |
| [[it/Schnellstart|Avvio rapido]] | Collegare il dispositivo, configurare il Wi‑Fi e metterlo in funzione (15 minuti) |
| [[it/Installation|Installazione]] | Installazione hardware dettagliata: cablaggio, espansioni, modulo Ethernet |
| [[it/WLAN-Einrichtung|Configurazione Wi‑Fi]] | Configurare il Wi‑Fi, collegare il modulo Ethernet, impostare un IP statico |
| [[it/Firmware-Update|Aggiornamento firmware]] | Aggiornamento firmware Over-the-Air (OTA) per tutte le varianti hardware |

### Utilizzo

| Pagina | Descrizione |
|-------|-------------|
| [[it/Bedienoberfläche|Interfaccia utente]] | Panoramica dell'interfaccia web, display LCD e comandi tramite pulsanti |
| [[it/Programme|Programmi]] | Creare programmi di irrigazione, pianificazioni e correzioni meteo |
| [[it/Optionen|Opzioni]] | Panoramica dettagliata di tutte le impostazioni del controller |
| [[it/Benachrichtigungs-Ereignisse|Eventi di notifica]] | Tutti i 17 eventi di notifica configurabili (MQTT, e-mail, IFTTT) |

### Sensori e ampliamenti

| Pagina | Descrizione |
|-------|-------------|
| [[it/Analog-Sensor-API|API sensori analogici]] | Sensori analogici, scheda ASB, Modbus RS485 – documentazione API completa |
| [[it/Modbus-Sensoren|Sensori Modbus]] | Truebner SMT100, Aquaflex, TH100 e altri sensori di umidità del terreno Modbus |
| [[it/Truebner-FAQ|FAQ sensori Truebner]] | Risoluzione dei problemi dei sensori Truebner: cavi, tensione, interfacce |
| [[it/FYTA-Sensoren|Sensori FYTA]] | Configurare e integrare i sensori cloud per piante FYTA |
| [[it/MQTT-Sensor|Sensore MQTT]] | Configurare il sensore MQTT e ricevere dati |
| [[it/Remote-Sensor|Sensore remoto]] | Integrare sensori OpenSprinkler remoti e stati dei relè |

### Integrazione e API

| Pagina | Descrizione |
|-------|-------------|
| [[it/API-Referenz|Riferimento API]] | Documentazione completa della REST API per integrazioni personalizzate |
| [[it/MCP-Server|Server MCP]] | Integrazione AI (GitHub Copilot, Claude) tramite Model Context Protocol |
| [[it/RainMaker|RainMaker]] | Integrazione ESP RainMaker / Alexa / Google Home |
| [[it/Heimautomatisierung|Domotica]] | Panoramica di tutte le integrazioni domotiche (MQTT, HA, Node-RED, IFTTT) |
| [[it/OpenHAB|OpenHAB]] | Configurare il binding OpenHAB per OpenSprinkler |

### Riferimento

| Pagina | Descrizione |
|-------|-------------|
| [[it/Plattform-Verfügbarkeit|Disponibilità delle piattaforme]] | Quali funzioni sono disponibili su quale hardware (ESP32-C5, ESP8266, OSPi) |

### Aiuto e riferimento

| Pagina | Descrizione |
|-------|-------------|
| [[it/FAQ|FAQ]] | Domande frequenti: preacquisto, installazione, utilizzo |
| [[it/Troubleshooting|Troubleshooting]] | Diagnostica dei problemi e soluzioni passo dopo passo |
| [[it/CHANGELOG|CHANGELOG]] | Cronologia delle versioni del firmware |

---

## Varianti hardware

| Modello | Descrizione | Immagine |
|--------|-------------|------|
| **OpenSprinkler v3.4** | Versione più recente con USB-C (modello DC), case compatto (125×79×25 mm) | ![v3.4](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg) |
| **OpenSprinkler v3.0–3.3** | Collaudato, 140×56×33 mm, connettore barrel jack | ![v3.0–3.3](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg) |
| **OpenSprinkler Pi (OSPi)** | Basato su Raspberry Pi, espandibile fino a 200 zone | ![OSPi](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg) |

### Modelli di alimentazione (v3.x)

| Modello | Alimentazione | Tipi di valvole | Caratteristica |
|--------|--------------------|-----------|-----------| 
| **AC** | Trasformatore 24VAC (arancione/rosso) | Valvole standard 24VAC, relè pompa | Sostituzione più semplice con impianti 24VAC esistenti |
| **DC** | 6–24VDC (barrel jack / USB-C) | Valvole 24VAC + valvole DC (non latch) | Flessibile, indipendente dalla rete, adatto al solare |
| **Latch** | 6–24VDC (barrel jack) | Solo valvole latch (polarizzate) | Per solenoidi latch con corrente di mantenimento molto bassa |

---

## Dati tecnici (panoramica breve)

| Caratteristica | OpenSprinkler v3.x | OpenSprinkler Pi (OSPi) |
|------------|-------------------|------------------------|
| Numero di zone | 8 (espandibile a 72) | 8 (espandibile a 200) |
| Connettività | Wi‑Fi 2,4 GHz + LAN opzionale | Raspberry Pi (Wi‑Fi/LAN) |
| Ingressi sensori | 2 × SN (pioggia, suolo, flusso, interruttore) | 2 × SN |
| LCD/pulsanti | OLED 128×64, 3 pulsanti | OLED 128×64, 3 pulsanti |
| Aggiornamento firmware | Over-the-Air (OTA) | Script/rete |
| Consumo energetico | 0,5–0,9 W | 0,5 W + RPi |
| Dimensioni v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Link utili

| Link | Descrizione |
|------|-------------|
| [opensprinklershop.de](https://opensprinklershop.de) | Shop ufficiale per Germania/Europa |
| [opensprinkler.com](https://opensprinkler.com) | Sito del produttore |
| [Repository GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware) | Codice sorgente del firmware |
| [Portale di supporto](https://support.openthings.io) | Supporto ufficiale |
| [Forum della community](https://opensprinkler.com/forums/) | Forum utenti |
| [Documentazione API](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) | Riferimento REST API (inglese) |
| [Video tutorial](https://openthings.freshdesk.com/support/solutions/articles/5000860920) | Video introduttivi |
