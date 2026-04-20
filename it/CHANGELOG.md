# Changelog

Tutte le modifiche rilevanti sono documentate qui, raggruppate per versione di rilascio.

---

## 2.4.0 (Build 186) — 2026-03-15

### Binari firmware
- `firmware_zigbee.bin` — variante ESP32-C5 ZigBee + BLE
- `firmware_matter.bin` — variante ESP32-C5 Matter + BLE
- `firmware_esp8266.bin` — ESP8266 (OS 3.x)

---

### Nuove funzionalità

#### Protocollo Matter (CHIP)
- Aggiunto il supporto completo al protocollo Matter per ESP32-C5.
- Implementato il controllo della finestra di commissioning e l'output del codice QR.
- Le informazioni di pairing Matter vengono fornite tramite JSON API.

#### Modalità ZigBee Gateway
- Nuova API per la configurazione della radio IEEE 802.15.4: commutazione a runtime tra modalità Matter e ZigBee.
- Modalità ZigBee Gateway per ESP32-C5: join, gestione e interrogazione dei dispositivi.
- Persistenza della configurazione in LittleFS in formato JSON.
- Nuovi endpoint per leggere/impostare la modalità radio, eseguire il join di una rete ZigBee e gestire i dispositivi in modalità gateway.

#### Modalità client ZigBee — datapoint locali
- OpenSprinkler segnala i propri dati sensore, le zone, i programmi e lo stato del sensore pioggia a un coordinator ZigBee.
- Endpoint ZCL per temperatura, umidità, flusso, sensori analogici, zone, programmi e sensore pioggia.
- Sincronizzazione periodica dei valori sensore e degli stati zona con il coordinator ZigBee.

#### Aggiornamenti firmware OTA online
- Gestione aggiornamenti online in `online_update.cpp` / `online_update.h`.
- Controllo del manifest: rilevamento automatico delle versioni firmware disponibili.
- Nuovi endpoint per interrogare lo stato aggiornamento, avviare un aggiornamento e recuperare dati di backup.

#### Server MCP
- Implementato il server MCP OpenSprinkler in `tools/mcp-server/`.
- Espone l'intera REST API OpenSprinkler come strumenti MCP per assistenti IA (ad es. GitHub Copilot).
- Strumenti supportati: `get_all`, `get_debug`, `get_sensors`, `get_zigbee_devices`, `get_ble_devices`, `get_system_resources`, `get_station_status`, `get_options` e altri.

---

### Coesistenza BLE e ZigBee

#### Radio Coexistence Manager
- Nuovo modulo `radio_coex.h` / `radio_arbiter` per la coesistenza WiFi/ZigBee/BLE su ESP32-C5.
- Radio arbiter per controllo prioritario: il traffico web ha precedenza, mentre sono possibili scansioni BLE periodiche in parallelo.
- ZigBee opera a priorità ridotta durante le scansioni BLE (`sensor_zigbee_pause` / `sensor_zigbee_resume`).
- Inizializzazione anticipata di BLE e ZigBee in `sensors.cpp` per garantire una corretta allocazione delle risorse.

#### Arricchimento delle informazioni sui dispositivi ZigBee
- Informazioni su produttore e modello vengono ereditate dai dati sensore salvati in `ZigbeeDeviceInfo`.
- Basic Cluster (ZCL): `ManufacturerName` e `ModelIdentifier` vengono interrogati e persistiti per i dispositivi ZigBee.
- Implementati lookup Vendor API per produttori di sensori ZigBee noti.
- Aggiunto hinting di profilo per i dispositivi Tuya.

#### Miglioramenti BLE
- `BLEDeviceInfo` esteso con i campi del Device Information Service (DIS) (produttore, modello).
- Flag `adv_data_pending_push` per la gestione dei push dei dati advertisement.
- Accesso thread-safe a `discovered_ble_devices` tramite mutex in `sensor_ble.cpp`.
- Inizializzazione dello stato batteria su `UINT32_MAX` per valori non ancora misurati.

---

### Sensori e Sensor API

#### Miglioramenti
- Nuovi scratch test per ADS1115 e SC16IS752 per un rilevamento sensori più affidabile.
- Funzione `detect_asb_board` aggiornata ai nuovi metodi di rilevamento ADS1115.
- Logica di rilevamento I2C per ADS1115 adattata per evitare falsi negativi su ESP8266.
- Rivisto il mapping degli unit ID sensore; aggiunta la nuova unità “litri”; aumentato il numero massimo di nomi unità sensore.
- Migliorato l'handler interno dei dati sensore: il flag `data_ok` viene impostato anche quando i dati restano invariati.

#### Protocollo Tuya
- Implementato il protocollo ZigBee specifico Tuya: i report DP vengono elaborati e mappati su attributi standard.
- Migliorata la logica gateway per registrazioni dispositivi e interrogazioni del Basic Cluster.

#### MQTT deferred push e coordinamento
- I messaggi MQTT vengono memorizzati in coda in caso di guasto rete e inviati dopo il ripristino della connessione.
- L'avvio MQTT viene saltato durante la ZigBee join mode o il lock ZigBee, per evitare interferenze.
- Migliorata la logica di report dei sensori ZigBee con gestione boost e considerazione della join mode.

---

### Web API / server HTTP

#### Nuovo endpoint: consumo idrico mensile (`/jw`)
- Restituisce i dati del consumo idrico mensile, inclusi pulse rate e registrazioni correnti della portata.
- `server_json_matter` e `server_zigbee_status` ora includono stato sensori per SN1/SN2 e dati meteo.

#### Pairing Matter
- Output JSON per le informazioni di pairing Matter (codice QR e codice manuale) disponibile tramite API.

---

### Ottimizzazioni memoria ESP32-C5

#### PSRAM
- Introdotte utility di analisi PSRAM (`psram_debug.cpp`, `analyze_psram.py`).
- Array di animazione UI e ticker di riavvio usano `EXT_RAM_BSS_ATTR` per una migliore gestione memoria.

#### TLS 1.3
- TLS 1.3 abilitato; protocolli più vecchi (TLS 1.2, DTLS) disabilitati.
- Configurata l'accelerazione hardware per AES, SHA, ECC e MPI.
- Mantenute solo le curve ECC e gli algoritmi crittografici necessari per TLS 1.3.

#### Fallback software AES
- `aes_sw_fallback.cpp`: wrapper fallback software AES per situazioni con poca RAM interna disponibile.
- Allocatori di memoria mbedTLS personalizzati usano SPIRAM quando la RAM interna è esaurita.
- Script pre-build `pre_build_sdkconfig.py` per l'ottimizzazione automatica di sdkconfig.

---

### Correzioni di bug

| Area | Descrizione |
|---|---|
| Rete | Macchina a stati WiFi: rimossa condizione STA impossibile nel ramo AP-mode; impediva la corretta logica di riconnessione (IP `0.0.0.0` dopo perdita di connessione). |
| Sensori | Rimossa la logica legacy di caricamento binario per i sensori; i file sensore corrotti vengono rinominati al caricamento invece di causare un crash. |
| ESP8266 | Aggiunte definizioni pin per ESP8266 in `defines.cpp` / `defines.h`. |
| Zigbee | I tipi sensore non supportati vengono gestiti correttamente al caricamento; i dati JSON grezzi vengono conservati. |
| Build | Corretti i comandi di upload e le configurazioni in `platformio.ini`. |

---

### Limitazioni note
- Le varianti ZigBee e Matter non possono essere attive contemporaneamente su ESP32-C5; la modalità radio deve essere commutata via API.
- Gli aggiornamenti online richiedono una connessione Internet attiva e un manifest aggiornamenti raggiungibile.

---

## Versioni precedenti

Per i changelog delle versioni precedenti (2.3.x e precedenti), vedere [`archive.md`](archive.md) oppure la [pagina GitHub Releases](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases).
