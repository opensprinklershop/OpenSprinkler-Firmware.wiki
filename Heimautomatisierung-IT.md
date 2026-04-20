# Automazione domestica – panoramica delle integrazioni

> OpenSprinkler può essere integrato in diversi sistemi di automazione domestica. Questa pagina offre una panoramica di tutti i tipi di integrazione supportati.

---

## Panoramica delle possibilità di integrazione

| Integrazione | Metodo | Complessità | Descrizione |
|-------------|---------|-------------|-------------|
| **MQTT** | Integrato | Semplice | Supporto MQTT nativo per eventi e comandi |
| **Home Assistant** | MQTT o integrazione HA | Semplice | Supporto ufficiale per l'integrazione HA |
| **OpenHAB** | Binding | Media | Binding OpenHAB 1.x + alternativa moderna |
| **Node-RED** | HTTP API / MQTT | Semplice | Strumento di automazione flessibile basato su flow |
| **IFTTT** | Webhooks | Semplice | Automazione web semplice |
| **Alexa / Google Home** | ESP RainMaker | Media | Controllo vocale tramite Amazon/Google |
| **REST API** | HTTP | Per sviluppatori | API completa per integrazioni personalizzate |

---

## Integrazione MQTT

OpenSprinkler supporta **MQTT in modo nativo**. Il controller può pubblicare eventi di irrigazione su un broker MQTT e ricevere comandi di controllo via MQTT.

### Configurare MQTT

1. **Modifica opzioni** (`Alt+O`) → **Integrazione** → **MQTT**.
2. Inserire i seguenti parametri:

| Parametro | Descrizione | Esempio |
|-----------|-------------|---------|
| **Host broker** | IP o hostname del broker MQTT | `192.168.1.10` |
| **Porta broker** | Porta MQTT | `1883` |
| **Nome utente** | Autenticazione MQTT (opzionale) | `mqttuser` |
| **Password** | Password MQTT (opzionale) | `segreta` |
| **Client-ID** | ID univoco del controller | `opensprinkler_01` |

3. Scegliere gli **eventi di notifica**: quali eventi devono essere pubblicati?
   - Avvio/arresto programma
   - Zone on/off
   - Ritardo pioggia
   - Cambio trigger sensore
   - Portata

### Topic MQTT

OpenSprinkler pubblica sui seguenti topic (prefisso standard: `opensprinkler/`):

| Topic | Contenuto | Direzione |
|-------|--------|---------|
| `opensprinkler/availability` | `online` / `offline` | Publish |
| `opensprinkler/station/N` | `1` (acceso) / `0` (spento) per la zona N | Publish |
| `opensprinkler/sensor/1` | Stato sensore 1 | Publish |
| `opensprinkler/raindelay` | Ritardo pioggia attivo/inattivo | Publish |
| `opensprinkler/flowrate` | Portata (con sensore di flusso) | Publish |

> **Nota**: i topic esatti dipendono dalla versione firmware. I dettagli sono nel [[API-Referenz-IT|Riferimento API]].

---

## Integrazione Home Assistant (HA)

### Metodo 1: integrazione HA ufficiale (consigliata)

OpenSprinkler è supportato nativamente da Home Assistant:

1. In Home Assistant: **Impostazioni → Dispositivi e servizi → Aggiungi integrazione**.
2. Cercare e selezionare “OpenSprinkler”.
3. Inserire indirizzo IP e password del controller.
4. Tutte le zone, i programmi e i sensori compariranno automaticamente come entità HA.

L'integrazione ufficiale permette di:
- accendere/spegnere manualmente le zone
- avviare programmi
- impostare il ritardo pioggia
- monitorare lo stato dei sensori
- creare automazioni

### Metodo 2: integrazione MQTT

Se l'integrazione nativa non è disponibile oppure si desidera maggiore flessibilità:

```yaml
# configuration.yaml (esempio)
switch:
  - platform: mqtt
    name: "Irrigazione zona 1"
    state_topic: "opensprinkler/station/0"
    command_topic: "opensprinkler/station/0/set"
    payload_on: "1"
    payload_off: "0"

sensor:
  - platform: mqtt
    name: "Sensore pioggia"
    state_topic: "opensprinkler/sensor/1"
    value_template: "{{ value }}"
```

### Esempio di automazione

```yaml
# Arrestare automaticamente l'irrigazione in caso di pioggia
automation:
  - alias: "Arrestare l'irrigazione in caso di pioggia"
    trigger:
      platform: state
      entity_id: sensor.opensprinkler_rain_sensor
      to: "1"
    action:
      service: opensprinkler.stop_all_stations
```

---

## Integrazione Node-RED

Node-RED è uno strumento di programmazione visuale basato su flow, ideale per controllare OpenSprinkler.

### Tramite HTTP API

```json
// Esempio flow: accendere la zona 1 per 5 minuti
[
    {
        "id": "start-zone",
        "type": "http request",
        "method": "GET",
        "url": "http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300",
        "name": "Avvia zona 1 (5 min)"
    }
]
```

**Parametri API**:
- `pw`: hash MD5 della password
- `sid`: ID zona (base 0)
- `en`: `1` = accendi, `0` = spegni
- `t`: durata in secondi

### Tramite MQTT

I nodi MQTT di Node-RED possono sottoscrivere e pubblicare direttamente sui topic OpenSprinkler. È il metodo più flessibile per automazioni complesse.

### Esempio: piano di irrigazione con controllo meteo

```
[Inject: ogni giorno alle 7:00] 
  → [HTTP: interrogare API meteo]
  → [Function: verificare pioggia]
  → [Se non piove: HTTP-API avvia zona]
  → [Delay 10 min]
  → [HTTP-API arresta zona]
  → [MQTT: pubblica stato]
```

---

## Integrazione OpenHAB

Guida completa in [[OpenHAB-IT|OpenHAB]].

**Sintesi**:
- **OpenHAB 1.x**: binding legacy con configurazione `openhab.cfg`
- **OpenHAB 2.x+**: binding moderno installabile tramite la UI di OpenHAB
- Supporta modalità GPIO (OSPi diretto) e modalità HTTP (tramite REST API)

---

## Integrazione IFTTT

OpenSprinkler supporta **IFTTT Webhooks** per automazioni web semplici.

### Configurazione

1. **Modifica opzioni → Integrazione → IFTTT** → inserire la chiave API Webhooks.
2. Creare un applet IFTTT con il trigger “Webhooks → Receive a web request”.
3. Scegliere un nome evento che corrisponda a quello di OpenSprinkler.

### Esempi d'uso

- Inviare una notifica di irrigazione allo smartphone
- Registrare l'avvio dell'irrigazione (ad es. in Google Sheets)
- Se è prevista pioggia → disattivare l'irrigazione

---

## Alexa e Google Home (tramite ESP RainMaker)

OpenSprinkler supporta **ESP RainMaker** per l'integrazione con Amazon Alexa e Google Home.

Guida completa in [[RainMaker-IT|RainMaker]].

**Avvio rapido**:
1. Configurare **Opzioni → Integrazione → RainMaker**.
2. Installare l'app ESP RainMaker e collegare il controller.
3. Attivare la skill RainMaker nell'app Alexa o Google Home.
4. A questo punto saranno possibili comandi vocali come “Alexa, avvia la zona 1”.

---

## REST API per integrazioni personalizzate

OpenSprinkler offre una REST API completa per gli sviluppatori:

```bash
# Recuperare tutti i dati
GET http://192.168.1.122/ja?pw=HASH

# Avviare la zona 1 per 5 minuti
GET http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300

# Arrestare tutte le zone
GET http://192.168.1.122/cv?pw=HASH&rsn=1

# Avviare il programma 1
GET http://192.168.1.122/mp?pw=HASH&pid=0&uwt=0
```

Documentazione API completa in [[API-Referenz-IT|Riferimento API]].

---

## Server MCP per integrazione IA

OpenSprinkler supporta il **Model Context Protocol (MCP)** per l'integrazione con assistenti IA come GitHub Copilot e Claude.

Guida completa in [[MCP-Server-IT|Server MCP]].

---

## Suggerimenti e best practice

| Suggerimento | Descrizione |
|------|-------------|
| **MQTT per il tempo reale** | MQTT è la soluzione migliore per eventi in tempo reale e aggiornamenti rapidi di stato. |
| **HTTP API per i comandi** | Per i comandi diretti di controllo (avvio/arresto zona), la HTTP API è spesso più semplice. |
| **Sicurezza** | Per l'accesso remoto usare sempre HTTPS oppure un tunnel sicuro (VPN/OTC). |
| **Hash password** | L'API usa l'hash MD5 della password: non salvare mai la password in chiaro negli script. |
| **Prenotazione DHCP** | Assegnare al controller un IP fisso tramite prenotazione DHCP, così le integrazioni non si rompono quando cambia l'IP. |

---

## Continua

- [[OpenHAB-IT|OpenHAB]] – Configurazione dettagliata del binding OpenHAB
- [[RainMaker-IT|RainMaker]] – Alexa/Google Home tramite ESP RainMaker
- [[MCP-Server-IT|Server MCP]] – Integrazione IA (GitHub Copilot, Claude)
- [[API-Referenz-IT|Riferimento API]] – Documentazione completa REST API
- [[MQTT-Sensor-IT|Sensore MQTT]] – Configurare i sensori MQTT
