# Disponibilità delle piattaforme

Questa pagina offre una panoramica di quali funzioni OpenSprinkler sono disponibili su quale piattaforma hardware.

---

## Piattaforme

| Sigla | Piattaforma | MCU | Ambiente di build | Descrizione |
|:-------|:----------|:----|:-------------------|:-------------|
| **ESP32-C5 Zigbee** | ESP32-C5 | RISC-V | `esp32-c5-zigbee` | Scheda di upgrade più recente con WiFi 6, Zigbee, BLE, RainMaker |
| **ESP32-C5 Matter** | ESP32-C5 | RISC-V | `esp32-c5-matter` | Come sopra, ma con Matter al posto di Zigbee |
| **ESP8266** | ESP8266 | Xtensa LX106 | `os3x_esp8266` | OpenSprinkler v3.0–3.3 (D1 Mini) |
| **OSPi** | Linux (Raspberry Pi) | ARM | `linux` | OpenSprinkler Pi, basato su RPi |

---

## Funzioni principali

| Funzione | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Controllo irrigazione** (zone, programmi, pianificazioni) | ✅ | ✅ | ✅ | ✅ |
| **Interfaccia web** (HTTP) | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** (TLS cifrato) | ✅ | ✅ | ❌ | ❌ |
| **Let's Encrypt / ACME** (certificati automatici) | ✅ | ✅ | ❌ | ❌ |
| **Accesso remoto OTC** (OpenThings Cloud) | ✅ | ✅ | ✅ | ✅ |
| **Display OLED** (128×64, I2C) | ✅ | ✅ | ✅ | ✅ |
| **Controllo con 3 pulsanti** | ✅ | ✅ | ✅ | ✅ |
| **Logging** (flash/file system) | ✅ | ✅ | ✅ | ✅ |
| **Server MCP** (integrato, `/mcp`) | ✅ | ✅ | ✅ | ✅ |
| **Numero massimo di zone** | 72 | 72 | 72 | 200 |

---

## Connettività

| Funzione | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Wi-Fi 2,4 GHz** | ✅ WiFi 6 | ✅ WiFi 6 | ✅ WiFi 4 | ✅ (tramite RPi) |
| **Wi-Fi 5 GHz** | ✅ WiFi 6 | ✅ WiFi 6 | ❌ | ✅ (tramite RPi) |
| **Ethernet** (W5500) | ✅ | ✅ | ✅ | ✅ (tramite RPi) |
| **Bluetooth Low Energy (BLE)** | ✅ | ✅ | ❌ | ✅ (tramite Bluetooth RPi) |
| **Zigbee** (IEEE 802.15.4) | ✅ | ❌ | ❌ | ❌ |
| **Modalità AP** (access point per la configurazione) | ✅ | ✅ | ✅ | ❌ |
| **PSRAM** | ✅ (8 MB) | ✅ (8 MB) | ❌ | — (RAM di sistema) |

---

## Integrazione smart home

| Funzione | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **MQTT** (PubSubClient / Mosquitto) | ✅ | ✅ | ✅ | ✅ |
| **Notifiche e-mail** | ✅ | ✅ | ✅ | ✅ |
| **IFTTT** (Webhooks) | ✅ | ✅ | ✅ | ✅ |
| **InfluxDB** | ✅ | ✅ | ✅ | ✅ |
| **Matter** (Apple Home, Google Home nativo) | ❌ | ✅ | ❌ | ❌ |
| **ESP RainMaker** (Alexa, Google Home) | ✅ | ✅ | ❌ | ❌ |
| **Dispositivi Zigbee** (sensori, attuatori) | ✅ ¹ | ❌ | ❌ | ❌ |
| **Eventi di notifica** (17 eventi) | ✅ | ✅ | ✅ | ✅ |

> ¹ I sensori Zigbee richiedono una **connessione Ethernet**, perché Wi-Fi e Zigbee condividono la stessa banda a 2,4 GHz.

---

## Sensori

| Tipo sensore | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:-----------|:---:|:---:|:---:|:---:|
| **Sensore pioggia/umidità suolo** (SN1/SN2, binario) | ✅ | ✅ | ✅ | ✅ |
| **Sensore di flusso** (SN1) | ✅ | ✅ | ✅ | ✅ |
| **Interruttore programma** (SN1/SN2) | ✅ | ✅ | ✅ | ✅ |
| **Sensori RS485/Modbus** (Truebner SMT100, TH100 ecc.) | ✅ | ✅ | ✅ | ✅ |
| **ASB Analog Extension Board** (ADS1115, x8 canali) | ✅ | ✅ | ✅ | ❌ ² |
| **Ingressi analogici OSPi** (PCF8591 / ADS1115) | ❌ | ❌ | ❌ | ✅ |
| **Sensori cloud FYTA** | ✅ | ✅ | ✅ | ✅ |
| **Sensori MQTT** (valori esterni sottoscritti) | ✅ | ✅ | ✅ | ✅ |
| **Sensori remoti** (da un altro OpenSprinkler) | ✅ | ✅ | ✅ | ✅ |
| **Sensori BLE** (Bluetooth Low Energy) | ✅ | ✅ | ❌ | ✅ |
| **Sensori Zigbee** | ✅ ¹ | ❌ | ❌ | ❌ |
| **Sensori servizio meteo** (temperatura, umidità, precipitazioni) | ✅ | ✅ | ✅ | ✅ |
| **Temperatura interna** (temperatura chip) | ✅ | ✅ | ❌ | ✅ |
| **Sensore personalizzato** (User Defined, ASB) | ✅ | ✅ | ✅ | ❌ ² |
| **Gruppi sensori e monitor** | ✅ | ✅ | ✅ | ✅ |

> ² OSPi dispone di ingressi analogici propri tramite PCF8591/ADS1115. La scheda ASB è progettata per controller basati su ESP.

---

## Meteo e adattamento irrigazione

| Funzione | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **% irrigazione** (manuale) | ✅ | ✅ | ✅ | ✅ |
| **Metodo Zimmerman** | ✅ | ✅ | ✅ | ✅ |
| **ETo (evapotraspirazione)** | ✅ | ✅ | ✅ | ✅ |
| **Media su più giorni** (programmi a intervallo) | ✅ | ✅ | ✅ | ✅ |
| **Restrizioni meteo** (pioggia, temperatura, regola CA) | ✅ | ✅ | ✅ | ✅ |
| **Provider dati meteo** (Apple, OpenMeteo, AccuWeather, WU, DWD) | ✅ | ✅ | ✅ | ✅ |

---

## Alimentazione e hardware

| Funzione | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 < v3.4 | ESP8266 v3.4 | OSPi |
|:---------|:---:|:---:|:---:|:---:|:---:|
| **Funzionamento AC** (24VAC) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Funzionamento DC** (6–24VDC) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Funzionamento Latch** (valvole latch) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **USB-C Power Delivery (PD/PPS/AVS)** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Misura corrente** (sottocorrente/sovracorrente) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Trasmettitore RF** (433/315 MHz) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Schede di espansione** (expander) | ✅ (fino a 72) | ✅ (fino a 72) | ✅ (fino a 72) | ✅ (fino a 72) | ✅ (fino a 200) |

---

## Stazioni virtuali (tipi di zona)

| Tipo zona | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Standard** (uscita fisica) | ✅ | ✅ | ✅ | ✅ |
| **RF** (prese radio 433/315 MHz) | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (IP)** | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (OTC)** | ✅ | ✅ | ✅ | ✅ |
| **GPIO** | ✅ | ✅ | ✅ | ✅ |
| **HTTP** | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** | ✅ | ✅ | ❌ | ❌ |

---

## Aggiornamento firmware

| Funzione | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------|:---:|:---:|:---:|:---:|
| **Aggiornamento OTA** (tramite Web UI) | ✅ | ✅ | ✅ | ❌ ³ |
| **Aggiornamento OTA** (manuale, upload file) | ✅ | ✅ | ✅ | ❌ ³ |
| **Partizioni OTA doppie** (protezione rollback) | ✅ | ✅ | ❌ | — |
| **Aggiornamento tramite script** (SSH/Shell) | ❌ | ❌ | ❌ | ✅ |

> ³ Gli aggiornamenti OSPi avvengono tramite riga di comando (`build.sh` / Git Pull) invece che tramite Web UI.

---

## Sistema di build e sviluppo

| Proprietà | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:------------|:---:|:---:|:---:|:---:|
| **Sistema di build** | PlatformIO | PlatformIO | PlatformIO | PlatformIO / `build.sh` |
| **Framework** | Arduino (ESP-IDF) | Arduino (ESP-IDF) | Arduino | Native (g++) |
| **Dimensione flash** | 8 MB | 8 MB | 4 MB | — (scheda SD) |
| **LTO** (Link-Time Optimization) | ✅ | ✅ | ❌ | ❌ |
| **Modalità debug** (`ENABLE_DEBUG`) | ✅ | ✅ | ✅ | ✅ |
| **Build Docker** | ❌ | ❌ | ❌ | ✅ |

---

## Legenda

| Simbolo | Significato |
|:------:|:----------|
| ✅ | Disponibile e supportato |
| ❌ | Non disponibile su questa piattaforma |
| — | Non applicabile (architettura piattaforma diversa) |

---

## Note

- **ESP32-C5 Zigbee vs. Matter:** può essere attivo sempre e solo **uno** dei due protocolli, perché entrambi usano la stessa radio IEEE 802.15.4. Durante l'installazione del firmware va scelta la variante desiderata.
- **BLE su OSPi:** utilizza lo stack Bluetooth del Raspberry Pi (`libbluetooth`), non lo stack BLE ESP32.
- **MQTT su OSPi:** utilizza la libreria nativa `libmosquitto` invece di PubSubClient (Arduino).
- **InfluxDB su OSPi:** utilizza l'implementazione C++ (`influxdb-cpp`) invece della libreria Arduino.
- **Coesistenza Zigbee + WiFi:** su ESP32-C5, WiFi e Zigbee condividono il modulo radio a 2,4 GHz. Per i sensori Zigbee è quindi necessaria una **connessione Ethernet**. Durante le scansioni BLE, la Zigbee-PTI (Packet Traffic Information) viene ridotta per limitare le interferenze.
- **PSRAM:** solo i controller basati su ESP32-C5 dispongono di PSRAM esterna (8 MB), usata per buffer più grandi (pagine web, OTF, DB Zigbee).

---

## Continua

- [[Optionen-IT|Opzioni]] – Tutte le impostazioni del controller nel dettaglio
- [[Installation-IT|Installazione]] – Hardware e cablaggio
- [[ESP32-Upgrade-IT|Upgrade ESP32]] – Upgrade a ESP32-C5
- [[Benachrichtigungs-Ereignisse-IT|Eventi di notifica]] – Tutti i 17 eventi di notifica
- [[API-Referenz-IT|Riferimento API]] – Documentazione REST API

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
