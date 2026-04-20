# Server MCP — integrazione IA per OpenSprinkler

Il server MCP (Model Context Protocol) di OpenSprinkler consente ad assistenti IA come **GitHub Copilot**, **Claude** e **ChatGPT** di interrogare e controllare direttamente il tuo sistema di irrigazione.

---

## Due modalità operative

### 1. MCP firmware integrato (solo ESP32)

Il firmware ESP32 include un endpoint MCP HTTP integrato direttamente sul dispositivo:

```
POST http://<controller-ip>/mcp
Content-Type: application/json
```

**Vantaggi:** non serve Node.js, nessun processo separato: l'IA comunica direttamente con il controller via HTTP (transport streamable-HTTP, JSON-RPC 2.0).

**Strumenti disponibili (10):** `get_all`, `get_controller_variables`, `get_options`, `get_stations`, `get_station_status`, `get_programs`, `get_debug`, `manual_station_run`, `change_controller_variables`, `pause_queue`

### 2. Server MCP Node.js esterno (tutte le piattaforme)

Il server Node.js in `tools/mcp-server/` espone la **REST API completa** (40+ strumenti) tramite transport stdio.

**Vantaggi:** copertura completa di tutti gli endpoint API, inclusi sensori, programmi, monitor e adattamenti.

---

## Configurazione

### Requisiti

- **Node.js** ≥ 18
- Un **controller OpenSprinkler** raggiungibile in rete

### Installazione

```bash
cd tools/mcp-server
npm install
npm run build
```

### Configurazione in VS Code (GitHub Copilot)

Inserire in `.vscode/mcp.json`:

```json
{
  "servers": {
    "opensprinkler": {
      "type": "stdio",
      "command": "node",
      "args": ["tools/mcp-server/dist/index.js"],
      "env": {
        "OS_BASE_URL": "http://<CONTROLLER-IP>",
        "OS_PASSWORD_HASH": "<MD5-HASH>"
      }
    }
  }
}
```

### Configurazione in Claude Desktop

Inserire in `~/.config/claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "opensprinkler": {
      "command": "node",
      "args": ["/percorso/completo/a/tools/mcp-server/dist/index.js"],
      "env": {
        "OS_BASE_URL": "http://<CONTROLLER-IP>",
        "OS_PASSWORD_HASH": "<MD5-HASH>"
      }
    }
  }
}
```

### Calcolare l'hash della password

```bash
echo -n "la_tua_password_admin" | md5sum | awk '{print $1}'
```

---

## Strumenti disponibili

### Strumenti di lettura (query)

| Tool | Endpoint | Descrizione |
|------|----------|--------------|
| `get_all` | `/ja` | Tutti i dati (variabili, opzioni, stazioni, stato, programmi) |
| `get_controller_variables` | `/jc` | Ora dispositivo, ritardo pioggia, flusso, coda, MQTT/OTC |
| `get_options` | `/jo` | Versione firmware, fuso orario, configurazione rete, sensori |
| `get_stations` | `/jn` | Nomi stazioni, operazioni master, flag ignora pioggia/sensore |
| `get_station_status` | `/js` | Stato on/off attuale di tutte le stazioni |
| `get_programs` | `/jp` | Tutti i programmi: pianificazioni, durate, flag, nomi |
| `get_special_stations` | `/je` | Stazioni RF, remote, GPIO, HTTP/HTTPS, OTC |
| `get_log` | `/jl` | Log irrigazione (intervallo temporale o finestra storico) |
| `get_debug` | `/db` | Informazioni build, heap, flash, WiFi RSSI, PSRAM |
| `get_sensors` | `/sl` | Tutti i sensori configurati con valori correnti |
| `get_sensor_values` | `/sg` | Valori sensori (opzionalmente filtrati per numero sensore) |
| `get_sensor_log` | `/so` | Dati log sensori (JSON/CSV, intervallo temporale) |
| `get_sensor_types` | `/sf` | Tipi di sensore disponibili |
| `list_adjustments` | `/se` | Adattamenti programma basati su sensori |
| `list_monitors` | `/ml` | Monitor sensori (trigger a soglia) |
| `get_ieee802154_config` | `/ir` | Configurazione modulo radio IEEE 802.15.4 (ESP32-C5) |
| `get_zigbee_devices` | `/zg` | Elenco dispositivi ZigBee (ESP32-C5) |
| `get_zigbee_status` | `/zs` | Stato radio ZigBee (ESP32-C5) |
| `get_ble_devices` | `/bd` | Scansione/elenco dispositivi BLE (ESP32) |
| `get_rainmaker_status` | `/rk` | Stato ESP RainMaker (ESP32) |
| `backup_sensor_config` | `/sx` | Esporta configurazione sensori/adattamenti/monitor |
| `get_system_resources` | `/du` | Memoria di sistema e utilizzo storage |

### Strumenti di scrittura/controllo

#### Gestione programmi

| Tool | Endpoint | Descrizione |
|------|----------|--------------|
| `change_program` | `/cp` | Creare o modificare programmi di irrigazione |
| `delete_program` | `/dp` | Eliminare programma/i |
| `move_program_up` | `/up` | Riordinare un programma nell'elenco |
| `manual_program_start` | `/mp` | Avviare manualmente un programma salvato |

#### Controllo stazioni

| Tool | Endpoint | Descrizione |
|------|----------|--------------|
| `manual_station_run` | `/cm` | Aprire/chiudere manualmente una stazione |
| `run_once` | `/cr` | Eseguire un programma “una volta” con durate personalizzate |
| `change_station` | `/cs` | Modificare nomi e attributi delle stazioni |

#### Gestione controller

| Tool | Endpoint | Descrizione |
|------|----------|--------------|
| `change_controller_variables` | `/cv` | Abilitare/disabilitare, ritardo pioggia, riavvio |
| `change_options` | `/co` | Fuso orario, rete, sensori, stazioni master |
| `pause_queue` | `/pq` | Mettere in pausa/riprendere la coda di irrigazione |

#### Configurazione sensori

| Tool | Endpoint | Descrizione |
|------|----------|--------------|
| `configure_sensor` | `/sc` | Aggiungere/modificare/eliminare sensori |
| `read_sensor_now` | `/sr` | Attivare una lettura immediata del sensore |
| `configure_adjustment` | `/sb` | Configurare un adattamento programma basato su sensori |
| `configure_monitor` | `/mc` | Configurare un monitor a soglia per sensori |

#### Sistema

| Tool | Endpoint | Descrizione |
|------|----------|--------------|
| `set_password` | `/sp` | Cambiare la password del dispositivo |
| `change_script_urls` | `/cu` | Modificare gli URL degli script UI/meteo |
| `delete_log` | `/dl` | Eliminare i dati di log |

---

## Creazione di programmi assistita da IA

Un assistente IA può creare programmi di irrigazione completi partendo da richieste in linguaggio naturale.

### Come funziona

1. L'IA richiama `get_stations` → apprende nomi e numero delle stazioni
2. L'IA richiama `get_options` → apprende fuso orario e impostazioni alba/tramonto
3. L'IA richiama `get_programs` → vede i programmi esistenti (per evitare conflitti)
4. L'IA richiama `change_program` con `pid=-1` → crea un nuovo programma

### Codifica del programma

Lo strumento `change_program` usa questo formato:

```
v=[flag, days0, days1, [start0,start1,start2,start3], [dauer0,dauer1,...]]
```

#### Bit del flag

| Bit | Significato |
|-----|-----------|
| 0 | Abilitato (1=on) |
| 1 | Usare l'adattamento meteo (1=sì) |
| 2-3 | Restrizione: 0=nessuna, 1=giorni dispari, 2=giorni pari |
| 4-5 | Tipo pianificazione: 0=settimanale, 1=una volta, 2=mensile, 3=intervallo |
| 6 | Tipo ora di avvio: 0=ripetuta, 1=orari fissi |
| 7 | Attivare intervallo di date |

#### Codifica dei giorni

- **Settimanale:** days0 = bitmask giorno della settimana (Bit0=Lun, Bit1=Mar, … Bit6=Dom)
- **Intervallo:** days0 = resto, days1 = intervallo in giorni
- **Mensile:** days0 = giorno del mese (1–31, 32=ultimo giorno)

#### Ora di avvio

- Minuti dalla mezzanotte (0–1439)
- Alba: Bit14 impostato, Bit12=segno, Bit 0–11=offset
- Tramonto: Bit13 impostato, Bit12=segno, Bit 0–11=offset

### Esempio

L'utente dice: *“Irriga il prato (stazione 0) e le aiuole (stazione 1) ogni mattina alle 6, per 15 e 20 minuti, lun–ven, con adattamento meteo”*

```json
{
  "pid": -1,
  "name": "Irrigazione mattutina",
  "v": "[67,31,0,[360,-1,-1,-1],[900,1200,0,0,0,0,0,0]]"
}
```

- `flag=67` (abilitato + meteo + orari fissi)
- `days0=31` (lun–ven)
- `start0=360` (ore 6:00)
- `dauer0=900` (15 min), `dauer1=1200` (20 min)

---

## Adattamenti programma basati su sensori

Scalare automaticamente la durata dell'irrigazione in base ai valori live dei sensori.

### Tipi di adattamento

| Tipo | Nome | Comportamento |
|-----|------|-----------|
| 1 | LINEAR | Interpolazione lineare: sensore min→max viene mappato su factor1→factor2 |
| 2 | DIGITAL_MIN | Se sensore ≤ min: factor1, altrimenti: factor2 |
| 3 | DIGITAL_MAX | Se sensore ≥ max: factor2, altrimenti: factor1 |
| 4 | DIGITAL_MINMAX | Se sensore ≤ min OPPURE ≥ max: factor1, altrimenti: factor2 |

### Formula lineare (tipo 1)

I valori factor sono moltiplicatori di irrigazione (1.0 = 100%, 0.5 = 50%, 2.0 = 200%).

Se factor1 > factor2 (decrescente): `Risultato = (max - Sensor) / (max - min) × (Factor1 - Factor2) + Factor2`

Se factor1 < factor2 (crescente): `Risultato = (Sensor - min) / (max - min) × (Factor2 - Factor1) + Factor1`

### Esempio: meno irrigazione con terreno più umido

```json
{
  "nr": 1,
  "type": 1,
  "sensor": 1,
  "prog": 0,
  "min": 10,
  "max": 90,
  "factor1": 2.0,
  "factor2": 0.0,
  "name": "Adattamento umidità"
}
```

Con umidità al 10% → irrigazione al 200%. Con 50% → 100%. Con 90% → 0% (saltare).

### Esempio: più irrigazione con temperatura più alta

```json
{
  "nr": 2,
  "type": 1,
  "sensor": 2,
  "prog": 0,
  "min": 15,
  "max": 40,
  "factor1": 0.5,
  "factor2": 1.5,
  "name": "Adattamento temperatura"
}
```

Con 15°C → irrigazione al 50%. Con 27,5°C → 100%. Con 40°C → 150%.

### Esempio: stop pioggia (digitale)

```json
{
  "nr": 3,
  "type": 2,
  "sensor": 3,
  "prog": 0,
  "min": 5,
  "factor1": 0,
  "factor2": 1,
  "name": "Stop pioggia"
}
```

Pioggia ≤ 5 mm → fermare l'irrigazione (fattore 0). Pioggia > 5 mm → funzionamento normale.

---

## Sistema monitor

I monitor osservano i valori dei sensori e attivano o bloccano programmi in base a condizioni.

### Tipi di monitor

| Tipo | Nome | Descrizione |
|-----|------|--------------|
| 1 | MIN | Attiva se il sensore ≤ soglia |
| 2 | MAX | Attiva se il sensore ≥ soglia |
| 3 | SENSOR12 | Legge sensore digitale pioggia/suolo |
| 4 | SET_SENSOR12 | Imposta il sensore digitale OS |
| 10 | AND | AND logico di fino a 4 monitor |
| 11 | OR | OR logico di fino a 4 monitor |
| 12 | XOR | XOR logico di fino a 4 monitor |
| 13 | NOT | NOT logico di un monitor |
| 14 | TIME | Finestra temporale (giorno della settimana + fascia oraria) |
| 100 | REMOTE | Monitor su un altro OpenSprinkler |

### Parametri MIN/MAX (tipi 1, 2)

| Parametro | Tipo | Descrizione |
|-----------|-----|--------------|
| `value1` | double | Soglia |
| `value2` | double | Valore secondario (isteresi) |

### Parametri porte logiche (tipi 10, 11, 12)

| Parametro | Tipo | Descrizione |
|-----------|-----|--------------|
| `monitor1`–`monitor4` | uint16 | ID monitor (fino a 4) |
| `invers1`–`invers4` | 0/1 | Inverte la logica per ingresso |

### Parametri TIME (tipo 14)

| Parametro | Tipo | Descrizione |
|-----------|-----|--------------|
| `from` | uint16 | Ora di inizio come HHMM (ad es. 0630 = 6:30) |
| `to` | uint16 | Ora di fine come HHMM (ad es. 1800 = 18:00) |
| `wdays` | uint8 | Bitmask giorno della settimana (Bit0=Lun … Bit6=Dom) |

### Esempio: irrigare solo se è asciutto E al mattino

```
Monitor A (MIN):  sensor=Umidità, value1=30 → attiva se <30%
Monitor B (TIME): from=0600, to=1000, wdays=127 → 6–10 ogni giorno
Monitor C (AND):  monitor1=A, monitor2=B → programma solo se entrambe le condizioni sono vere
```

### Esempio: protezione gelo/calore

```json
{
  "nr": 10,
  "type": 4,
  "sensor": 2,
  "prog": 0,
  "min": 3,
  "max": 35,
  "factor1": 0,
  "factor2": 1,
  "name": "Protezione gelo-calore"
}
```

Sotto 3°C o sopra 35°C → fermare l'irrigazione. Altrimenti → funzionamento normale.

---

## Risorse MCP

Il server MCP mette a disposizione due risorse dinamiche che gli assistenti IA possono leggere come contesto:

| Risorsa | URI | Contenuto |
|-----------|-----|--------|
| `api-overview` | `opensprinkler://api-overview` | Riferimento API completo: codifica programmi, tipi sensore, adattamenti, monitor |
| `controller-summary` | `opensprinkler://controller-summary` | Dati live: firmware, stazioni, programmi, stato, WiFi |

Queste risorse forniscono all'IA tutta la documentazione necessaria per comprendere il sistema e creare programmi, configurare sensori e impostare correttamente adattamenti e monitor.

---

## Panoramica dei tipi di sensore

| ID | Nome | Descrizione |
|----|------|--------------|
| 1–5 | SMT100/TH100 | Sensori RS485 Truebner (umidità, temperatura, permittività) |
| 9 | MODBUS_RTU | Sensore Modbus RTU generico |
| 10–11 | ANALOG_EXT | Scheda di espansione analogica (tensione / percentuale) |
| 15–18 | SMT50/SMT100 | Sensori analogici di umidità e temperatura del suolo |
| 30–32 | Vegetronix | VH400, THERM200, Aquaplumb |
| 49 | USERDEF | Definito dall'utente (formula personalizzata) |
| 50–54 | OSPI | Sensori analogici OSPi + temperatura interna |
| 60–61 | FYTA | Sensori cloud FYTA (umidità, temperatura) |
| 90 | MQTT | Subscriber MQTT |
| 95 | ZIGBEE | Sensore ZigBee (ESP32-C5) |
| 96 | BLE | Sensore Bluetooth Low Energy (ESP32) |
| 100 | REMOTE | Sensore OpenSprinkler remoto |
| 101–110 | WEATHER | Servizio meteo (temp, umidità, precipitazioni, vento, ETO, radiazione) |
| 1000–1003 | GROUP | Gruppi di sensori (min, max, media, somma) |
| 10000–10001 | DIAG | Diagnostica (memoria libera, spazio libero) |
