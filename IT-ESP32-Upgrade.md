# Scheda di upgrade ESP32

La **scheda di upgrade ESP32-C5** di OpenSprinklerShop consente di sostituire il modulo processore ESP8266 originale di un **OpenSprinkler 3.2 o 3.3** con un potente modulo ESP32-C5, trasformando così il collaudato controller di irrigazione in una moderna piattaforma di controllo connessa.

> ⚠️ **Compatibilità:** la scheda di upgrade è adatta **solo** a **OpenSprinkler v3.2 e v3.3**. **Non** è compatibile con OpenSprinkler v3.4, che è già dotato di hardware più potente di fabbrica.

[![Confronto ESP32 vs ESP8266](https://osshop.b-cdn.net/wp-content/uploads/2026/03/IMG_20260315_185538-600x800.avif)](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
*Confronto: ESP8266 (in basso) e scheda di upgrade ESP32-C5 (in alto, installata)*

---

## Perché effettuare l'upgrade?

L'**ESP8266** originale di OpenSprinkler 3.x è collaudato e affidabile, ma con i requisiti moderni raggiunge i suoi limiti:

| Caratteristica | ESP8266 (originale) | ESP32-C5 (upgrade) |
|---------|-------------------|-------------------|
| WLAN | 2,4 GHz (WiFi 4) | 2,4 + 5 GHz (**WiFi 6**) |
| Bluetooth | ❌ | ✅ BLE (lettura sensori) |
| ZigBee | ❌ | ✅ Hub + client |
| Matter | ❌ | ✅ sperimentale |
| Alexa / Google Home | limitato | ✅ tramite ESP RainMaker |
| Memoria flash | 4 MB | **16 MB** (+12 MB) |
| Integrazione IA (MCP) | ❌ | ✅ integrata |
| Longevità futura | limitata | ✅ elevata |

> La scheda di upgrade ESP32 è **compatibile al 100% con le API**: tutte le app, i programmi e le configurazioni esistenti continuano a funzionare esattamente come prima dopo la sostituzione.

---

## Funzionalità nel dettaglio

### 🌐 WiFi 6 (2,4 + 5 GHz)

Il modulo ESP32-C5 supporta **WiFi 6** su entrambe le bande di frequenza. Questo rende la connessione Wi-Fi più stabile e più pronta per il futuro, soprattutto in ambienti con molti dispositivi collegati.

### 📡 ZigBee

Due modalità operative:

- **Modalità hub ZigBee**: OpenSprinkler diventa il coordinatore ZigBee e può gestire direttamente sensori e dispositivi ZigBee. Richiede una **connessione Ethernet** (modulo W5500), perché la radio Wi-Fi viene usata per ZigBee.
- **Modalità client ZigBee**: OpenSprinkler si collega come dispositivo a una rete ZigBee esistente (ad esempio un hub ZigBee di Home Assistant). Il Wi-Fi resta disponibile.

### 🔵 Bluetooth BLE

I sensori BLE (ad es. sensori di umidità del suolo o tag di temperatura) possono essere letti direttamente, senza un gateway aggiuntivo.

### 🏠 Matter (sperimentale)

Matter consente l'integrazione diretta con **Apple Home**, **Google Home**, **Amazon Alexa** e altre piattaforme smart home compatibili con Matter. Tutte le zone e i dati dei sensori possono essere controllati e letti tramite l'interfaccia Matter.

> ⚠️ Poiché ZigBee e Matter si basano entrambi su **IEEE 802.15.4**, può essere attiva **una sola tecnologia alla volta**. Matter può anche essere disattivato completamente.

### 🗣️ ESP RainMaker (Alexa e Google Home)

Con **ESP RainMaker**, OpenSprinkler si collega in modo nativo ad Amazon Alexa e Google Home, senza cloud di terze parti né workaround con IFTTT.

Ulteriori informazioni: [[IT-RainMaker|RainMaker]]

### 🤖 Integrazione IA (MCP)

L'endpoint **MCP integrato** (`/mcp`) consente il controllo diretto da parte di assistenti IA come GitHub Copilot o Claude.

Ulteriori informazioni: [[IT-MCP-Server|Server MCP]]

---

## Installazione

### Requisiti

- OpenSprinkler **v3.2** o **v3.3** (con ESP8266)
- Piccolo cacciavite a croce
- Ambiente di lavoro antistatico consigliato

### Procedura passo passo

1. **Salvare la configurazione**: Menu → Esporta configurazione (creare un backup JSON!)
2. **Spegnere il controller** e scollegare l'alimentazione
3. Aprire il controller (viti sul coperchio)
4. Estrarre con cautela il **modulo ESP8266** dallo zoccolo (tirare in modo uniforme e piatto)
5. Inserire la **scheda di upgrade ESP32-C5** nello zoccolo, facendo attenzione all'orientamento corretto (osservare tacca/contrassegno)
6. Chiudere il contenitore e ricollegare l'alimentazione
7. Il controller si avvia automaticamente in **modalità AP** (compare la nuova rete Wi-Fi `OS_xxxxxx`)
8. Configurare il Wi-Fi: aprire `192.168.4.1` nel browser → inserire SSID + password
9. Ripristinare la configurazione: Menu → Importa configurazione

### Scegliere il firmware

Dopo l'installazione è possibile scegliere la variante firmware appropriata:

| Variante firmware | Descrizione |
|------------------|-------------|
| `firmware_zigbee.bin` | ZigBee (hub o client) + BLE |
| `firmware_matter.bin` | Matter (sperimentale) + BLE |

Aggiornamento firmware: [[IT-Firmware-Update|Aggiornamento del firmware]]

---

## Confronto: upgrade ESP32 vs OSPi

| | Upgrade ESP32 | OSPi (Raspberry Pi) |
|-|--------------|-------------------|
| Formato | Compatto (direttamente in OpenSprinkler) | Sistema RPi separato |
| Consumo energetico | Molto basso | Più alto (sistema Linux) |
| Smart home | RainMaker, Matter, ZigBee | Tramite componenti aggiuntivi (OpenHAB, HASS) |
| Manutenzione | Nessuna manutenzione Linux | Aggiornamenti Linux necessari |
| Zone | Fino a 72 | Fino a 200 |
| Setup | Semplice (plug & play) | Più impegnativo tecnicamente |

> 💡 **Consiglio:** chi cerca una soluzione compatta, a basso consumo e con moderne funzioni smart home, senza dover amministrare un Raspberry Pi, troverà nella scheda di upgrade ESP32 la scelta ideale.

---

## Prodotto e fonti

- 🛒 [Scheda ESP32 per OpenSprinkler 3.3 — Upgrade](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
- 📝 [Articolo del blog sulla scheda di upgrade](https://opensprinklershop.de/2026/04/06/upgrade-board/)

---

## Continua: [[IT-Installation|Installazione]] | [[IT-Firmware-Update|Aggiornamento del firmware]] | [[IT-RainMaker|RainMaker]] | [[IT-MCP-Server|Server MCP]]
