# Provisioning ESP RainMaker

Questo documento descrive come il firmware OpenSprinkler gestisce il provisioning di ESP RainMaker, coprendo sia il metodo **BLE Claiming** sia il metodo **On-Network**.

## Panoramica

ESP RainMaker richiede due elementi prima che un dispositivo possa essere controllato dal cloud:

1. **Claiming** — il dispositivo ottiene certificati TLS dal server di claiming di Espressif. Questi certificati autenticano il dispositivo per la comunicazione MQTT con il cloud RainMaker.
2. **Mappatura utente-nodo** — il dispositivo viene collegato all'account RainMaker dell'utente, in modo che possa essere controllato dall'app sul telefono.

## Metodi di provisioning

### BLE Claiming (prima configurazione)

Usato quando il dispositivo **non ha certificati TLS** (primo avvio oppure dopo un reset di fabbrica).

**Flusso:**

1. Il firmware rileva l'assenza di un certificato client TLS nella factory NVS (`esp_rmaker_factory_get("client_cert")`)
2. Il core RainMaker viene avviato (`RMaker.start()`)
3. Il provisioning BLE inizia tramite `WiFiProv.beginProvision(NETWORK_PROV_SCHEME_BLE, ...)`
4. Il dispositivo si annuncia come dispositivo BLE (nome servizio: `PROV_XXXXXX`)
5. L'utente apre l'app ESP RainMaker sul telefono → "Add Device" → esegue la scansione BLE
6. L'app del telefono si collega tramite BLE e:
   - inoltra il CSR (Certificate Signing Request) al server di claiming di Espressif
   - restituisce al dispositivo il certificato TLS firmato
   - opzionalmente fornisce le credenziali Wi-Fi
7. Il dispositivo salva i certificati TLS nella factory NVS
8. Viene emesso `RMAKER_EVENT_CLAIM_SUCCESSFUL`
9. Il dispositivo si collega a MQTT tramite Wi-Fi oppure Ethernet

**Priorità:** durante il BLE claiming, la radio BLE è usata esclusivamente per il provisioning. La scansione BLE per i sensori (`sensor_radio_early_init()`) viene **rimandata** fino al completamento del claiming. Dopo l'evento `CLAIM_SUCCESSFUL`, le risorse BLE vengono rilasciate e la scansione dei sensori riprende.

### Provisioning On-Network (mappatura utente-nodo)

Usato quando i certificati TLS esistono già ma il dispositivo deve ancora essere collegato all'account utente.

**Flusso:**

1. Il firmware rileva un certificato client TLS valido → modalità normale
2. Il core RainMaker si avvia e connette MQTT
3. Il servizio di controllo locale si avvia (`esp_local_ctrl`) su una porta TCP
4. mDNS annuncia `_esp_local_ctrl._tcp` per il rilevamento da parte dell'app sul telefono
5. L'utente apre l'app ESP RainMaker → "Add Device" → "On Network"
6. Il telefono trova il dispositivo tramite mDNS nella rete locale
7. L'utente inserisce il PIN PoP (Proof of Possession)
8. La richiesta di mappatura utente-nodo viene inviata al cloud RainMaker

**Requisito:** il telefono e il dispositivo devono trovarsi nella stessa rete (Wi-Fi o Ethernet).

## Supporto Ethernet

Entrambi i metodi di provisioning funzionano con Ethernet:

- **Ethernet + BLE Claiming:** il dispositivo ha connettività di rete tramite Ethernet. Il BLE viene usato solo per l'handshake di claiming (il telefono fa da proxy per il CSR). L'interfaccia web resta accessibile su Ethernet durante il BLE claiming. Dopo il claiming, MQTT si connette tramite Ethernet.

- **Ethernet + On-Network:** il controllo locale e mDNS vengono annunciati sia sull'interfaccia Wi-Fi STA sia su quella Ethernet. L'app sul telefono rileva il dispositivo nella rete locale tramite una delle due interfacce.

## Priorità dei sensori

Durante il BLE claiming, i sensori che usano BLE (ad es. sensori BLE di temperatura) vengono posticipati:

- `sensor_radio_early_init()` viene **saltato** quando `OSRainMaker::sensors_deferred()` restituisce true
- `sensor_api_connect()` viene **ritardato** fino al completamento del claiming
- Dopo `CLAIM_SUCCESSFUL`, un periodo di tolleranza di 3 secondi consente la pulizia BLE (`HANDLER_FREE_BLE`)
- Poi `sensor_radio_early_init()` viene eseguito automaticamente, seguito da `sensor_api_connect()`

Si tratta di un ritardo una tantum durante la configurazione iniziale del dispositivo. Nei riavvii successivi (certificati già presenti), i sensori si inizializzano subito.

## Endpoint API

`GET /rk?pw=<hash>` restituisce lo stato del provisioning:

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `provisioning` | 0/1 | Qualsiasi provisioning attivo (BLE o On-Network) |
| `ble_claiming` | 0/1 | Claiming assistito via BLE in corso |
| `sensors_deferred` | 0/1 | Inizializzazione BLE dei sensori in attesa del provisioning |
| `local_ctrl_active` | 0/1 | Rilevamento On-Network disponibile |
| `pop` | string | PIN Proof of Possession (da eFuse) |
| `prov_service` | string | Nome del servizio BLE per l'app sul telefono |

## PoP (Proof of Possession)

Il PoP deriva dall'indirizzo MAC eFuse del dispositivo ed è univoco per ogni dispositivo. Viene mostrato sempre:

- nel log seriale all'avvio
- sul display LCD durante il provisioning BLE
- nell'interfaccia web (popup RainMaker → PIN PoP)
- tramite l'endpoint API `/rk`

## Timeout e fallback

- Il provisioning BLE ha un **timeout di 5 minuti** nella macchina a stati Wi-Fi
- Se l'app sul telefono non si collega entro 5 minuti, il dispositivo torna alla modalità STA+AP
- L'interfaccia web torna accessibile tramite l'AP (192.168.4.1) oppure via Ethernet
- Un riavvio ritenta il BLE claiming se i certificati non esistono ancora

## Log di debug

Tutti gli eventi di provisioning vengono registrati con il tag `RMAKER` a livello INFO tramite le macro `RM_LOGI` / `RM_LOGW` / `RM_LOGE`. Messaggi chiave:

```
I (xxx) RMAKER: === RainMaker BLE CLAIMING mode ===
I (xxx) RMAKER: BLE provisioning has PRIORITY over sensor BLE — sensors deferred
I (xxx) RMAKER: Starting BLE provisioning: service=PROV_XXXXXX pop=XXXXXXXX
I (xxx) RMAKER: Event: CLAIM_STARTED — contacting claiming server...
I (xxx) RMAKER: Event: CLAIM_SUCCESSFUL — TLS certs provisioned!
I (xxx) RMAKER: === Claiming successful — TLS certs received ===
I (xxx) RMAKER: Sensor BLE init will resume after BLE cleanup (~3s)
```

## File sorgente

- `opensprinkler_rainmaker.h` / `.cpp` — integrazione RainMaker, logica di provisioning
- `main.cpp` — macchina a stati Wi-Fi, rinvio dell'inizializzazione sensori
- `opensprinkler_server.cpp` — endpoint API `/rk`
- `sensors.cpp` — `sensor_radio_early_init()`, `is_radio_early_init_done()`
