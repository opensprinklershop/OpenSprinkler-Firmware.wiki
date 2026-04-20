# Riferimento API

Documentazione completa della REST API per OpenSprinkler Firmware 2.2.1(4).

**URL di base:** `http://<controller-ip>/`  
**Autenticazione:** hash MD5 della password come parametro `pw`

---

## Firmware 2.2.1(4) API Reference [Nov 1, 2025]

### 0. Panoramica

* **Autenticazione** (`pw`): tutte le chiamate API richiedono la password del dispositivo tramite il parametro `pw`. Il valore deve essere fornito come hash MD5 in minuscolo. L'app OpenSprinkler e le interfacce web gestiscono automaticamente questo hashing. Se effettui chiamate API dirette, devi eseguire l'hash della password in chiaro prima di inviare la richiesta. Puoi usare qualsiasi comune [strumento di generazione MD5](https://www.md5hashgenerator.com/) a questo scopo.
* **IP del dispositivo**: in tutto questo documento, `os-ip` indica l'indirizzo IP o l'hostname del controller.
* **Parametri dei comandi**: i parametri possono essere inviati in qualsiasi ordine. **NON** è necessario includere tutti i parametri in una richiesta: ogni parametro omesso manterrà il suo valore attuale sul dispositivo.
* **Valori di ritorno**: sono tutti formattati in JSON, ad esempio: `{"fwv":221}`, `{"result":1}`. Di seguito è riportato l'elenco dei codici di errore:

|Codice|Significato|
|:---|:------|
|`1` |Successo|
|`2` |Non autorizzato (password del dispositivo mancante o errata)|
|`3` |Mancata corrispondenza (nuova password e password di conferma non coincidono)|
|`16`|Dati mancanti (mancano parametri obbligatori)|
|`17`|Fuori intervallo (il valore supera l'intervallo consentito)|
|`18`|Errore formato dati (i dati forniti non corrispondono al formato richiesto)|
|`19`|Errore codice RF (il codice RF non corrisponde al formato richiesto)|
|`32`|Pagina non trovata (pagina inesistente o file richiesto mancante)|
|`48`|Non consentito (ad es. non è possibile operare sulla stazione richiesta)|
|`64`|Upload non riuscito (ad es. aggiornamento firmware OTA non riuscito)|

---
### 1. Modifiche principali

* **Supporto per OpenSprinkler v3.4 alimentato in DC**: include due nuove variabili relative a **USB-PD (Power Delivery)**:
    * `tpdv` (Target PD Voltage), nelle [opzioni del controller](#4-ottenere-le-opzioni-jo) (`/jo`), imposta la tensione PD di destinazione.
    * `apdv` (Actual PD Voltage), nelle [variabili del controller](#2-ottenere-le-variabili-del-controller-jc) (`/jc`), riporta la tensione PD attiva.
* **Opzione di accodamento per esecuzioni manuali**: le azioni manuali possono ora scegliere se le nuove zone devono partire subito o più tardi. Si applica a [**Esecuzione manuale di una stazione**](#11-esecuzione-manuale-di-una-stazione-cm), [**Programma Esegui-una-volta**](#17-programma-esegui-una-volta-cr) e [**Avvio manuale di un programma**](#12-avvio-manuale-di-un-programma-mp).
    * È stato aggiunto un nuovo parametro `qo` per questi comandi, che consente di scegliere se aggiungere le zone alla coda, inserirle in testa oppure sostituire la coda esistente.

Di seguito, <span class="hl">le nuove modifiche rispetto al firmware precedente sono evidenziate in verde come qui.</span>

---

### 2. Ottenere le variabili del controller `/jc`
**Uso**: <code>http://os-ip/jc?**pw**=xxx</code>

|Variabile |Spiegazione |
|:--------|:---------- |
|`devt` | Ora del dispositivo in secondi Unix epoch (ora locale, regolata sul fuso orario del dispositivo).|
|`nbrd` | Numero di gruppi/schede da 8 stazioni, incluso il controller principale.|
|`en`   | Bit di abilitazione operativa (`1`: abilitato; `0`: disabilitato).|
|`sn1`  | Stato del sensore 1 (`1`: attivo; `0`: inattivo).|
|`sn2`  | Stato del sensore 2 (solo OS v3.x e OSPi).|
|`rd`   | Flag di rain delay (`1`: ritardo pioggia manuale attivo; `0`: non attivo).|
|`rdst` | Ora di fine rain delay (secondi epoch); `0`: il rain delay non è attivo.|
|`sunrise`| Ora dell'alba di oggi, numero di minuti dalla mezzanotte.|
|`sunset` | Ora del tramonto di oggi, numero di minuti dalla mezzanotte.|
|`eip`  | IPv4 esterno, come intero a 32 bit: `(ip[3]<<24)+(ip[2]<<16)+(ip[1]<<8)+ip[0]`.|
|`lwc`  | Timestamp (secondi epoch) dell'ultima **richiesta** meteo.|
|`lswc` | Timestamp (secondi epoch) dell'ultima **risposta** meteo. `0` significa che non c'è ancora stata alcuna risposta valida.|
|`lupt` | Ora dell'ultimo riavvio del dispositivo (secondi epoch).|
|`lrbtc`| Codice causa dell'ultimo riavvio (vedi [Elenco delle cause di riavvio](#24-elenco-delle-cause-di-riavvio)).|
|`lrun` | Record dell'ultima esecuzione: `[station_index, program_index, duration, end_time_epoch]`.|
|`RSSI` | Intensità del segnale Wi-Fi (`dBm`, solo OS 3.x).|
|`mac`  | Indirizzo MAC hardware.|
|`loc`  | Coordinate GPS della posizione del dispositivo.|
|`jsp`  | URL JavaScript. Predefinito: `https://ui.opensprinkler.com/js`|
|`wsp`  | URL script meteo. Predefinito: `weather.opensprinkler.com`|
|`wto`  | Opzioni di adattamento meteo (i campi dipendono dal metodo di adattamento selezionato).|
|`wtdata`| Dati grezzi inoltrati dal server meteo; usati per calcolare la percentuale di irrigazione.|
|`wterr`| Codice di errore dell'ultima risposta del server meteo (vedi [Elenco dei codici di errore meteo](#25-elenco-dei-codici-di-errore-meteo)).|
|`ifkey`| Chiave IFTTT Webhooks (abilita le notifiche IFTTT).|
|`mqtt` | Parametri di configurazione MQTT.|
|`curr` | Assorbimento totale di corrente su tutte le zone (`mA`). Disponibile solo sui controller con rilevamento corrente.|
|`sbits`| Bit di stato delle stazioni. Array in cui ogni byte è un bitfield LSB per un gruppo da 8 stazioni. Esempio: `2` (`0b00000010`) → la `2ª` stazione è aperta; `192` (`0b11000000`) → la `7ª` e l'`8ª` stazione sono aperte.|
|`ps`   | Stato del programma per stazione: ogni elemento rappresenta una stazione composta da quattro numeri `[pid, rem, start, gid]`, dove `pid`: indice del programma (`0`: non in esecuzione), `rem`: secondi rimanenti, `start`: ora di inizio, `gid`: ID gruppo sequenziale. Se `sbit=0` ma `pid!=0`, la stazione è in coda (in attesa ma non ancora in esecuzione). |
|`flwrt`| Finestra di conteggio flusso (secondi). Questo valore dipende dal firmware e <u>**NON**</u> è la frequenza di campionamento del flusso. Invece `flcrt/flwrt` fornisce la portata (clic al secondo).|
|`flcrt`| Conteggio flusso (finestrato): numero di clic del sensore di flusso negli ultimi `flwrt` secondi.|
|`flcto` | <span class="hl">Conteggio flusso (totale): clic cumulativi del sensore di flusso dall'accensione (azzerati al riavvio).|
|`pq`   | Stato pausa (`0`: inattivo; `1`: attivo).|
|`pt`   | Timer conto alla rovescia per una pausa attiva (secondi).|
|`nq`   | Numero di elementi nella coda programma (zone in esecuzione o in attesa).|
|`otc`  | Parametri di configurazione OpenThings Cloud (OTC).|
|`otcs` | Stato connessione OTC (`0`: non abilitato; `1`: connessione in corso; `2`: disconnesso; `3`: connesso).|
|`dname`| Nome del dispositivo (incluso nei messaggi di notifica per identificare il controller).|
|`gpio` | Array di pin GPIO liberi/disponibili (utilizzabili per stazioni GPIO).|
|`email`| Impostazioni di notifica e-mail.|
|`ocs`  | Stato sovracorrente. `0`: nessuno; `255`: sovracorrente di sistema; altri valori: indice della stazione che ha causato la sovracorrente (l'indice stazione parte da `1`).|
|`wtrestr`| Stato restrizione meteo (`0`: inattivo; `1`: attivo).|
|`wls`  | Array dei livelli di irrigazione medi correnti su più giorni. La lunghezza dipende dal provider (ad es. Apple fino a 10 giorni; altri potrebbero supportarne meno).|
|`apdv` | <span class="hl">Tensione USB-PD attiva/effettiva (V); sola lettura, per OS v3.4 alimentato in DC.</span>|


---

### 3. Modificare le variabili del controller `/cv`

**Uso**: <code>http://os-ip/cv?**pw**=xxx&**rsn**=x&**rrsn**=x&**rbt**=x&**en**=x&**rd**=x&**re**=x&**update**=x&**ap**=x&**rocs**=x</code>

|Parametro |Significato |
|:----------|:-------|
|`rsn`  |Reimposta tutte le stazioni (sia in esecuzione sia in coda). `1` attiva il reset; `0`: nessun effetto.|
|`rrsn` |Reimposta tutte le stazioni **in esecuzione** (ma non quelle in coda). `1` attiva il reset.|
|`rbt`  |Riavvia il controller. `1` attiva il riavvio.|
|`en`   |Abilita/disabilita il funzionamento. `1`: abilita; `0`: disabilita.|
|`rd`   |Imposta il rain delay (ore). Intervallo: `0–32767`. `0` annulla qualsiasi rain delay attivo.|
|`re`   |Imposta il controller in modalità estensione remota. `1`: abilita; `0`: disabilita.|
|`ap`   |Ripristina la modalità AP per riconfigurare il Wi-Fi senza cancellare impostazioni/programmi. Effettivo solo su OS 3.x.|
|`update`|Attiva l'aggiornamento firmware (solo OSPi/Linux).|
|`rocs` |Azzera lo stato di sovracorrente (ocs). `1`: azzera.|

<br>**Esempi:**

* `http://os-ip/cv?pw=xxx&rbt=1`: riavvia il controller
* `http://os-ip/cv?pw=xxx&en=0`: disabilita il funzionamento
* `http://os-ip/cv?pw=xxx&rd=24`: imposta un rain delay di 24 ore

---

### 4. Ottenere le opzioni `/jo`
**Uso**: <code>http://os-ip/jo?**pw**=xxx</code>

<u>Nota</u>: le opzioni contrassegnate come **RO** sono di sola lettura e non modificabili tramite il comando `/co`

|Variabile |Spiegazione|
|:--------|:----------|
| `fwv`             | Versione firmware (ad es. `221` → v2.2.1). **RO**|
| `fwm`             | Numero di revisione minore del firmware. **RO**|
| `tz`              | Fuso orario (`offset_hours*4+48`). Esempi: `GMT+0`→`48`; `GMT−4`→`32`; `GMT+9:30`→`86`. Il valore deve essere compreso tra `0–108`.|
| `dhcp`            | Usa DHCP (`1`: sì, `0`: no).|
| `ip{1,2,3,4}`     | IP statico (ignorato se `dhcp=1`).|
| `gw{1,2,3,4}`     | IP gateway/router (ignorato se `dhcp=1`).|
| `dns{1,2,3,4}`    | IP server DNS (ignorato se `dhcp=1`).|
| `subn{1,2,3,4}`   | Maschera subnet (ignorata se `dhcp=1`).|
| `ntp`             | Usa sincronizzazione NTP (`1`: sì, `0`: no).|
| `ntp{1,2,3,4}`    | IP server NTP personalizzato (ignorato se `ntp=0`).|
| `hp{0,1}`         | Byte basso e alto della porta HTTP: `http_port=(hp1<<8)+hp0`.|
| `hwv`             | Versione hardware. **RO**|
| `hwt`             | Tipo hardware (`0xAC`: alimentazione AC; `0xDC`: alimentazione DC; `0x1A`: Latch). **RO**|
| `ext`             | Numero di schede di espansione da 8 stazioni (escluso il controller principale).|
| `sdt`             | Tempo di ritardo stazione (secondi). Intervallo `[-600, 600]` (cioè `[-10, 10]` minuti), con incrementi di `5` secondi.|
| `mas`/`mas2`      | Indici delle stazioni master 1 e 2 (`0`: nessuna).|
| `mton`/`mton2`    | Tempo corretto di accensione master 1 e 2 (secondi). Intervallo `[-600, 600]`, passo `5`.|
| `mtof`/`mtof2`    | Tempo corretto di spegnimento master 1 e 2 (secondi). Intervallo `[-600, 600]`, passo `5`.|
| `sn1t`            | Tipo sensore 1. `0`: nessuno, `1`: pioggia, `2`: flusso, `3`: terreno, `240`: interruttore programma.|
| `sn1o`            | Opzione sensore 1. `0`: normalmente chiuso, `1`: normalmente aperto (predefinito).|
| `sn1on`/`sn1of`   | Ritardo attivazione/disattivazione sensore 1 (minuti).|
| `sn2t`/`sn2o`     | Tipo/opzione sensore 2 (stessa semantica del sensore 1).|
| `sn2on`/`sn2of`   | Ritardo attivazione/disattivazione sensore 2 (minuti).|
| `wl`              | Livello acqua (% irrigazione). Intervallo `0–250`.|
| `den`             | Bit di abilitazione operativa. Per modificarlo, usare il comando `/cv`.|
| `ipas`            | Ignora password. `1`: ignora; `0`: non ignorare.|
| `devid`           | ID dispositivo.|
| `con`/`lit`/`dim` | Valori contrasto/retroilluminazione/dimming LCD.|
| `bst`             | Tempo boost (millisecondi) per controller alimentati in DC e Latch. Intervallo `0–1000`, passo `4`.|
| `uwt`             | Metodo di adattamento meteo. `0`: manuale; `1`: Zimmerman; `2`: auto rain delay; `3`: ETo; `4`: mensile. <u>NOTA</u>: in precedenza `uwt.bit[7]` indicava la restrizione idrica della California; quel bit non viene più usato: la restrizione idrica è ora indicata nella variabile `wto` (weather options).|
| `lg`              | Abilita il logging (`1`: on, `0`: off).|
| `fpr{0,1}`        | Tasso impulsi di flusso (scalato per `100`), calcolato come `((fpr1<<8)+fpr0)/100.0`.|
| `re`              | Modalità estensione remota. Per modificarla, usare il comando `/cv`.|
| `dexp`/`mexp`     | Espansori zona rilevati / massimi (`-1`: impossibile rilevare automaticamente). **RO**|
| `sar`             | Aggiornamento automatico stazioni speciali. Quando vale `1`, le stazioni speciali (ad es. RF, HTTP) vengono aggiornate automaticamente per restare sincronizzate con il controller master.|
| `fwire`           | Forza connessione cablata (solo OS 3.x). `1`: resta cablata; `0`: consenti Wi-Fi.|
| `ife`             | Bit di abilitazione eventi notifica. Campo di bit:<br>• `b0`: Programma pianificato<br>• `b1`: Aggiornamento sensore1<br>• `b2`: Aggiornamento stato sensore di flusso<br>• `b3`: Aggiornamento meteo (ad es. variazione livello acqua, variazione eip)<br>• `b4`: Riavvio<br>• `b5`: Fine stazione<br>• `b6`: Aggiornamento sensore2<br>• `b7`: Aggiornamento rain delay<br>|
| `ife2`            | Bit di notifica estesi:<br>• `b0`: Avvio stazione<br>• `b1`: Allarme flusso<br>• `b2`: Allarme corrente.|
| `imin`            | Soglia sottocorrente in mA (`/10`). Esempio: `imin=10`→100 mA.                                                                                                                                   |
| `imax`            | Soglia sovracorrente in mA (`/10`). `0`: predefinito di sistema; `255`: disabilitato. Esempio: `imax=120`→1200 mA.                                                                                               |
| `tpdv`            | <span class="hl">Tensione USB-PD target (in decivolt) per OS v3.4+ alimentato in DC.</span> Esempio: `tpdv=78`→7.8 V|


---

### 5. Modificare le opzioni `/co`

**Uso**: <code>http://os-ip/co?**pw**=xxx&**[opn]**=[opv]&**loc**=x&**wto**=x&**ifkey**=x&**ttt**=x<br>&**otc**=x&**dname**=x&**mqtt**=x&**email**=x</code>

|Parametro |Significato |
|:----------|:------- |
| `[opn]`   | Nome dell'opzione da modificare (vedi l'[elenco opzioni](#4-ottenere-le-opzioni-jo) sopra). I campi **RO** non possono essere modificati. Puoi includere più modifiche di opzioni in una sola chiamata (ad es. `&tz=32&dhcp=1`). |
| `[opv]`   | Nuovo valore da assegnare a `[opn]`.|
| `loc`     | Stringa posizione (URL-encoded). Accetta `"city,state"`, CAP oppure `"lat,lon"`. Quando imposti la posizione dall'interfaccia/app, viene sempre convertita in GPS.|
| `wto`     | Opzioni meteo come JSON URL-encoded **senza** le parentesi esterne `{}`. I campi dipendono dal metodo selezionato (ad es. Zimmerman ha sei parametri per pesi e baseline di temperatura `t`, umidità `h` e pioggia `r`).|
| `ifkey`   | Chiave IFTTT Webhooks.|
| `ttt`     | Imposta manualmente l'ora del dispositivo (secondi epoch). Ignorato se `ntp=1`|
| `otc`     | Configurazione OpenThings Cloud (OTC) come JSON **senza** le parentesi esterne `{}`. Esempio: `otc="en":1,"token":"token","server":"ws.cloud.openthings.io","port":80`|
| `mqtt`    | Configurazione MQTT come JSON **senza** le parentesi esterne `{}`. Esempio: `mqtt="en":1,"host":"x","port":1883,"pubt":"opensprinkler","subt":""`|
| `email`   | Configurazione e-mail come JSON **senza** le parentesi esterne `{}`. Esempio: `email="en":1,"host":"x","port":465,"user":"a@b.io","pass":"","recipient":""`|
| `dname`   | Nome del dispositivo.                                                                                                                                              |

<br>**Esempi:**

* `os-ip/co?pw=xxx&loc=42.01,-75.22`: cambia la posizione nelle coordinate GPS `42.01,-75.22`
* `os-ip/co?pw=xxx&hp0=144&hp1=31`: cambia la porta HTTP a `8080` (`31*256+144=8080`)
* `os-ip/co?pw=xxx&sdt=30`: imposta il ritardo stazione a `30` secondi
* `os-ip/co?pw=xxx&sn1t=1&sn1o=1`: configura sensor1 come sensore pioggia, tipo normalmente aperto

---

### 6. Impostare la password del dispositivo `/sp`
**Uso**: <code>http://os-ip/sp?**pw**=xxx&**npw**=xxx&**cpw**=xxx</code>

|Parametro |Significato |
|:----------|:------ |
| `npw`   | Nuova password (hash MD5) |
| `cpw`   | Conferma (hash MD5) |

<br>**Esempi:**

* `os-ip/sp?pw=xxx&npw=e0ff85143dfa717536cbb668cc8f8e8b&cpw=e0ff85143dfa717536cbb668cc8f8e8b`: cambia la password con l'hash MD5 della password in chiaro `sprinkler`.
* Se `npw` oppure `cpw` viene omesso, viene restituito l'errore `Data Missing`. Se `npw` e `cpw` non coincidono, viene restituito l'errore `Mismatch`. Vedi l'[elenco dei codici di errore](#0-panoramica).

---

### 7. Ottenere nomi e attributi delle stazioni `/jn`

**Uso**: <code>http://os-ip/jn?**pw**=xxx</code>

|Variabile |Spiegazione|
|:- ------|:----------|
| `snames` | Array dei nomi delle stazioni (la lunghezza corrisponde al numero di zone).|
| `maxlen` | Numero massimo di caratteri consentiti per ogni nome stazione.|
| `stn_grp` | Gruppo sequenziale di ciascuna zona.|

---

## Documentazione completa

Per il riferimento API completo, vedere:
- [docs/docs/2.2.1/221_4_api.md](https://github.com/opensprinklershop/OpenSprinkler-Firmware/blob/master/docs/docs/2.2.1/221_4_api.md)
