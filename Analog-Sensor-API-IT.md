# API dei sensori analogici

La **API dei sensori analogici** estende OpenSprinkler con sensori analogici e digitali tramite **Analog Sensor Board (ASB)** e **Modbus RS485**.

> 📖 [Documentazione API dei sensori analogici (PDF)](https://osshop.b-cdn.net/wp-content/uploads/2025/02/Analog-Sensor-API-Doku.pdf)

---

## Hardware supportato

| Hardware | Descrizione |
|----------|-------------|
| **ASB 1.0/1.1** | Fino a 8 ingressi analogici (0–5V) |
| **Adattatore Truebner RS485** | Fino a 64 sensori Modbus RS485 |
| **OSPi PCF8591** | 4 ingressi analogici (8 bit, I2C) |
| **OSPi ADS1115** | 2×4 ingressi (16 bit, I2C) |
| **Adattatore USB RS485** | Per OSPi, percorso dispositivo nel file `rs485` |

---

## Creare un sensore

**Menu → Configurazione sensore analogico → Aggiungi sensore**

---

## Tipi di sensore

### Modbus RS485 (Truebner)

| Tipo | Grandezza misurata |
|-----|-----------|
| SMT100 RS485 — moisture mode | Umidità del suolo (% VWC) |
| SMT100 RS485 — temperature mode | Temperatura del suolo (°C) |
| SMT100 RS485 — permittivity mode | Permittività |
| TH100 RS485 — humidity mode | Umidità dell'aria (%) |
| TH100 RS485 — temperature mode | Temperatura (°C) |

**Campo ID:** indirizzo Modbus del sensore

### Analog Sensor Board (ASB)

| Tipo | Grandezza misurata |
|-----|-----------|
| ASB — voltage mode | Tensione in volt |
| ASB — 0..3.3V to 0..100% | Tensione come % |
| ASB — SMT50 moisture | Umidità del suolo |
| ASB — SMT50 temperature | Temperatura del suolo |
| ASB — SMT100-analog moisture | Umidità del suolo |
| ASB — SMT100-analog temperature | Temperatura del suolo |
| ASB — Vegetronix VH400 | Umidità del suolo |
| ASB — Vegetronix AquaPlumb | Livello di riempimento % |
| ASB — user defined sensor | Definito dall'utente |

**Campo ID:** numero di connessione sull'ASB (0–7; ID=0 = connessione 9)

### Sensori virtuali

| Tipo | Descrizione |
|-----|-------------|
| **MQTT** | Valore da topic MQTT |
| **Remote Sensor** | Sensore di un altro OpenSprinkler |
| **Weather — temperature/humidity/precipitation/wind** | Dati meteo |
| **Sensor Group** | Min/Max/Avg/Sum di più sensori |
| **FYTA Moisture / Temperature** | Sensori cloud FYTA |

---

## Impostare l'indirizzo Modbus

1. Scollegare tutti gli altri sensori
2. Creare il sensore e inserire l'indirizzo desiderato nel campo **ID**
3. Premere il pulsante **“Imposta l'ID Modbus SMT100”**
4. Etichettare il sensore (pennarello indelebile)

---

## Adattamenti programma

**Menu → Impostazioni sensori → Adattamenti programma**

Adattare automaticamente la durata dell'irrigazione in base ai valori del sensore.  
Esempio: se l'umidità del suolo > 60% → ridurre la durata allo 0%.

---

## Monitor

**Menu → Impostazioni sensori → Monitor**

Avviare/arrestare automaticamente i programmi al raggiungimento di soglie.  
Esempio: avviare l'irrigazione quando l'umidità del suolo scende sotto il 25%.

---

## Documentazione API completa

# API dei sensori analogici

## Panoramica

L'estensione Analog Sensor per il firmware OpenSprinkler offre un supporto completo per l'integrazione di vari sensori nel tuo sistema di controllo dell'irrigazione. Questa estensione consente decisioni di irrigazione basate sui dati e sulle condizioni ambientali in tempo reale, aiutando a ottimizzare l'uso dell'acqua e la salute delle piante.

### Caratteristiche principali

**Supporto sensori:**
- **Sensori RS485/Modbus:** sensori professionali come Truebner SMT100 (modalità umidità del suolo, temperatura, permittività) e TH100 (umidità, temperatura)
- **Sensori analogici:** supporto per schede di espansione analogiche (ASB) con ingressi in tensione (0-5V, 0-3.3V) e sensori diffusi come Vegetronix VH400, SMT50, THERM200
- **Sensori wireless:** integrazione di sensori MQTT, BLE e Zigbee
- **Sensori remoti:** interrogazione di sensori di altri dispositivi OpenSprinkler nella rete
- **Dati meteo:** integrazione dei dati dei servizi meteo (temperatura, umidità, precipitazioni, vento, ETO)
- **Sensori virtuali:** creare gruppi di sensori (min, max, media, somma) per combinare più letture
- **Sensori definiti dall'utente:** configurare sensori personalizzati con formule di conversione flessibili

**Gestione dati:**
- **Storico:** sistema di logging a più livelli (giornaliero, settimanale, mensile) con retention configurabile
- **Esportazione dati:** esportare i dati sensore in JSON o CSV per l'analisi
- **Filtri e query:** filtraggio avanzato per intervallo temporale, tipo di sensore e soglie di valore
- **Pulizia automatica:** rimozione automatica di outlier e dati vecchi

**Controllo irrigazione:**
- **Adattamenti programma:** adeguare automaticamente la durata dell'irrigazione in base ai valori dei sensori, con scaling lineare o digitale
- **Regole di monitoraggio:** creare condizioni complesse per attivare programmi (soglie min/max, finestre temporali, operazioni logiche)
- **Logica multifattore:** combinare più sensori e monitor con porte logiche AND/OR/XOR/NOT
- **Funzioni di sicurezza:** limiti di runtime massimi, periodi di cooldown, esecuzione basata su priorità

**Configurazione:**
- **Sistema unità flessibile:** supporto per %, V, mV, °C, °F, kPa, cbar e unità personalizzate
- **Strumenti di calibrazione:** offset e fattori di scala per misure accurate
- **Backup e ripristino:** esportare e importare configurazioni complete dei sensori
- **Integrazione di rete:** protocolli sensore basati su RS485, MQTT e HTTP

### Autenticazione

Tutti gli endpoint API richiedono l'autenticazione tramite password usando il parametro `pw`. La password può essere fornita in due formati:

1. **Password in chiaro:** `pw=your_password` (sconsigliato in produzione)
2. **Hash MD5:** `pw=<passwordhash>` dove `<passwordhash>` è l'hash MD5 della password

Per motivi di sicurezza, tutti gli esempi in questa documentazione usano il placeholder `<passwordhash>`. Sostituiscilo con la tua password effettiva o con il suo hash MD5 quando esegui chiamate API.

**Esempio:**
```
# Uso della password in chiaro (solo sviluppo)
/sl?pw=mypassword

# Uso dell'hash MD5 (consigliato)
/sl?pw=a94a8fe5ccb19ba61c4c0873d391e987
```

---

## Aggiornamenti recenti

### Febbraio 2026

**Supporto IEEE 802.15.4 unificato (ESP32-C5):**
- Supporto nativo ZigBee e Matter uniti in un unico binario firmware (`esp32-c5` PlatformIO environment)
- Modalità radio selezionabile a runtime tramite gli endpoint `/ir` e `/iw` (vedi [IEEE802154_API.md](IEEE802154_API.md))
- Modalità ZigBee Gateway (`activeMode=2`): ESP32-C5 come coordinatore ZigBee con gestione dispositivi (`/zg`)
- Modalità client ZigBee (`activeMode=3`): ESP32-C5 si unisce a reti ZigBee esistenti con ricerca rete (`/zj`)
- Nuovi endpoint: `/ir`, `/iw`, `/zj`, `/zs`, `/zg` per configurazione radio IEEE 802.15.4 e gestione ZigBee
- Gli endpoint ZigBee legacy (`/zd`, `/zo`, `/zc`) restano disponibili per compatibilità retroattiva
- Endpoint di pairing Matter (`/jm`) aggiornato con il campo `matter_enabled` in base alla modalità runtime
- Documentazione sensori ZigBee aggiornata (modalità ZigBee nativa e Zigbee2MQTT)

### Gennaio 2025

**ID tipi di sensore:**
- Aggiunti i tipi di sensore mancanti: Zigbee (95), BLE (96), sensori FYTA (60-61)
- Corretti gli ID dei sensori ASB (10, 11, 15-18, 30-32, 49)
- Aggiunti i tipi di sensore diagnostici (10000-10001)
- Aggiornati i tipi di gruppo sensori (1000-1003)

**ID unità:**
- Aggiunti nuovi tipi di unità: km/h (9), Level (10), Permittivity/DK (11), Lumen (12), Lux (13)
- Corretto lo schema di numerazione degli ID unità (0-13, 99)

**Tipi di monitor:**
- Corretti gli ID dei tipi di monitor: AND (10), OR (11), XOR (12), NOT (13), TIME (14), REMOTE (100)
- Aggiornate le descrizioni dei tipi di monitor

**Miglioramenti aggiuntivi:**
- Aggiunti dettagli di configurazione dei flag RS485 con documentazione a livello di bit
- Aggiunti esempi d'uso e spiegazioni per i gruppi di sensori
- Migliorati gli esempi di configurazione dei sensori MQTT
- Aggiunto supporto ai tipi dati per sensori RS485 (uint16, int16, uint32, int32, float, double)
- Aggiunte guide dettagliate di configurazione per tutti i tipi di sensore:
  - Sensori BLE (ESP32 e OSPI/BlueZ)
  - Sensori Zigbee (tramite Zigbee2MQTT)
  - Sensori cloud FYTA
  - Sensori OpenSprinkler remoti
  - Sensori servizio meteo
  - Sensori interni/diagnostici
- Aggiunta la configurazione del UUID della caratteristica GATT per BLE
- Aggiunte note sulla coesistenza RF per BLE/WiFi su ESP32
- Aggiunti dettagli sull'integrazione dell'API FYTA
- Aggiunte linee guida per l'uso dei sensori meteo

---

## Indice
- [Disponibilità per piattaforma](#disponibilita-per-piattaforma)
- [Configurazione dei sensori](#configurazione-dei-sensori)
- [Recupero dei dati dei sensori](#recupero-dei-dati-dei-sensori)
- [Logging dei sensori](#logging-dei-sensori)
- [Adattamenti programma](#adattamenti-programma)
- [Monitoraggio](#monitoraggio)
- [Endpoint di utilità](#endpoint-di-utilita)

---

## Disponibilità per piattaforma

Non tutti gli endpoint e i tipi di sensore sono disponibili su ogni piattaforma hardware. La tabella seguente riepiloga il supporto piattaforma per ciascun gruppo di endpoint.

### Disponibilità degli endpoint

| Endpoint | Descrizione | ESP32 | ESP32-C5 | ESP8266 | OSPi/Linux |
|----------|-------------|:-----:|:--------:|:-------:|:----------:|
| `/si` | Configurare i parametri di un sensore definito dall'utente | ✅ | ✅ | ✅ | ✅ |
| `/sc` | Configurare sensore | ✅ | ✅ | ✅ | ✅ |
| `/sj` | Ottenere la configurazione MQTT/URL | ✅ | ✅ | ✅ | ✅ |
| `/sk` | Impostare la configurazione MQTT/URL | ✅ | ✅ | ✅ | ✅ |
| `/sa` | Impostare indirizzo RS485 | ✅ | ✅ | ✅ | ✅ |
| `/sl` | Elencare tutti i sensori | ✅ | ✅ | ✅ | ✅ |
| `/sg` | Ottenere i valori sensore | ✅ | ✅ | ✅ | ✅ |
| `/sr` | Leggere subito il sensore | ✅ | ✅ | ✅ | ✅ |
| `/sf` | Ottenere i tipi di sensore | ✅ | ✅ | ✅ | ✅ |
| `/so` | Ottenere il log sensori | ✅ | ✅ | ✅ | ✅ |
| `/sn` | Cancellare il log sensori | ✅ | ✅ | ✅ | ✅ |
| `/sb` | Configurare un adattamento | ✅ | ✅ | ✅ | ✅ |
| `/se` | Elencare gli adattamenti | ✅ | ✅ | ✅ | ✅ |
| `/sd` | Calcolare l'adattamento | ✅ | ✅ | ✅ | ✅ |
| `/sh` | Ottenere i tipi di adattamento | ✅ | ✅ | ✅ | ✅ |
| `/mc` | Configurare monitor | ✅ | ✅ | ✅ | ✅ |
| `/ml` | Elencare i monitor | ✅ | ✅ | ✅ | ✅ |
| `/mt` | Ottenere i tipi di monitor | ✅ | ✅ | ✅ | ✅ |
| `/sx` | Backup configurazione | ✅ | ✅ | ✅ | ✅ |
| `/du` | Risorse di sistema | ✅ | ✅ | ✅ | ✅ |
| `/ir` | Lettura modalità IEEE 802.15.4 | ❌ | ✅ | ❌ | ❌ |
| `/iw` | Scrittura modalità IEEE 802.15.4 | ❌ | ✅ | ❌ | ❌ |
| `/zj` | Join rete ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zs` | Stato ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zg` | Gestione dispositivi ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zd` | Dispositivi ZigBee rilevati | ❌ | ✅¹ | ❌ | ❌ |
| `/zo` | Apertura rete ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zc` | Azzera flag ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/jm` | Informazioni pairing Matter | ✅² | ✅² | ❌ | ❌ |
| `/bd` | Scansione dispositivi BLE | ✅ | ❌ | ❌ | ❌ |
| `/bs` | Stato dispositivi BLE | ✅ | ❌ | ❌ | ❌ |
| `/bc` | Cancella dispositivi BLE | ✅ | ❌ | ❌ | ❌ |

> ¹ Richiede il flag di build `OS_ENABLE_ZIGBEE`  
> ² Richiede il flag di build `ENABLE_MATTER`

### Disponibilità dei tipi di sensore

| Tipo sensore | Descrizione | ESP32 | ESP32-C5 | ESP8266 | OSPi/Linux |
|-------------|-------------|:-----:|:--------:|:-------:|:----------:|
| 1–9 | RS485/Modbus | ✅ | ✅ | ✅ | ✅ |
| 10–49 | ASB (Analog Sensor Board) | ✅ | ✅ | ✅ | ❌ |
| 50–54 | Ingressi analogici OSPI | ❌ | ❌ | ❌ | ✅ |
| 60–61 | Sensori cloud FYTA | ✅ | ✅ | ✅ | ✅ |
| 90 | Sottoscrizione MQTT | ✅ | ✅ | ✅ | ✅ |
| 95 | ZigBee (nativo) | ❌ | ✅ | ❌ | ❌ |
| 95 | ZigBee (tramite Zigbee2MQTT/MQTT) | ✅ | ✅ | ✅ | ✅ |
| 96 | Sensore BLE | ✅ | ❌ | ❌ | ✅³ |
| 100 | Sensore OS remoto | ✅ | ✅ | ✅ | ✅ |
| 101–110 | Servizio meteo | ✅ | ✅ | ✅ | ✅ |

---

## Continua: [[Modbus-Sensoren-IT|Sensori Modbus]] | [[FYTA-Sensoren-IT|Sensori FYTA]] | [[MQTT-Sensor-IT|Sensore MQTT]] | [[Remote-Sensor-IT|Sensore remoto]]
