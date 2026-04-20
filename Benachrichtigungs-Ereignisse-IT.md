# Eventi di notifica

OpenSprinkler supporta in totale **17 eventi di notifica configurabili**, che possono essere inviati tramite i canali di integrazione **MQTT**, **e-mail** e **IFTTT**.

> 📍 Raggiungibile tramite: **Modificare opzioni → Integrazioni → Eventi di notifica** (nella UI: “Configura eventi”)

---

## Panoramica di tutti gli eventi

| Nr. | Evento | Costante firmware | Chiave UI | Descrizione |
|:---:|:---------|:-------------------|:-------------|:-------------|
| 0 | **Avvio programma** | `NOTIFY_PROGRAM_SCHED` (0x0001) | `program` | Notifica all'inizio di un programma pianificato. |
| 1 | **Aggiornamento sensore 1** | `NOTIFY_SENSOR1` (0x0002) | `sensor1` | Cambio di stato del sensore 1 (pioggia/suolo/programma). |
| 2 | **Aggiornamento sensore di flusso** | `NOTIFY_FLOWSENSOR` (0x0004) | `flow` | Aggiornamento dei valori di misura del flusso. |
| 3 | **Aggiornamento servizio meteo** | `NOTIFY_WEATHER_UPDATE` (0x0008) | `weather` | Adattamento del tasso di irrigazione da parte del servizio meteo. |
| 4 | **Riavvio controller** | `NOTIFY_REBOOT` (0x0010) | `reboot` | Notifica quando il controller viene riavviato. |
| 5 | **Circuito di irrigazione terminato** | `NOTIFY_STATION_OFF` (0x0020) | `run` | Una stazione ha terminato il proprio ciclo. Include durata e, se presente, volume di flusso. |
| 6 | **Aggiornamento sensore 2** | `NOTIFY_SENSOR2` (0x0040) | `sensor2` | Cambio di stato del sensore 2. |
| 7 | **Aggiornamento ritardo pioggia** | `NOTIFY_RAINDELAY` (0x0080) | `rain` | Il ritardo pioggia è stato attivato, modificato o disattivato. |
| 8 | **Avvio circuito di irrigazione** | `NOTIFY_STATION_ON` (0x0100) | `station` | Una stazione è stata attivata. |
| 9 | **Avviso di flusso** | `NOTIFY_FLOW_ALERT` (0x0200) | `flow_alert` | Il flusso supera la soglia definita nel nome della stazione. |
| 10 | **Errore sotto/sovracorrente** | `NOTIFY_CURR_ALERT` (0x0400) | `curr_alert` | È stata rilevata sotto- o sovracorrente – possibile guasto hardware. |
| 11 | **Consumo idrico mensile** | `NOTIFY_MONTHLY_REPORT` (0x0800) | `monthly_report` | Riepilogo mensile del consumo d'acqua. |
| 12 | **Allarme assenza di flusso** | `NOTIFY_NOFLOW` (0x1000) | `noflow` | Nessun flusso rilevato nonostante la zona sia attiva – possibile ostruzione o guasto pompa. |
| 13 | **Allarme rottura tubo** | `NOTIFY_PIPE_BURST` (0x2000) | `pipe_burst` | Rilevato un flusso anomalo molto alto – possibile rottura della tubazione. |
| 14 | **Monitoraggio livello di avviso basso** | `NOTIFY_MONITOR_LOW` (0x4000) | `warning_low` | Il sensore di monitoraggio segnala un livello di avviso basso. |
| 15 | **Monitoraggio livello di avviso medio** | `NOTIFY_MONITOR_MID` (0x8000) | `warning_med` | Il sensore di monitoraggio segnala un livello di avviso medio. |
| 16 | **Monitoraggio livello di avviso alto** | `NOTIFY_MONITOR_HIGH` (0x10000) | `warning_high` | Il sensore di monitoraggio segnala un livello di avviso alto. |

---

## Canali di notifica

Tutti gli eventi vengono inviati tramite i canali di integrazione configurati:

| Canale | Configurazione | Descrizione |
|:------|:-------------|:-------------|
| **MQTT** | Server, porta, utente, password | Invia messaggi a un topic MQTT. Ideale per la domotica (ad es. Home Assistant, Node-RED). |
| **E-mail** | Server SMTP, mittente, destinatario | Notifiche e-mail quando si attivano gli eventi. |
| **IFTTT** | Chiave Webhooks | Integrazione con applet IFTTT per automazioni personalizzate. |
| **InfluxDB** | URL server, token, bucket | Invia dati di misura a un'istanza InfluxDB (ad es. per dashboard Grafana). |

---

## Dettagli tecnici

Gli eventi di notifica vengono salvati come **bitmask** nelle opzioni del controller:

| Bitmask | Copertura |
|:---------|:----------|
| **Opzione `o49` (`ife`)** | Bit 0–7 (eventi 0–7) |
| **Opzione `ife2`** | Bit 8–15 (eventi 8–15) |
| **Opzione `ife3`** | Bit 16+ (eventi 16+) |

Ogni bit rappresenta un evento. Se il bit è impostato, la notifica viene attivata.

### Esempio: calcolare la bitmask

Per attivare ad esempio **Avvio programma** (bit 0), **Riavvio controller** (bit 4) e **Sovracorrente** (bit 10):

```
Bit 0 = 0x0001 = 1
Bit 4 = 0x0010 = 16
Bit 10 = 0x0400 = 1024

Maschera totale = 1 + 16 + 1024 = 1041

→ o49 (ife)  = 1 + 16 = 17   (bit 0–7)
→ ife2       = 1024 >> 8 = 4  (bit 8–15)
```

---

## Configurazione consigliata

### Per la maggior parte degli utenti

Attiva solo gli eventi più importanti:

| Evento | Motivo |
|:---------|:------|
| **Errore sotto/sovracorrente** (`curr_alert`) | Rilevamento di cavo interrotto o elettrovalvola difettosa |
| **Allarme rottura tubo** (`pipe_burst`) | Avviso immediato in caso di flusso anomalo molto elevato |
| **Riavvio controller** (`reboot`) | Rilevamento di riavvii inattesi |

### Per il monitoraggio avanzato

In aggiunta:

| Evento | Motivo |
|:---------|:------|
| **Circuito di irrigazione terminato** (`run`) | Registrazione di tutti i cicli di irrigazione con durata e flusso |
| **Sensore di flusso** (`flow`) | Monitoraggio della portata in tempo reale |
| **Consumo idrico mensile** (`monthly_report`) | Panoramica periodica dei consumi |

### Raccomandazione

> ⚠️ **Evita** di attivare tutti gli eventi contemporaneamente, soprattutto **Avvio circuito di irrigazione** (`station`) con tempi di esecuzione brevi, perché può provocare un eccesso di messaggi e ritardi significativi. Con troppe notifiche, i cicli di irrigazione brevi possono essere saltati.

---

## Prossimi passi

- [[Optionen-IT|Opzioni]] – Torna alla panoramica delle opzioni
- [[Heimautomatisierung-IT|Domotica]] – MQTT, Home Assistant, Node-RED, IFTTT
- [[MCP-Server-IT|Server MCP]] – Integrazione AI con dati di notifica
- [[API-Referenz-IT|Riferimento API]] – Documentazione REST API

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
